# INFRA-001: GPU Hardware Architecture for AI Platform Engineers

- **Specialization:** Advanced AI Infrastructure (Module 1 of 15)
- **Estimated study duration:** 60–75 minutes
- **Prerequisites:** [Day 24: KV Cache & Attention](../lessons/day-024.md), [Day 43: Inference Fundamentals](../lessons/day-043.md)
- **Visual HTML version:** [INFRA-001.html](html/INFRA-001.html)
- **Next module:** [INFRA-002: GPU Software Stack](INFRA-002.md) · **Accelerated Track:** [Week 2 — GPU Fundamentals](../tracks/personalized-ai-platform-architect.md#week-2-gpu-fundamentals-and-inference)

---

## 1. Learning Objectives

By the end of this module, you will be able to:
1. Explain why CPUs stall on transformer inference and how GPU **Streaming Multiprocessors (SMs)**, **CUDA cores**, and **Tensor Cores** solve massive parallel matrix math.
2. Map the **GPU memory hierarchy** (registers, shared memory/L1, L2 cache, HBM/GDDR VRAM, PCIe/NVLink host memory) and identify where LLM workloads bottleneck.
3. Apply the **Roofline Model (arithmetic intensity)** to distinguish **compute-bound prefill** from **memory-bandwidth-bound decode**.
4. Perform **theoretical decode throughput calculations** from published GPU memory bandwidth specs and explain why measured serving throughput is lower.
5. Select cloud GPU SKUs (L4, L40S, A100, H100, H200) for enterprise Kubernetes inference pools using capacity, bandwidth, and cost trade-offs.

---

## 2. Concise Summary

Modern LLM inference is dominated by two distinct physical regimes: **prefill** (processing all prompt tokens in parallel, which saturates **Tensor Core FLOPs**) and **decode** (generating one token at a time per request, which streams the entire model's weights and KV cache from **HBM/GDDR VRAM** on every step and saturates **memory bandwidth**). Choosing a GPU solely by peak TFLOPS or VRAM capacity—without checking memory bandwidth, precision support (BF16/FP8), and interconnect topology—leads to underutilized clusters and missed TPOT/TTFT SLOs.

---

## 3. Problem-Driven Conceptual Explanation

### What problem existed before GPUs in AI serving?
General-purpose CPUs are engineered for **low-latency serial execution**: deep branch prediction, out-of-order execution, large L1/L2/L3 caches, and a few dozen high-frequency cores. A single forward pass of a 70B-parameter LLM performs hundreds of billions of independent multiply-accumulate (MAC) operations over dense matrices. On a CPU, fetching weights across DDR5 memory (~200–400 GB/s) and executing sequential SIMD instructions yields single-digit tokens per second—unusable for interactive multi-tenant enterprise workloads.

### Why were previous approaches insufficient?
Simply adding more CPU cores hits two walls: (1) **die area** spent on control logic instead of ALUs, and (2) **memory bandwidth**—DDR5 channels cannot feed enough bytes per second to keep compute units busy when every generated token requires reading gigabytes of model weights.

### So you use Data-Center GPUs (with Tensor Cores & HBM)
A GPU trades single-thread latency for **massive throughput**: thousands of simpler arithmetic units organized into **Streaming Multiprocessors (SMs)**, specialized **Tensor Cores** that execute fused matrix-multiply-accumulate (`D = A * B + C`) in one clock cycle, and stacked **High Bandwidth Memory (HBM)** delivering **2.0–4.8 TB/s**—an order of magnitude beyond server DDR5.

### How it works internally
- **Streaming Multiprocessor (SM):** The fundamental compute tile on an NVIDIA GPU. Each SM contains warp schedulers, register files, L1/shared memory (SRAM), CUDA cores, and Tensor Cores.
- **Warps & SIMT execution:** Threads execute in lockstep groups of 32 (**warps**). When one warp stalls waiting on HBM VRAM (~400–600 cycles), the SM instantaneously switches to another ready warp (**latency hiding**)—provided there is enough concurrency.
- **CUDA Cores vs Tensor Cores:**
  - **CUDA Cores** perform scalar FMA (fused multiply-add) operations—ideal for element-wise ops (LayerNorm, RoPE, SiLU/GeLU activations, softmax).
  - **Tensor Cores** perform whole matrix tile operations in FP16, BF16, FP8, or INT8/INT4-dequantized math, delivering **8×–16× higher throughput** than CUDA cores on GEMMs (General Matrix Multiplications).
- **Memory Hierarchy (fastest/smallest -> slowest/largest):**
  1. **Registers & Shared Memory / L1 (SRAM, per-SM):** ~19–33 TB/s aggregate on-chip bandwidth, hundreds of KB per SM. FlashAttention tiles Q/K/V blocks here to avoid round-trips to HBM.
  2. **L2 Cache (chip-wide SRAM):** Tens of MB (e.g., 40–50 MB on A100/H100), shared across all SMs.
  3. **VRAM (HBM2e / HBM3 / HBM3e or GDDR6):** 24 GB (L4) to 80–141 GB (H100/H200), 300 GB/s (GDDR6) up to 4.8 TB/s (HBM3e).
  4. **Host RAM (DDR5 over PCIe Gen4/Gen5):** High capacity (512 GB–2 TB) but slow (~32–64 GB/s per PCIe x16 link)—catastrophic if model weights spill or swap during serving.

---

## 4. Visual Architecture & Request Flow

```
                     +-------------------------------------------------------+
                     |              DATA-CENTER GPU (e.g., H100)             |
                     |                                                       |
  Host CPU / RAM     |   +----------------+   +----------------+             |
  (DDR5, ~300 GB/s)  |   | SM #0          |   | SM #1 ... #131 |             |
       |             |   | - Warp Sched   |   | - Warp Sched   |             |
  PCIe Gen5          |   | - CUDA Cores   |   | - CUDA Cores   |             |
  (~64 GB/s)         |   | - Tensor Cores |   | - Tensor Cores |             |
       |             |   | - L1 / Shared  |   | - L1 / Shared  |             |
       v             |   +-------+--------+   +-------+--------+             |
  +----------+       |           \                   /                       |
  | Command  |       |            v                 v                        |
  | Queue /  |       |      +-----------------------------+                  |
  | DMA Eng. |       |      |  Shared L2 Cache (~50 MB)   |                  |
  +----------+       |      +--------------+--------------+                  |
                     |                     |  3.35 TB/s (HBM3)               |
                     |                     v                                 |
                     |      +-----------------------------+                  |
                     |      |  HBM VRAM (Weights + KV     |                  |
                     |      |  Cache + Activations)       |                  |
                     |      +-----------------------------+                  |
                     +-------------------------------------------------------+
```

### Request & Data Flow: Prefill vs Decode
1. **Prefill Phase (Compute-Bound):** A 2,048-token prompt arrives. All 2,048 tokens are multiplied against the layer weight matrices simultaneously (matrix x matrix = **GEMM**). Each weight byte loaded from HBM is reused across 2,048 tokens -> **high arithmetic intensity (FLOPs/byte)** -> saturates **Tensor Cores**. Determines **TTFT (Time to First Token)**.
2. **Decode Phase (Memory-Bandwidth-Bound at small batch):** Generating token `t+1` for 1 request multiplies a single token vector against the weight matrix (matrix x vector = **GEMV**). Every weight byte is loaded from HBM and used for only **2 FLOPs** -> **arithmetic intensity ~1–2 FLOPs/byte** -> Tensor Cores sit mostly idle waiting on **HBM bandwidth**. Determines **TPOT (Time Per Output Token)**.
3. **Why Continuous Batching Works:** Batching `B = 32` concurrent decode requests reuses each loaded weight byte `32x`—pushing arithmetic intensity up toward the GPU's **ridge point** (~150–400 FLOPs/byte on modern Tensor Core GPUs) without dramatically increasing per-token latency until you hit the compute roof or KV-cache VRAM ceiling.

---

## 5. Worked Numerical Examples (Theoretical Roofline Calculations)

> **Important disclaimer:** All calculations below are **theoretical upper bounds** derived from published vendor datasheets. Real measured serving throughput is typically **50%–75%** of the theoretical bandwidth ceiling due to kernel launch overhead, attention KV-cache reads, sampling, and scheduler latency. Never cite theoretical calculations as measured benchmarks.

### Example A: Theoretical Decode Speed Ceiling for an 8B Model (BF16 vs INT4) on L4 vs H100
- **Model weight size (theoretical):**
  - 8B parameters in **BF16** (2 bytes/param) ~ **16 GB** of weights.
  - 8B parameters in **INT4** (~0.55 bytes/param including group scales) ~ **4.4 GB** of weights.
- **Published memory bandwidth (vendor datasheet):**
  - **NVIDIA L4 (24 GB GDDR6):** `300 GB/s`
  - **NVIDIA H100 SXM (80 GB HBM3):** `3,350 GB/s`
- **Theoretical single-stream (batch=1) max decode tokens/sec** = `Memory Bandwidth / Weight Bytes Read per Token`:
  - **8B BF16 on L4:** `300 GB/s / 16 GB ~ 18.75 tok/s` (theoretical ceiling; measured typically ~11–14 tok/s).
  - **8B INT4 on L4:** `300 GB/s / 4.4 GB ~ 68.2 tok/s` (theoretical ceiling; ~3.6x faster purely because fewer bytes cross GDDR6).
  - **8B BF16 on H100 SXM:** `3,350 GB/s / 16 GB ~ 209.4 tok/s` (theoretical ceiling; 11x higher bandwidth than L4).

### Example B: Roofline Ridge Point (When Does Decode Become Compute-Bound?)
- **H100 SXM (BF16 dense Tensor Core peak):** ~`989 TFLOPS` (989,000 GFLOP/s), HBM3 bandwidth `3,350 GB/s`.
- **Ridge point** = `989,000 GFLOP/s / 3,350 GB/s ~ 295 FLOPs/byte`.
- **Platform takeaway:** On an H100 serving BF16, a batch size of 1–64 is still firmly **memory-bandwidth bound**. You need high effective batching (or FP8 + KV prefix caching) to saturate H100 Tensor Cores during decode.

---

## 6. Technology Comparison: Enterprise Cloud GPU SKUs

| GPU SKU | VRAM & Type | Memory Bandwidth (Datasheet) | Native FP8? | Interconnect | Best Enterprise AI Platform Fit |
|---|---|---:|---|---|---|
| **NVIDIA L4** | 24 GB GDDR6 | ~300 GB/s | Yes (Ada) | PCIe Gen4 | Cost-efficient 7B–8B INT4/FP8 models, embeddings, guardrails, dev/staging |
| **NVIDIA L40S** | 48 GB GDDR6 | ~864 GB/s | Yes (Ada) | PCIe Gen4 | Mid-size models (14B–32B quant), multimodal, strong price/perf without NVLink |
| **NVIDIA A100 80GB** | 80 GB HBM2e | ~2,039 GB/s | No | NVLink (600 GB/s) | Proven 70B INT4/BF16 multi-GPU serving; widely available on GKE/AWS |
| **NVIDIA H100 80GB SXM** | 80 GB HBM3 | ~3,350 GB/s | Yes (Hopper) | NVLink (900 GB/s) | High-concurrency 70B FP8 serving, low-latency TTFT/TPOT, disaggregated P/D |
| **NVIDIA H200 141GB** | 141 GB HBM3e | ~4,800 GB/s | Yes (Hopper) | NVLink (900 GB/s) | Long-context 70B–405B workloads where KV cache & bandwidth dominate |
| **Apple Silicon (Unified)** | Up to 128–512 GB Unified | 400–800 GB/s (Max/Ultra) | Via MLX/quant | On-package | Local developer prototyping & private edge tests (not cloud K8s serving) |

---

## 7. Decision Guide & DevOps/Kubernetes Analogy

### When to Choose Each GPU Tier
- **Choose L4 / L40S (GDDR6)** when serving small/quantized models (<=14B), embeddings, or classifier guardrails where hourly cost matters more than extreme single-stream speed.
- **Choose A100 / H100 / H200 (HBM)** when serving 70B+ models, long-context RAG (32k–128k tokens), strict TPOT SLOs (<30 ms/tok), or high-concurrency multi-tenant gateways where HBM bandwidth and NVLink tensor parallelism pay for themselves.

### DevOps Analogy—and Where It Breaks Down
- **Analogy:** Think of **HBM VRAM** like high-speed NVMe local SSDs attached to a database node, **PCIe host RAM** like network-attached storage over a slow link, and **SMs/Tensor Cores** like CPU worker threads.
- **Where the analogy breaks down:** In Kubernetes microservices, CPU utilization at 80% usually means compute saturation. On a GPU, `nvidia-smi` "GPU-Util: 95%" only reports the percentage of time *at least one kernel was active*—your Tensor Cores can still be 85% idle waiting on HBM bandwidth! Always inspect **DCGM Tensor Active (`DCGM_FI_PROF_PIPE_TENSOR_ACTIVE`)** and **DRAM Active (`DCGM_FI_PROF_DRAM_ACTIVE`)**, not just coarse GPU-Util.

---

## 8. Trade-Offs, Troubleshooting & Operational Considerations

### Key Trade-Offs
- **GDDR6 vs HBM:** GDDR6 GPUs (L4, L40S) are far cheaper and easier to obtain in cloud quotas, but their 300–864 GB/s bandwidth caps decode speed and concurrency compared to HBM's 2.0–4.8 TB/s.
- **VRAM capacity vs bandwidth:** A GPU with large VRAM but modest bandwidth can *fit* a large model, yet fail latency SLOs under load.

### Production Troubleshooting Scenarios
1. **Symptom:** `nvidia-smi` shows 98% GPU-Util, yet tokens/sec is terrible and latency spikes.
   - **Root cause:** Memory-bandwidth starvation (decode at low batch or huge KV cache) or CPU/PCIe offloading silently spilling layers to host RAM.
   - **Diagnostic:** Check `DCGM_FI_PROF_DRAM_ACTIVE` vs `PIPE_TENSOR_ACTIVE`, verify zero layers are offloaded to CPU, and check KV-cache hit rate / batch size in vLLM metrics.
2. **Symptom:** Prefill of a single 32k-token RAG prompt freezes streaming output for all other tenants on the same GPU.
   - **Root cause:** Compute-bound prefill monopolizes SMs and stalls memory-bound decode steps (**prefill-decode interference**).
   - **Mitigation:** Enable **chunked prefill** in vLLM/SGLang or move to **prefill/decode disaggregation** (`INFRA-009`).

### Security & Production Operational Considerations
- **Multi-tenant side channels & isolation:** Sharing a single physical GPU via Kubernetes time-slicing does **not** provide hardware memory or SM fault isolation. For strict tenant isolation on supported GPUs (A100/H100/H200), use **NVIDIA MIG (Multi-Instance GPU)** to partition SMs, L2 cache, and HBM channels at the hardware level.
- **Thermal & ECC monitoring:** Monitor DCGM Xid errors and uncorrectable ECC SRAM/HBM page retirements; a single flaky HBM bank can silently corrupt inference outputs or crash distributed NCCL collectives.

---

## 9. Hands-On Exercise (Theoretical Sizing + Code Verification)

Run the following stdlib Python roofline estimator locally to compare theoretical decode ceilings and ridge points across GPU SKUs (clearly labeled as theoretical estimates):

```python
GPUS = {
    "L4_GDDR6":    {"vram_gb": 24,  "bw_gbs": 300,  "bf16_tflops": 121},
    "L40S_GDDR6":  {"vram_gb": 48,  "bw_gbs": 864,  "bf16_tflops": 362},
    "A100_80GB":   {"vram_gb": 80,  "bw_gbs": 2039, "bf16_tflops": 312},
    "H100_SXM":    {"vram_gb": 80,  "bw_gbs": 3350, "bf16_tflops": 989},
    "H200_SXM":    {"vram_gb": 141, "bw_gbs": 4800, "bf16_tflops": 989},
}

def theoretical_decode_ceiling(bw_gbs: float, weight_gb: float, efficiency: float = 0.65) -> tuple[float, float]:
    ideal = bw_gbs / weight_gb
    return ideal, ideal * efficiency

if __name__ == "__main__":
    model_gb = 16.0  # e.g., 8B BF16 weights (theoretical)
    print("[THEORETICAL ESTIMATE — NOT A MEASURED BENCHMARK]")
    for name, spec in GPUS.items():
        ridge = (spec["bf16_tflops"] * 1000.0) / spec["bw_gbs"]
        ideal, est = theoretical_decode_ceiling(spec["bw_gbs"], model_gb)
        print(f"{name:12s} | Ridge: {ridge:5.0f} FLOPs/B | Ideal b=1: {ideal:6.1f} tok/s | Est(65%): {est:5.1f} tok/s")
```

### Measurable Acceptance Criteria
- [ ] Calculate theoretical single-stream decode ceilings for an 8B BF16 and 8B INT4 model on L4 vs H100.
- [ ] Compute the BF16 roofline ridge point for A100 vs H100 and explain why H100 needs larger batch sizes to saturate Tensor Cores.
- [ ] Document one GPU SKU selection for a GKE inference pool with explicit justification across VRAM, bandwidth, and isolation (MIG vs time-slicing).

---

## 10. Recall Quiz & Architecture Review Questions

### Recall Quiz
1. **Why is single-request LLM decode memory-bandwidth bound instead of compute bound?**
   - *Answer:* Generating one token requires streaming the entire model's weights (and active KV cache) from HBM VRAM while doing only ~2 FLOPs per weight byte—far below a modern GPU's roofline ridge point (~150–400 FLOPs/byte).
2. **Why does `nvidia-smi` "GPU-Util" mislead SREs diagnosing slow inference?**
   - *Answer:* `GPU-Util` only measures the fraction of time any GPU kernel was running, not whether Tensor Cores or HBM bandwidth were efficiently utilized. Use DCGM profiling counters (`PIPE_TENSOR_ACTIVE`, `DRAM_ACTIVE`).
3. **What hardware capability does FlashAttention exploit to speed up attention?**
   - *Answer:* On-chip per-SM SRAM (shared memory / L1), tiling Q/K/V blocks so intermediate attention matrices never materialize in slow HBM VRAM.

### Principal / Architecture Review Questions
1. *Leadership asks why we can't buy cheaper 48 GB GDDR6 GPUs instead of 80 GB HBM3 GPUs for a 32B model serving 60 concurrent enterprise users at <30 ms TPOT. How do you answer in 3 sentences using bandwidth and roofline math?*
2. *When a single long-context RAG prompt causes p99 TPOT spikes for interactive chat tenants on the same GPU pool, what architectural mitigations do you propose (short-term engine config vs long-term cluster topology)?*

---

## 11. Official Technical References

- [NVIDIA Hopper Architecture In-Depth (H100 Technical Blog)](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)
- [NVIDIA CUDA C++ Programming Guide — Hardware Implementation](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#hardware-implementation)
- [NVIDIA Data Center GPU Manager (DCGM) Profiling Metrics](https://docs.nvidia.com/datacenter/dcgm/latest/user-guide/feature-overview.html)
- [NVIDIA Multi-Instance GPU (MIG) User Guide](https://docs.nvidia.com/datacenter/tesla/mig-user-guide/)

---

## 12. Memorable Principle

> **"Prefill buys Tensor Core FLOPs; decode buys HBM bandwidth; concurrency buys VRAM for KV cache—never size an AI cluster on VRAM gigabytes alone."**

---

[← Back to Personalized 8-Week Track](../tracks/personalized-ai-platform-architect.md) · [Visual HTML Version](html/INFRA-001.html) · [Next: INFRA-002 GPU Software Stack →](INFRA-002.md)