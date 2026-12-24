# INFRA-008: GPU Networking (PCIe, NVLink, NCCL, InfiniBand, RDMA & Distributed Communication Overhead)

> **Specialization:** [Advanced AI Infrastructure](../tracks/advanced-ai-infrastructure.md) · **Visual HTML:** [INFRA-008.html](html/INFRA-008.html)
> **Estimated study duration:** 60–75 min · **Prerequisites:** [INFRA-005 (Distributed Inference)](INFRA-005.md), [INFRA-001 (GPU Hardware)](INFRA-001.md)

---

## 1. Learning Objectives

- Explain the GPU networking hierarchy (HBM -> NVLink -> PCIe -> InfiniBand / RoCE RDMA -> Standard Ethernet) in plain English with real bandwidth numbers
- Explain what NCCL (NVIDIA Collective Communications Library) and GPUDirect RDMA do under the hood
- Calculate communication overhead for All-Reduce and KV-cache transfers so you never buy an under-networked GPU cluster

## 2. Concise Summary

A multi-GPU AI server is only as fast as the roads connecting its GPUs. If you bolt eight $30,000 H100 GPUs onto slow interconnects, they spend half their time sitting in traffic waiting for tensors! This module demystifies PCIe, NVLink, NCCL, InfiniBand, and RDMA in plain English.

## 3. Plain-English Intuition & Problem-Driven Explanation

### Start here: plain-English intuition
Think of moving water between buckets. **HBM (inside one GPU)** is a firehose inside the room (**3,350 GB/s** on H100). **NVLink (between GPUs inside one server)** is a wide garden pipe through the wall (**900 GB/s** bidirectional on H100 SXM). **PCIe Gen5** is a drinking straw (**64 GB/s** unidirectional — 14× slower than NVLink!). **InfiniBand / RoCE RDMA (between two servers)** is an express pneumatic tube that shoots data straight from GPU 1's VRAM on Server A into GPU 2's VRAM on Server B *without bothering either server's CPU* (**50 GB/s per 400 Gbps NIC**, up to **400 GB/s** with 8 NICs!). **Regular 10 Gbps Ethernet** is mailing a USB stick by bicycle (**1.25 GB/s**).

### What problem existed before this?
Platform teams assume 'a GPU is a GPU' and provision PCIe-connected GPUs or standard 25 Gbps VPC Ethernet for distributed 70B/405B inference, then wonder why 8 GPUs run slower than 2 GPUs.

### Why were previous approaches insufficient?
Standard TCP/IP over Ethernet copies every packet from GPU VRAM -> CPU RAM -> Linux Kernel TCP stack -> NIC -> Network -> Receiver NIC -> Kernel -> CPU RAM -> GPU VRAM. That CPU detour adds massive latency (hundreds of microseconds) and saturates PCIe.

### So you use GPU Networking
Use **NVLink + NVSwitch** inside every multi-GPU server (SXM form factor), **GPUDirect RDMA** over **InfiniBand** or **RoCEv2** (RDMA over Converged Ethernet) between servers, and **NCCL** to automatically pick the fastest ring/tree collective path.

### How it works internally
- **PCIe (Peripheral Component Interconnect Express):** General motherboard bus connecting CPU, NICs, NVMe, and PCIe GPUs. PCIe Gen4 x16 ≈ 32 GB/s/dir; Gen5 x16 ≈ 64 GB/s/dir. Fine for DP=N (independent single-GPU replicas), terrible for high-TP.
- **NVLink & NVSwitch:** NVIDIA's dedicated GPU-to-GPU interconnect. H100 SXM provides **900 GB/s bidirectional** (450 GB/s each way) full-mesh via NVSwitch — ~14× faster than PCIe Gen5.
- **NCCL (NVIDIA Collective Communications Library):** The communication library behind PyTorch/vLLM distributed ops (`All-Reduce`, `All-Gather`, `All-to-All`, `Send/Recv`). Automatically detects NVLink, PCIe, and RDMA NICs.
- **RDMA (Remote Direct Memory Access) & GPUDirect RDMA:** Lets a NIC read/write directly into GPU VRAM across the network with zero CPU copies and single-digit microsecond latency. Runs over **InfiniBand** (purpose-built lossless HPC fabric) or **RoCEv2** (Ethernet with Priority Flow Control / ECN).
- **Communication Overhead Formula (Ring All-Reduce):** Transferring a tensor of size `S` bytes across `N` GPUs moves `2 × (N - 1) / N × S` bytes per GPU plus `2 × (N - 1) × latency`. For small decode tensors, *latency* dominates; for large KV transfers or training gradients, *bandwidth* dominates.

### DevOps / Kubernetes analogy (and where it breaks down)
- **Analogy:** NVLink is localhost Unix-domain shared memory between containers on the same host; InfiniBand/RDMA is a dedicated kernel-bypass DPDK express lane between racks; standard Ethernet is normal VPC cluster networking.
- **Where the analogy breaks down:** In Kubernetes microservices, 1 ms of network latency between pods is completely invisible. In Tensor Parallelism, 160 All-Reduces per token turn 1 ms of network latency into **160 ms per single token** (dropping generation to 6 tok/s — completely unusable!).

> **Memorable principle:** Never split a chatty collective across a slow wire: keep Tensor Parallelism on NVLink, and verify NCCL never silently falls back to TCP.

## 4. Visual Architecture & Request / Data Flow

```text
WITHIN ONE SERVER (Intra-Node)                  ACROSS SERVERS (Inter-Node)
GPU 0 <=== NVLink 900 GB/s ===> GPU 1           Server A GPU <== GPUDirect RDMA ==> Server B GPU
  |                               |             (InfiniBand 400G / RoCEv2: bypasses CPU & Kernel!)
  +-- PCIe Gen5 (64 GB/s) -> CPU / NVMe / NIC
```

*GPU bandwidth drops by ~5–15× at every physical boundary — always keep chatty collectives inside the fastest boundary.*

## 5. Worked Numerical Examples (Theoretical Estimates)

> *Note: All calculations below are **theoretical estimates** derived from published hardware/model formulas, not measured hardware benchmarks.*

### Example: Moving a 1 GB KV Cache Across Servers (Disaggregated Inference)

Suppose a 32K-token prompt on a 70B model produces ~10 GiB of KV cache (or ~1 GiB on an 8B/quantized model) that must transfer from a Prefill node to a Decode node. Over **10 Gbps Ethernet** (~1.1 GB/s usable), 1 GB takes **~910 ms** (ruining TTFT!). Over **400 Gbps InfiniBand/RoCE RDMA** (~45 GB/s usable), 1 GB transfers in **~22 ms** — barely noticeable!

## 6. Technology & Pattern Comparison

| Interconnect | Typical Bandwidth (1-way) | Latency | Best Use Case |
| --- | --- | --- | --- |
| HBM3 (H100) | ~3,350 GB/s | ~0.1 µs | Single-GPU weight & KV reads |
| NVLink 4 (H100 SXM) | 450 GB/s (900 bidir) | ~1–3 µs | Intra-node Tensor Parallelism (TP=2..8) |
| PCIe Gen5 x16 | ~64 GB/s | ~5–15 µs | CPU-GPU model loading, DP=N single-GPU pods |
| 400G InfiniBand / RoCEv2 RDMA | ~50 GB/s per NIC | ~2–5 µs | Multi-node PP, EP, Disaggregated KV transfer |
| 25G / 100G Standard TCP Ethernet | ~3–12 GB/s | ~50–200 µs | Control plane, API Gateway, storage fetches |

## 7. Decision Guide & Trade-Offs

### When to choose what
- Running single-GPU models (`TP=1`, `DP=N`)? Cheap **PCIe GPUs + standard VPC Ethernet** work great — don't overpay for InfiniBand!
- Running 70B+ models with `TP=2/4/8`? Require **NVLink/SXM nodes** (e.g., GKE `a3-highgpu-8g` / AWS `p5`).
- Running multi-node 405B inference, MoE Expert Parallelism, or Disaggregated Prefill/Decode? Require **GPUDirect RDMA** (InfiniBand or RoCEv2).

### Key trade-offs & limitations
- InfiniBand / RDMA cloud instances cost significantly more per hour and have stricter regional capacity quotas than standard PCIe GPU nodes.
- RoCEv2 over Ethernet is cheaper than InfiniBand hardware but requires careful switch tuning (ECN/PFC) to prevent congestion collapse.

## 8. Practical Code Example (stdlib Python)

### Interconnect Transfer & All-Reduce Overhead Estimator (stdlib Python)

Compares how many milliseconds a 160-layer All-Reduce (or a KV cache transfer) takes across NVLink, PCIe, 400G RDMA, and 25G Ethernet.

```python
def estimate_allreduce_ms(tensor_mb: float, n_gpus: int, layers: int,
                          bw_gb_s: float, latency_us: float) -> float:
    """Theoretical Ring All-Reduce time per generated token across all layers."""
    # 2 All-Reduces per transformer layer
    ring_factor = 2.0 * (n_gpus - 1) / n_gpus
    bytes_per_ar = (tensor_mb / 1024.0) * ring_factor  # GB
    time_per_ar_ms = (bytes_per_ar / bw_gb_s) * 1000.0 + (2 * (n_gpus - 1) * latency_us) / 1000.0
    return round(time_per_ar_ms * 2 * layers, 2)

if __name__ == "__main__":
    for name, bw, lat in [("NVLink (H100)", 450, 2.0), ("PCIe Gen5", 50, 12.0), ("400G RDMA", 45, 5.0), ("25G TCP Eth", 3, 120.0)]:
        ms = estimate_allreduce_ms(tensor_mb=0.5, n_gpus=4, layers=80, bw_gb_s=bw, latency_us=lat)
        print(f"{name:15s}: ~{ms:6.2f} ms/token sync overhead (theoretical)")
```

**Why this matters:** Notice that for small decode activations (0.5 MB), **latency** dominates: 25G TCP Ethernet burns >115 ms/token just waiting on sync packets, while NVLink takes < 2 ms/token!

## 9. Hands-On Exercises

1. Run `estimate_allreduce_ms` with `tensor_mb=16` (large batch / prefill) vs `tensor_mb=0.5` (batch=1 decode) to see when bandwidth vs latency dominates.
2. List the exact `nvidia-smi topo -m` link codes (`NV#`, `PIX`, `PHB`, `SYS`) and rank them fastest to slowest.

## 10. Troubleshooting Scenarios

| Symptom | Likely Root Cause | Concrete Fix |
| --- | --- | --- |
| NCCL falls back to slow TCP sockets instead of RDMA/NVLink | Missing `NCCL_IB_DISABLE=0`, missing RDMA device plugin / `IPC_LOCK` capability in K8s pod, or wrong `NCCL_SOCKET_IFNAME` | Set `NCCL_DEBUG=INFO` once during staging to verify NCCL prints `Using network IB` / `NVLink`, not `Socket` |
| Inter-node KV transfer stalls randomly under load | Network congestion / packet drops on un-tuned Ethernet | Isolate GPU RDMA traffic on its own NIC/VLAN with ECN/PFC or dedicated InfiniBand fabric |

## 11. Security & Multi-Tenancy Considerations

- GPUDirect RDMA bypasses the Linux kernel firewall (`iptables`/Cilium eBPF)! Isolate RDMA fabrics physically or via dedicated VPC/SR-IOV partitions per security domain so untrusted tenant pods cannot sniff or inject RDMA memory traffic.

## 12. Production Operational Considerations

- Run `nccl-tests` (`all_reduce_perf`) once whenever provisioning a new GPU node pool to verify actual bus bandwidth matches vendor specs before deploying production models.
- Monitor RDMA NIC pause frames, packet drops, and NVLink CRC errors via DCGM + node-exporter.

## 13. Measurable Acceptance Criteria

- [ ] Can rank HBM, NVLink, PCIe, RDMA, and Ethernet by bandwidth and latency from memory.
- [ ] Knows how to verify NCCL is using NVLink/RDMA rather than silently falling back to TCP.

## 14. Recall Quiz (with Answers)

**Q1. Why does GPUDirect RDMA beat standard TCP/IP Ethernet for multi-node GPU communication?**

<details><summary>Show answer</summary>

It lets the network card read/write directly between GPU VRAM across servers without copying data through CPU RAM or the Linux kernel TCP stack, slashing latency and CPU overhead.

</details>

**Q2. When is it completely fine to buy cheaper PCIe GPUs without NVLink or InfiniBand?**

<details><summary>Show answer</summary>

When your model fits comfortably on 1 GPU (`TP=1`) and you scale purely with independent Data-Parallel (`DP=N`) replicas.

</details>

## 15. Principal Engineer Interview & Architecture-Review Questions

**1. You deploy a TP=4 vLLM pod on a 4-GPU node and latency is 5× worse than expected. What single command do you run first?**
- *Strong Principal-level answer:* Run `nvidia-smi topo -m` (and check `NCCL_DEBUG=INFO` logs) to see whether those 4 GPUs are actually connected by NVLink (`NV#`) or crossing CPU sockets over PCIe (`SYS`), and verify `/dev/shm` size.

## 16. References & Further Reading

- [NVIDIA NCCL Documentation](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/index.html) — Collective algorithms, environment variables, and topology tuning.
- [NVIDIA GPUDirect RDMA Overview](https://docs.nvidia.com/cuda/gpudirect-rdma/index.html) — How NICs bypass CPU memory to access GPU HBM directly.

---

## Navigation

[← INFRA-007](INFRA-007.md) · [Specialization Index](../tracks/advanced-ai-infrastructure.md) · [Calculator Hub](../calculators/index.html) · [Visual HTML](html/INFRA-008.html) · [INFRA-009 →](INFRA-009.md)
