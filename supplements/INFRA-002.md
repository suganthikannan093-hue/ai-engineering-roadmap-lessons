# INFRA-002: GPU Software Stack for Kubernetes AI Platforms

- **Specialization:** Advanced AI Infrastructure (Module 2 of 15)
- **Estimated study duration:** 60–75 minutes
- **Prerequisites:** [INFRA-001: GPU Hardware Architecture](INFRA-001.md), [Day 57: GPUs on Kubernetes](../lessons/day-057.md)
- **Visual HTML version:** [INFRA-002.html](html/INFRA-002.html)
- **Previous module:** [INFRA-001: GPU Hardware Architecture](INFRA-001.md) · **Next module:** [INFRA-003: Model Formats and Quantization](INFRA-003.md) · **Accelerated Track:** [Week 4 — GPU Infrastructure on Kubernetes](../tracks/personalized-ai-platform-architect.md#week-4-gpu-infrastructure-on-kubernetes)

---

## 1. Learning Objectives

By the end of this module, you will be able to:
1. Trace every software layer between a Python/vLLM container and physical GPU silicon: **Linux kernel NVIDIA driver**, **CUDA Driver API**, **CUDA Runtime & Libraries (cuBLAS, cuDNN, NCCL)**, **NVIDIA Container Toolkit (CDI)**, **Kubernetes Device Plugin**, and **GPU Operator**.
2. Diagnose and prevent **driver/CUDA/PyTorch/vLLM version-skew failures** using NVIDIA's CUDA compatibility rules.
3. Explain how **DCGM** and **DCGM-Exporter** expose hardware health, Xid errors, and profiling telemetry to Prometheus/OpenTelemetry.
4. Compare **GKE managed GPU drivers** versus self-managed **NVIDIA GPU Operator** on Kubernetes clusters.
5. Harden GPU containers against host-driver privilege escalation and device-injection misconfigurations.

---

## 2. Concise Summary

Unlike standard Linux containers—which share only the host kernel syscall interface—GPU containers depend on a tight contract between the **host kernel NVIDIA driver** (`libcuda.so` + `/dev/nvidia*`) and the **user-space CUDA runtime & libraries** bundled inside the container image. Misaligned versions, missing Container Toolkit hooks, or unmonitored DCGM Xid faults cause silent fallback, crash-looping inference pods, or poisoned multi-GPU collectives. The **NVIDIA GPU Operator** (or GKE's managed driver + device plugin stack) automates this lifecycle declaratively via Kubernetes.

---

## 3. Problem-Driven Conceptual Explanation

### What problem existed before Container Toolkit & GPU Operator?
Early Kubernetes GPU clusters forced platform engineers to manually install matching NVIDIA kernel drivers, CUDA toolkits, Docker runtime hooks, and monitoring daemons on every node via Ansible or golden VM images. Upgrading a single serving container from CUDA 12.1 to CUDA 12.4 could break half the cluster with `CUDA driver version is insufficient for CUDA runtime version`, while node upgrades caused multi-hour GPU pool outages.

### Why were previous approaches insufficient?
Standard OCI runtimes (`containerd`/`runc`) do not know how to inject host GPU character devices (`/dev/nvidia0`, `/dev/nvidiactl`, `/dev/nvidia-uvm`) or bind-mount the host's matching user-space driver libraries (`libcuda.so`, `libnvidia-ml.so`) into a container cleanly without granting dangerous `--privileged` access.

### So you use the Layered NVIDIA + Kubernetes GPU Software Stack
Each layer has a clear, narrow responsibility:
1. **Host Kernel NVIDIA Driver (`nvidia.ko`, `nvidia-uvm.ko`) + `libcuda.so` (CUDA Driver API):** Runs on the Linux host (or via a privileged GPU Operator DaemonSet container). Owns physical GPU scheduling, memory mapping, and exposes the **maximum supported CUDA version** (shown in `nvidia-smi`).
2. **CUDA Runtime (`libcudart`) & Accelerated Libraries (inside the app container):**
   - **cuBLAS / cuBLASLt:** High-performance GEMM matrix multiplications powering linear layers.
   - **cuDNN:** Deep learning primitives (convolutions, FlashAttention/SDPA backends).
   - **NCCL (NVIDIA Collective Communications Library):** Multi-GPU / multi-node AllReduce, AllGather, and P2P transfers over NVLink, PCIe, and RDMA.
3. **NVIDIA Container Toolkit (`nvidia-container-runtime` / CDI — Container Device Interface):** Hooks into `containerd` so that when Kubernetes schedules a GPU pod, only the allocated `/dev/nvidiaX` devices and host `libcuda.so` bindings are injected into the container—no `--privileged` flag required.
4. **Kubernetes NVIDIA Device Plugin (and emerging DRA — Dynamic Resource Allocation):** Discovers GPUs (and MIG profiles) on each node, advertises `nvidia.com/gpu` as an extended allocatable resource to `kubelet`, and passes allocated device IDs to `containerd`.
5. **NVIDIA DCGM (Data Center GPU Manager) & DCGM-Exporter:** Runs as a DaemonSet to collect low-overhead GPU telemetry (Tensor Active, DRAM Active, VRAM usage, power, temperature, ECC errors, Xid faults) and exports Prometheus metrics.
6. **NVIDIA GPU Operator:** A Kubernetes operator (Helm chart) that orchestrates all of the above—Node Feature Discovery (NFD), Driver DaemonSet, Container Toolkit, Device Plugin, MIG Manager, and DCGM-Exporter—as declarative Kubernetes CRDs (`ClusterPolicy`).

---

## 4. Visual Stack Architecture & Request Flow

```
+-----------------------------------------------------------------------------+
|  APPLICATION POD (Non-privileged, SecurityContext restricted)               |
|  [ vLLM / SGLang / PyTorch ] -> [ libcudart, cuBLAS, cuDNN, NCCL, Triton ]  |
+---------------------------------------+-------------------------------------+
                                        |  Injected by containerd + CDI /
                                        |  NVIDIA Container Toolkit
+---------------------------------------v-------------------------------------+
|  KUBERNETES NODE CONTROL PLANE                                              |
|  [ kubelet ] <-> [ NVIDIA Device Plugin / DRA ]   [ DCGM-Exporter -> Prom ] |
|  (Managed by NVIDIA GPU Operator ClusterPolicy or GKE Managed GPU Stack)    |
+---------------------------------------+-------------------------------------+
                                        |  /dev/nvidia0 + libcuda.so (host)
+---------------------------------------v-------------------------------------+
|  LINUX HOST KERNEL & HARDWARE                                               |
|  [ nvidia.ko / nvidia-uvm.ko Driver ] -> [ PCIe / NVLink ] -> [ GPU Silicon]|
+-----------------------------------------------------------------------------+
```

### How a Container Image Runs Without Bundling the Host Driver
1. The container image (e.g., `vllm/vllm-openai`) bundles **user-space CUDA runtime + cuBLAS + NCCL + PyTorch** (e.g., built for CUDA 12.4).
2. It **never** bundles the Linux kernel driver (`nvidia.ko`).
3. At pod start, `kubelet` asks the Device Plugin for 1 GPU -> `containerd` invokes the NVIDIA Container Toolkit/CDI hook -> the hook mounts `/dev/nvidiaX` and the host's `libcuda.so` into the container.
4. **Compatibility invariant:** `Host Driver Max CUDA Version >= Container CUDA Runtime Version` (within the same major CUDA family via Minor Version Compatibility, e.g., CUDA 12.x container on a newer R550+ host driver).

---

## 5. Compatibility Matrix & Worked Version-Skew Check

| Layer | Lives Where? | Backward / Forward Compatibility Rule | Common Failure When Violated |
|---|---|---|---|
| **Host NVIDIA Driver** (e.g., R535, R550, R560) | Node OS / GPU Operator DaemonSet | Backward-compatible with older CUDA runtimes (within CUDA 12.x / 11.x rules) | `CUDA driver version is insufficient for CUDA runtime version` (Error 35) |
| **CUDA Runtime** (`libcudart`, e.g., 12.1, 12.4) | Container image | Must be `<=` host driver's supported CUDA (or use Forward Compatibility package on Data Center GPUs) | Pod crashes immediately at `torch.cuda.is_available()` |
| **GPU Compute Capability** (e.g., sm_80 A100, sm_89 L4, sm_90 H100) | Physical silicon | Container kernels (FlashAttention, Triton, AWQ) must be compiled for target `sm_XX` | `no kernel image is available for execution on the device` |
| **NCCL** | Container image | Must match kernel/RDMA/GPUDirect fabric versions for multi-node serving | Distributed vLLM hangs during `AllReduce` initialization |

---

## 6. Technology Comparison: Managing the GPU Stack on Kubernetes

| Approach | How It Works | Pros | Cons | When to Choose |
|---|---|---|---|---|
| **GKE Managed GPU Driver + Built-in Monitoring** | GKE auto-installs vetted NVIDIA drivers, device plugin, and DCGM metrics on GPU node pools | Zero DaemonSet maintenance; tested with Container-Optimized OS (COS); fastest path on GKE | Less granular control over custom driver branches or bleeding-edge MIG/DRA CRDs | **Default choice on GKE** unless you need custom GPU Operator features |
| **NVIDIA GPU Operator (Helm)** | Manages NFD, driver container, toolkit, device plugin, MIG Manager, DCGM via `ClusterPolicy` | Portable across EKS, AKS, GKE, bare metal, OpenShift; declarative MIG & time-slicing | Extra privileged DaemonSets to maintain and upgrade carefully | Multi-cloud, bare-metal K8s, or clusters needing declarative MIG Manager |
| **Pre-baked Golden AMI / Node Image** | Drivers and toolkit baked into immutable VM images via Packer/Image Builder | Fast node boot (no driver container download/compile); strict supply-chain pinning | Slow driver patching; image sprawl across GPU SKUs | Air-gapped or high-scale clusters with fast autoscaling cold-start SLOs |

---

## 7. DevOps Analogy—and Where It Breaks Down

- **Analogy:** Think of the **NVIDIA Driver + Container Toolkit** like a **CNI/CSI plugin** on Kubernetes: your application pod declares a resource request (`nvidia.com/gpu: 1`), and node-level infrastructure wires the hardware capability into the pod namespace without the app knowing host details.
- **Where the analogy breaks down:** Unlike POSIX network sockets or block volumes—whose kernel ABI stays stable for a decade—GPU compute capabilities (`sm_80` vs `sm_89` vs `sm_90`), CUDA minor versions, and custom compiled kernels (FlashAttention-2/3, vLLM MarLin/AWQ) are tightly coupled to both **driver branch** and **silicon generation**. A container image tested on an A100 node pool can crash on an L4 node pool if FP8/BF16 kernels or `sm_89` PTX aren't included.

---

## 8. Troubleshooting, Security & Production Operations

### Common Production Troubleshooting Scenarios
1. **Error:** `RuntimeError: CUDA error: no kernel image is available for execution on the device`
   - **Cause:** Container compiled only for `sm_90` (H100) was scheduled onto an L4 (`sm_89`) or A100 (`sm_80`) node pool.
   - **Fix:** Add explicit `nodeSelector` / `nodeAffinity` (e.g., `cloud.google.com/gke-accelerator` or NFD `nvidia.com/gpu.product`) and validate target architectures in CI.
2. **Error:** `CUDA driver version is insufficient for CUDA runtime version`
   - **Cause:** Container built on CUDA 12.6 scheduled on a node running an older R535 driver (max CUDA 12.2).
   - **Fix:** Enforce a **GPU compatibility matrix gate** in CI/GitOps matching container CUDA version against each node pool's driver version.
3. **Error:** Silent serving hangs or sudden pod crashes with **NVIDIA Xid errors** (e.g., Xid 31 MMU fault, Xid 48 Double-Bit ECC error, Xid 79 GPU fell off the bus).
   - **Fix:** Run **DCGM Health Checks + Node Problem Detector** so nodes with fatal Xid/ECC faults are automatically cordoned and drained before taking live tenant traffic.

### Security Considerations
- **Never run inference pods with `privileged: true`:** The Container Toolkit/CDI injects only the allocated `/dev/nvidiaX` devices; inference pods should run as non-root (`runAsNonRoot: true`, `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true` with an `emptyDir` for `/tmp` and Triton cache).
- **Pin & sign GPU container images:** Base CUDA/PyTorch/vLLM images are huge (8–15 GB) and pull dozens of native `.so` libraries. Pin by SHA-256 digest and verify signatures (Cosign/Sigstore) in admission control.
- **Isolate GPU Operator namespaces:** Because the GPU Operator's driver and toolkit DaemonSets require elevated host privileges, lock down its namespace with strict RBAC and NetworkPolicies.

---

## 9. Hands-On Exercise: Automated GPU Stack Compatibility Validator

Run this stdlib Python validator in your CI/GitOps pipeline to block incompatible container-to-node-pool deployments *before* they hit Kubernetes:

```python
NODE_POOLS = {
    "gke-l4-pool":   {"driver_max_cuda": (12, 4), "arch": "sm_89", "vram_gb": 24},
    "gke-a100-pool": {"driver_max_cuda": (12, 2), "arch": "sm_80", "vram_gb": 80},
    "gke-h100-pool": {"driver_max_cuda": (12, 6), "arch": "sm_90", "vram_gb": 80},
}

def validate_deployment(image_cuda: tuple[int, int], supported_arches: set[str], target_pool: str) -> list[str]:
    pool = NODE_POOLS[target_pool]
    errs = []
    if image_cuda > pool['driver_max_cuda']:
        errs.append(f"CUDA skew: image requires {image_cuda} > node pool max {pool['driver_max_cuda']}")
    if pool['arch'] not in supported_arches:
        errs.append(f"Arch mismatch: image lacks compiled kernels for {pool['arch']}")
    return errs

if __name__ == "__main__":
    print("H100 check:", validate_deployment((12, 4), {"sm_80", "sm_89", "sm_90"}, "gke-h100-pool") or ["PASS"])
    print("A100 check:", validate_deployment((12, 4), {"sm_89", "sm_90"}, "gke-a100-pool"))
```

### Measurable Acceptance Criteria
- [ ] Diagram all 6 layers from vLLM container to GPU silicon and explain what runs on the host vs inside the container.
- [ ] Explain the compatibility invariant between Host Driver CUDA version, Container CUDA runtime, and GPU Compute Capability (`sm_XX`).
- [ ] Configure (or draft) a Kubernetes manifest with `nvidia.com/gpu: 1`, explicit GPU SKU `nodeSelector`, non-root `securityContext`, and DCGM Prometheus scrape annotations.

---

## 10. Recall Quiz & Architecture Review Questions

### Recall Quiz
1. **Why should a vLLM Docker image never contain the NVIDIA Linux kernel driver?**
   - *Answer:* Kernel modules (`nvidia.ko`) must match the host OS kernel version and are loaded on the host; the NVIDIA Container Toolkit/CDI injects the matching host `libcuda.so` and `/dev/nvidiaX` devices into the container at runtime.
2. **What is the role of the Kubernetes NVIDIA Device Plugin?**
   - *Answer:* It discovers physical GPUs (or MIG slices) on each node, advertises them as allocatable `nvidia.com/gpu` resources to `kubelet`, and coordinates device allocation when pods are scheduled.
3. **Which NVIDIA component detects hardware Xid faults and exports Tensor/DRAM profiling metrics to Prometheus?**
   - *Answer:* NVIDIA DCGM (Data Center GPU Manager) paired with `dcgm-exporter`.

### Principal / Architecture Review Questions
1. *Your organization runs GKE for most workloads but also operates an on-prem bare-metal GPU cluster for sensitive red-teaming workloads. How do you standardize the GPU software stack, observability, and image promotion pipeline across both environments?*
2. *An engineer proposes adding `privileged: true` to the inference deployment because `nvidia-smi` failed inside a container. What is the real root cause, and how do you fix it without breaking Pod Security `restricted`?*

---

## 11. Official Technical References

- [NVIDIA GPU Operator Documentation](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/index.html)
- [NVIDIA Container Toolkit & CDI Guide](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/index.html)
- [NVIDIA CUDA Compatibility Documentation](https://docs.nvidia.com/deploy/cuda-compatibility/)
- [NVIDIA DCGM Exporter for Kubernetes / Prometheus](https://docs.nvidia.com/datacenter/cloud-native/gpu-telemetry/latest/dcgm-exporter.html)
- [Kubernetes Device Plugins & Dynamic Resource Allocation (DRA)](https://kubernetes.io/docs/concepts/scheduling-eviction/dynamic-resource-allocation/)

---

## 12. Memorable Principle

> **"The container brings CUDA user-space libraries; the node brings the kernel driver and silicon—treat their compatibility matrix as an automated CI/GitOps gate, never a runtime surprise."**

---

[← Previous: INFRA-001 GPU Hardware Architecture](INFRA-001.md) · [Visual HTML Version](html/INFRA-002.html) · [Back to Personalized 8-Week Track](../tracks/personalized-ai-platform-architect.md) · [Next: INFRA-003 Model Formats and Quantization →](INFRA-003.md)