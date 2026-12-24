# INFRA-010: Kubernetes GPU Infrastructure (GPU Node Pools, Scheduling, MIG, Time-Slicing, Isolation & Model Lifecycle)

> **Specialization:** [Advanced AI Infrastructure](../tracks/advanced-ai-infrastructure.md) · **Visual HTML:** [INFRA-010.html](html/INFRA-010.html)
> **Estimated study duration:** 75–90 min · **Prerequisites:** [INFRA-002 (GPU Software Stack)](INFRA-002.md), [Day 57 (GPU K8s Basics)](../lessons/day-057.md)

---

## 1. Learning Objectives

- Design clean Kubernetes GPU node pools with taints, tolerations, and topology-aware scheduling so CPU pods never steal GPU nodes
- Contrast Whole-GPU allocation, **MIG (Multi-Instance GPU)**, **Time-Slicing**, and **MPS** in plain English — especially their security/fault isolation differences!
- Design fast, reliable model loading & lifecycle management (regional object storage, local NVMe caches, OCI modelcars) to cut cold-start times from 10 minutes to < 45 seconds

## 2. Concise Summary

Kubernetes was originally designed for cheap, fungible CPU cores — not $30,000 GPUs with 80 GB of un-swappable VRAM and 140 GB model weights! This module covers how Platform Engineers actually run GPU node pools on GKE/EKS/OpenShift: taints, MIG vs time-slicing isolation, and fast model lifecycle management.

## 3. Plain-English Intuition & Problem-Driven Explanation

### Start here: plain-English intuition
Imagine renting out an expensive commercial kitchen (a GPU). **Whole-GPU** gives one chef the entire kitchen. **MIG (Multi-Instance GPU)** builds **real brick walls** dividing the kitchen into 2–7 smaller independent mini-kitchens — each with its own dedicated stove (SMs), dedicated fridge (VRAM), and circuit breaker (hardware fault isolation!). **Time-Slicing** has 4 chefs share *one* unlocked kitchen taking turns on the same stove — cheap for dev/testing, but if Chef A leaves a giant pot on the counter (OOM!), **every chef's meal burns** and there is zero memory isolation!

### What problem existed before this?
Teams add GPU nodes to a default Kubernetes cluster without taints — suddenly Prometheus and NGINX Ingress pods land on $40/hr H100 nodes! Or they turn on GPU Time-Slicing in production for multi-tenant workloads and get hit by noisy-neighbor OOM crashes and cross-tenant security risks.

### Why were previous approaches insufficient?
Standard Kubernetes `limits: nvidia.com/gpu: 1` only allocates whole GPUs (no fractional requests like `0.25`), and standard container image pulls (`docker pull`) choke when a 100 GB model is baked inside a container image.

### So you use Kubernetes GPU Infrastructure
Isolate dedicated **GPU Node Pools** with taints/labels per SKU (`gpu-sku=h100-sxm`, `gpu-sku=l4`), use **MIG** (A100/H100/B200) for hardware-isolated multi-tenant fractional GPUs, reserve **Time-Slicing** strictly for trusted dev/notebook/embedding bursts, and decouple **model weights** from container images using fast node-local NVMe caches or OCI modelcar streaming.

### How it works internally
- **Node Pools + Taints & Tolerations:** Taint every GPU node (`nvidia.com/gpu=present:NoSchedule`) and label by SKU (`cloud.google.com/gke-accelerator=nvidia-h100-80gb`). Only GPU inference pods carry matching `tolerations` and `nodeSelector`.
- **MIG (Multi-Instance GPU — A100/H100/B200 only):** Hardware partitions one 80 GB H100 into up to 7 isolated instances (e.g., `1g.10gb`, `2g.20gb`, `3g.40gb`). Exposed to Kubernetes as distinct resources (`nvidia.com/mig-3g.40gb: 1`). **True hardware memory & fault isolation!**
- **Time-Slicing:** NVIDIA Device Plugin advertises 1 physical GPU as `N` virtual replicas (`nvidia.com/gpu: 4`). Pods share VRAM and compute with **NO memory protection and NO fault isolation** — one OOM or Xid kills neighbors. Great for dev/staging or tiny trusted embedding pods; **never for untrusted multi-tenancy!**
- **DRA (Dynamic Resource Allocation — K8s 1.31+):** Modern successor to static device plugins enabling flexible GPU claims, topology alignment, and MIG/NVLink-aware scheduling.
- **Model Loading & Lifecycle:** Never bake 140 GB weights into a Docker image! Options fastest-to-slowest: (1) Pre-warmed node-local NVMe SSD (reads at 5–10 GB/s -> 70B FP8 loads in ~10–15 s), (2) Parallel download from regional GCS/S3 via `s5cmd`/FUSE into local NVMe (~30–60 s), (3) ReadOnlyMany (ROX) high-throughput parallel filesystem (Lustre / Filestore High Scale), (4) OCI Modelcar init-container.

### DevOps / Kubernetes analogy (and where it breaks down)
- **Analogy:** MIG is like hardware SR-IOV / bare-metal VM slices with dedicated RAM and PCIe lanes; Time-Slicing is like overcommitting CPU shares on a single host with zero memory cgroup limits.
- **Where the analogy breaks down:** In Kubernetes CPU/RAM workloads, the Linux OOM-killer cleanly kills *one* container when it exceeds `memory.limit`. With GPU Time-Slicing, there is no hard per-pod VRAM cgroup — one greedy pod can allocate 95% of VRAM and crash every sibling pod on the GPU!

> **Memorable principle:** Treat GPUs like scarce, tainted, hardware-isolated resources — never let default CPU pods land on them, and never put untrusted tenants on time-slicing.

## 4. Visual Architecture & Request / Data Flow

```text
GPU NODE POOL (taint: nvidia.com/gpu=present:NoSchedule)
+---------------------------------------------------------+
| H100 80GB with MIG (Hardware Walls - Production Safe!)  |
|  [3g.40gb: Tenant A Pod]  |  [3g.40gb: Tenant B Pod]    |
|  (Dedicated SMs + HBM)    |  (Dedicated SMs + HBM)      |
+---------------------------------------------------------+
| Node-Local NVMe Cache (/mnt/models - 7 GB/s read!)      |
|  Pre-staged verified Safetensors (SHA-256 checked)      |
+---------------------------------------------------------+
```

*Production Kubernetes GPU blueprint: tainted SKU pools, hardware isolation, fast local NVMe model loading, and graceful drain.*

## 5. Worked Numerical Examples (Theoretical Estimates)

> *Note: All calculations below are **theoretical estimates** derived from published hardware/model formulas, not measured hardware benchmarks.*

### Example: Model Cold-Start Time (Internet vs Regional GCS vs Local NVMe — Theoretical)

Loading a 70B FP8 model (~75 GB weights): (1) Pulling from public Hugging Face at ~150 MB/s = **500 seconds (~8.3 min)** — terrible for autoscaling! (2) Parallel `s5cmd`/GCS download inside the same cloud region at ~2.5 GB/s = **30 seconds**. (3) Pre-cached on node-local NVMe SSD at ~6 GB/s = **~12.5 seconds** + ~15 s CUDA graph capture = **< 30 seconds total ready time!**

## 6. Technology & Pattern Comparison

| Sharing Mode | Memory Isolation | Fault Isolation | Hardware Needed | Recommended Use |
| --- | --- | --- | --- | --- |
| Whole GPU | Full (dedicated) | Full | Any GPU | Large LLMs (7B–405B), production default |
| MIG (Hardware) | Full (dedicated HBM) | Full (hardware) | A100 / H100 / B200 | Multi-tenant production small LLMs, rerankers, embeddings |
| Time-Slicing | NONE (shared VRAM!) | NONE | Any GPU | Trusted dev/notebooks, low-risk internal burst only |
| MPS (Multi-Process) | Partial (compute share) | Limited (shared fault domain) | NVIDIA Volta+ | Trusted same-tenant co-located microservices |

## 7. Decision Guide & Trade-Offs

### When to choose what
- Always create **separate node pools per GPU SKU** (e.g., `pool-l4-embed` for embeddings/rerankers, `pool-h100-llm` for 70B LLMs) with strict taints.
- Need to split an 80 GB H100 between two production tenants or two 8B models? Use **MIG (`3g.40gb`)**, never Time-Slicing.
- Keep model weights **outside** container images — store signed, versioned weights in regional object storage and cache them on node-local NVMe.

### Key trade-offs & limitations
- MIG profiles are static hardware partitions — changing from `3g.40gb` to `7g.80gb` requires draining pods on that GPU first.
- Keeping pre-warmed standby GPU nodes cuts cold starts to seconds, but you pay hourly rent for idle GPUs (see INFRA-012 & INFRA-013).

## 8. Practical Code Example (stdlib Python)

### Kubernetes GPU Pod Manifest Validator (stdlib Python)

A CI policy checker that catches the 4 most common Kubernetes GPU misconfigurations before ArgoCD deploys them.

```python
def lint_gpu_pod_spec(pod: dict) -> list[str]:
    """Catch common K8s GPU production mistakes in CI."""
    issues = []
    gpu_req = pod.get("gpu_resource", "")
    if not gpu_req:
        return ["Not a GPU pod"]
    if not pod.get("has_gpu_toleration"):
        issues.append("FAIL: missing nvidia.com/gpu toleration for tainted GPU node pool")
    if pod.get("multi_tenant") and pod.get("sharing_mode") == "time-slicing":
        issues.append("CRITICAL: time-slicing forbidden for multi-tenant prod — use MIG or Whole GPU")
    if pod.get("tp_size", 1) > 1 and pod.get("shm_gib", 0) < 8:
        issues.append("FAIL: TP > 1 requires /dev/shm emptyDir(Memory) >= 8 GiB for NCCL")
    if pod.get("startup_probe_sec", 30) < 120:
        issues.append("WARN: startupProbe < 120s may kill pods while loading large weights into VRAM")
    return issues

if __name__ == "__main__":
    bad_pod = {"gpu_resource": "nvidia.com/gpu: 4", "has_gpu_toleration": False,
               "multi_tenant": True, "sharing_mode": "time-slicing", "tp_size": 4, "shm_gib": 0, "startup_probe_sec": 30}
    for msg in lint_gpu_pod_spec(bad_pod):
        print(msg)
```

**Why this matters:** Encoding these checks into CI/OPA Gatekeeper guarantees no team accidentally deploys multi-tenant time-slicing, forgets `/dev/shm` for NCCL, or gets stuck in a `CrashLoopBackOff` from a 30-second startup probe.

## 9. Hands-On Exercises

1. Add a 5th check to `lint_gpu_pod_spec` verifying that the container image uses an immutable `@sha256:` digest rather than `:latest`.
2. Design a GKE node-pool layout for Project Bastion with 2 pools (L4 for embeddings/reranker + H100 for 70B LLM), including taints, labels, and NVMe model caching.

## 10. Troubleshooting Scenarios

| Symptom | Likely Root Cause | Concrete Fix |
| --- | --- | --- |
| GPU pod stuck in `Pending` forever | Missing toleration for GPU node taint, or requesting `nvidia.com/mig-3g.40gb` on a node configured for whole GPUs | Run `kubectl describe pod` and verify node taints, labels, and `kubectl describe node` allocatable GPU/MIG resources |
| Pod killed with `CrashLoopBackOff` right after 60s | `livenessProbe` fired before 70B model finished loading into VRAM | Add a `startupProbe` with `failureThreshold: 30, periodSeconds: 10` (300 s window) so liveness waits until load completes |

## 11. Security & Multi-Tenancy Considerations

- Never use GPU Time-Slicing across untrusted tenants — shared VRAM lacks hardware memory protection and can leak residual buffers or allow trivial Denial-of-Service (OOM).
- Enforce dedicated Kubernetes namespaces, NetworkPolicies, and MIG/Whole-GPU isolation per tenant trust boundary.

## 12. Production Operational Considerations

- Enable Node Problem Detector + NVIDIA GPU Operator DCGM health checks so nodes with unrecoverable GPU Xid errors (e.g., Xid 48/79/95) are automatically cordoned and replaced.
- Use PodDisruptionBudgets (PDBs) and `terminationGracePeriodSeconds >= 60` so cluster upgrades never drop active streaming responses.

## 13. Measurable Acceptance Criteria

- [ ] Can explain MIG vs Time-Slicing isolation differences clearly enough for a security review.
- [ ] Can configure tainted GPU node pools, `/dev/shm`, startup probes, and fast NVMe model loading.

## 14. Recall Quiz (with Answers)

**Q1. Why is MIG safe for multi-tenant production while Time-Slicing is not?**

<details><summary>Show answer</summary>

MIG partitions a GPU in hardware with dedicated SMs, dedicated HBM memory, and hardware fault isolation; Time-Slicing shares the same VRAM and fault domain with zero memory protection.

</details>

**Q2. Why should you NOT bake a 70 GB model checkpoint inside your Docker container image?**

<details><summary>Show answer</summary>

Giant container images take 5–15 minutes to pull and unpack on every node, bloat registry costs, and couple code deploys to weight transfers; instead store verified weights in regional object storage and cache them on node-local NVMe.

</details>

## 15. Principal Engineer Interview & Architecture-Review Questions

**1. Your Kubernetes cluster runs 8B embedding models, a cross-encoder reranker, and a 70B LLM. Design the GPU node pools and sharing strategy.**
- *Strong Principal-level answer:* Pool 1: L4 (24 GB) or MIG `1g.10gb` slices for lightweight embeddings + reranker (cheaper $/hr, scales independently). Pool 2: H100 SXM NVLink nodes (whole GPUs, TP=2 or TP=4) for the 70B LLM. Both pools tainted by SKU, model weights pre-staged on regional GCS + local NVMe, and DCGM health checks auto-cordoning Xid-faulted nodes.

## 16. References & Further Reading

- [NVIDIA MIG (Multi-Instance GPU) User Guide](https://docs.nvidia.com/datacenter/tesla/mig-user-guide/) — Supported MIG profiles and hardware isolation guarantees.
- [Kubernetes Documentation — Schedule GPUs & Dynamic Resource Allocation](https://kubernetes.io/docs/tasks/manage-gpus/scheduling-gpus/) — Official K8s GPU scheduling and DRA overview.

---

## Navigation

[← INFRA-009](INFRA-009.md) · [Specialization Index](../tracks/advanced-ai-infrastructure.md) · [Calculator Hub](../calculators/index.html) · [Visual HTML](html/INFRA-010.html) · [INFRA-011 →](INFRA-011.md)
