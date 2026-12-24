# INFRA-004: GPU Memory Management (Weights, KV Cache, Runtime Buffers, Fragmentation, Offloading, OOM)

- **Specialization:** Advanced AI Infrastructure (Module 4 of 15)
- **Estimated study duration:** 60–75 minutes
- **Prerequisites:** [INFRA-003: Model Formats and Quantization](INFRA-003.md), [Day 24: KV Cache & Attention](../lessons/day-024.md), [Day 45: Inference fundamentals — KV cache & VRAM budgeting](../lessons/day-045.md)
- **Visual HTML version:** [INFRA-004.html](html/INFRA-004.html)
- **Previous module:** [INFRA-003: Model Formats and Quantization](INFRA-003.md) · **Next module:** `INFRA-005` (Distributed Inference, scheduled Batch 4) · **Accelerated Track:** [Week 2 — GPU Fundamentals and Inference](../tracks/personalized-ai-platform-architect.md#week-2-gpu-fundamentals-and-inference)
- **Companion calculators:** [Calculator 2 — KV Cache Memory](../calculators/kv-cache-memory.html) · [Calculator 3 — Total GPU VRAM Sizing](../calculators/total-gpu-vram-sizing.html)

---

## 1. Learning Objectives

By the end of this module, you will be able to:
1. Decompose GPU memory usage during LLM inference into **weights, quantization metadata, KV cache, activations/runtime buffers, and framework/CUDA context overhead**.
2. Calculate **KV cache memory** from architecture parameters (layers, KV heads for MHA/GQA/MQA, head dimension, precision, sequence length, concurrency).
3. Explain **memory fragmentation** (internal vs external, reservation waste) and why **PagedAttention** was introduced.
4. Explain **CPU offloading** options (layer offload, KV cache offload, unified memory) and their latency cost over PCIe.
5. Follow a structured **OOM troubleshooting runbook** for vLLM/llama.cpp-style serving on Kubernetes.
6. Size GPUs with **safety headroom** and reason about **multi-tenant memory isolation** and KV cache side channels.

---

## 2. Concise Summary

Fitting a model on a GPU is not just "weights < VRAM". At serving time, GPU memory holds **static weights** (plus quantization scales), a **dynamic KV cache** that grows with **context length x concurrent sequences**, **temporary activations and workspace buffers**, and **CUDA context / framework overhead**. Long contexts and high concurrency often make the **KV cache** the dominant consumer. Naive contiguous KV allocation wastes memory through fragmentation and over-reservation, which motivated **PagedAttention**. When memory runs out you get **CUDA OOM**, preemption/recomputation, or silent **CPU offloading** that destroys latency SLOs.

---

## 3. Problem-Driven Conceptual Explanation

### What problem existed before careful GPU memory management?
Early serving systems allocated, for each request, a **contiguous KV cache buffer sized for the maximum possible sequence length**. Most requests are much shorter than the maximum, sequences finish at unpredictable times, and memory is released in variable-sized chunks.

### Why were previous approaches insufficient?
- **Reservation waste:** a request that will generate 200 tokens but reserved 4,096 slots holds unused memory for its whole lifetime.
- **Internal fragmentation:** the unused tail inside each reserved buffer cannot be used by others.
- **External fragmentation:** freed buffers leave gaps too small for a new large contiguous allocation.
- The 2023 PagedAttention paper reported that existing systems wasted **60%–80%** of KV memory this way (paper-reported figure), limiting batch size and throughput.

### So you use Paged KV Cache Management (PagedAttention) + Explicit Memory Budgets
**PagedAttention** (introduced in vLLM) borrows the **virtual memory / paging** idea from operating systems: the KV cache is split into fixed-size **blocks** (e.g., 16 tokens), each sequence holds a **block table** mapping logical token positions to physical blocks, and blocks are allocated on demand. Sequences no longer need contiguous memory, and blocks can be **shared** (e.g., a common prompt prefix across parallel samples).

### How GPU memory is laid out during inference
1. **Model weights** — loaded once; size ≈ `parameters x bytes_per_param` plus quantization metadata ([INFRA-003](INFRA-003.md)). Static for the life of the process (unless offloaded/swapped).
2. **Quantization overhead** — scales/zero-points, FP16-retained embeddings/lm_head, and sometimes dequantization workspaces.
3. **KV cache** — per token, per layer, stores K and V vectors for every KV head. Grows linearly with tokens.
4. **Activations / runtime buffers** — intermediate tensors during forward passes (attention outputs, MLP intermediates, logits). Grow with batch tokens in flight, especially **prefill** of long prompts.
5. **CUDA context & framework overhead** — CUDA driver context, loaded kernels/libraries (cuBLAS workspaces), allocator reservations, NCCL buffers for multi-GPU.
6. **Engine reservation** — vLLM pre-allocates most remaining memory for KV blocks (controlled by `gpu_memory_utilization`, default 0.9), so `nvidia-smi` shows high usage even when idle—this is by design.

### KV cache formula
```
KV bytes per token = 2 (K and V) x num_layers x num_kv_heads x head_dim x bytes_per_element
KV bytes per sequence = KV bytes per token x sequence_length
Total KV bytes = KV bytes per sequence x concurrent_sequences   (or x total tokens across sequences)
```
- **MHA:** `num_kv_heads = num_attention_heads`.
- **GQA:** fewer KV heads shared by groups of query heads (e.g., Llama-3 8B: 32 query heads, 8 KV heads).
- **MQA:** `num_kv_heads = 1`.
- **MLA (Multi-head Latent Attention, e.g., DeepSeek-V3):** caches a compressed latent (`kv_lora_rank = 512`) plus a RoPE key part (`qk_rope_head_dim = 64`) per layer, so the standard formula does not apply directly.

---

## 4. Visual Memory Layout & Request Flow

### GPU memory layout (single serving process)
```
 GPU VRAM (e.g., 80 GiB)
+------------------------------------------------------------------------------+
| Model weights (+ quant scales)  | KV cache blocks (paged)   | Act./work | Ctx |
|  static, loaded at startup      | grows with tokens x conc. | transient | ovh |
+------------------------------------------------------------------------------+
|<------------- gpu_memory_utilization budget (e.g., 90%) ------------->| headroom
```

### Contiguous reservation vs paged blocks
```
Naive contiguous (reserve max_len per request):
Req A [####............] reserved 16 slots, used 4   <- 12 wasted (internal frag.)
Req B [######..........] reserved 16 slots, used 6
Free gaps: [....][..]  <- external fragmentation

Paged (block size = 4 tokens):
Physical blocks: |A0|B0|A1|B1|B2|free|free|...
Req A block table: [0, 2]
Req B block table: [1, 3, 4]
Shared prefix: system prompt blocks referenced by many sequences (copy-on-write)
```

### Request & data flow through memory
1. Request arrives → tokenizer → scheduler admits it if **free KV blocks** exist.
2. **Prefill:** prompt tokens computed; K/V for each prompt token written into allocated blocks; activations peak here for long prompts.
3. **Decode:** each new token appends K/V; when the current block fills, a new block is allocated.
4. If no free blocks remain: engine **preempts** (recompute or swap) lower-priority sequences → latency spikes.
5. Sequence finishes → its blocks return to the free pool (shared prefix blocks stay while referenced).

---

## 5. Worked Numerical Examples (Theoretical)

> **Disclaimer:** All values are **theoretical estimates** from architecture parameters. Real allocations differ due to allocator rounding, block padding, engine workspaces, and CUDA overhead. Verify with `nvidia-smi`, engine logs (e.g., vLLM reports KV cache size and maximum concurrency), and DCGM.

### Example A: KV cache per token — Llama-3.1-8B (GQA)
Config: 32 layers, 32 query heads, **8 KV heads**, head_dim 128, KV in FP16 (2 bytes).
- Per token = `2 x 32 x 8 x 128 x 2 = 131,072 bytes = 128 KiB`.
- If it used MHA (32 KV heads): `2 x 32 x 32 x 128 x 2 = 524,288 bytes = 512 KiB` → **GQA saves 4x**.
- One 8,192-token sequence: `8,192 x 128 KiB = 1 GiB`.
- 16 concurrent 8,192-token sequences: **16 GiB**.
- FP8 KV cache halves this to 8 GiB.

### Example B: Llama-3.1-70B (GQA)
Config: 80 layers, 64 query heads, 8 KV heads, head_dim 128.
- Per token = `2 x 80 x 8 x 128 x 2 = 327,680 bytes = 320 KiB`.
- 8,192-token sequence = `8,192 x 320 KiB = 2.5 GiB`; 32 concurrent = **80 GiB** — more than the weights of a 70B FP8 model (~70 GB).

### Example C: Llama-3.1-405B (GQA)
Config: 126 layers, 128 query heads, 8 KV heads, head_dim 128.
- Per token = `2 x 126 x 8 x 128 x 2 = 516,096 bytes = 504 KiB`.
- 32k-token sequence ≈ `32,768 x 504 KiB ≈ 15.75 GiB` per sequence.

### Example D: DeepSeek-V3 MLA (different formula)
Config: 61 layers, `kv_lora_rank = 512`, `qk_rope_head_dim = 64`.
- Approximate cached elements per token per layer ≈ `512 + 64 = 576` (compressed latent + RoPE key), instead of separate K and V per head.
- BF16: `61 x 576 x 2 ≈ 70,272 bytes ≈ 68.6 KiB` per token — small relative to its 671B parameters.

### Example E: Total VRAM budget — 8B BF16 on L4 (24 GB)
| Component | Theoretical estimate |
|---|---:|
| Weights (BF16) | 14.96 GiB |
| KV cache: 8 sequences x 4,096 tokens x 128 KiB | 4.00 GiB |
| Activations / runtime buffers (assumption: 1.0 GiB) | 1.00 GiB |
| CUDA context + framework overhead (assumption: 1.0 GiB) | 1.00 GiB |
| **Subtotal** | **20.96 GiB** |
| + 10% safety headroom | **23.06 GiB** |
→ Fits a 24 GB L4 **in theory**, but leaves little room for longer contexts; INT4/FP8 weights free several GiB for KV cache.

---

## 6. Technology Comparison & Decision Guides

### 6.1 Memory-saving techniques

| Technique | Saves | Cost / trade-off | When to use |
|---|---|---|---|
| **Weight quantization (FP8/INT4)** | Weight memory 2–4x | Possible quality loss; kernel support | Weights dominate (short context, low concurrency) |
| **KV cache quantization (FP8/INT8)** | KV memory up to 2x | Small accuracy impact; needs calibration/scales for some methods | Long context or high concurrency |
| **GQA/MQA models** | KV 4–8x vs MHA | Architecture choice at training time | Prefer GQA models for long-context serving |
| **PagedAttention** | Fragmentation & reservation waste | Block size tuning | Default in modern engines |
| **Prefix caching** | Recompute + shared KV blocks for common prefixes | Cache eviction policy; cross-tenant leakage risk if shared | Repeated system prompts / RAG templates |
| **Sliding-window attention** | KV bounded by window | Loses access to older tokens beyond window | Models trained with SWA |
| **CPU offloading** | GPU memory | PCIe latency; large slowdown | Models slightly too big; offline/batch jobs |
| **Tensor parallelism** | Weights + KV per GPU split across GPUs | Communication overhead (`INFRA-005`, `INFRA-008`) | Model doesn't fit one GPU |

### 6.2 CPU offloading options

| Option | What moves to host RAM | Typical impact |
|---|---|---|
| **llama.cpp `-ngl` / layer offload** | Some layers stay on CPU | Each token passes through CPU layers; decode slows roughly in proportion to offloaded layers and CPU bandwidth |
| **vLLM CPU offloading (`cpu_offload_gb`)** | Part of weights in pinned CPU memory, loaded as needed | Extra PCIe transfers per forward pass |
| **KV cache swap to CPU** | Preempted sequences' KV blocks | Swap-in latency on resume |
| **Unified memory / Grace-Hopper** | Coherent CPU–GPU memory | Higher capacity, lower bandwidth than HBM for CPU-side data |

PCIe Gen4 x16 offers ~32 GB/s per direction and Gen5 x16 ~64 GB/s per direction (theoretical), versus HBM at 2–4.8 TB/s — roughly **50–100x** slower, which is why offloading is a last resort for latency-sensitive serving.

### 6.3 Decision guide: what is consuming memory?
- **Short prompts, low concurrency, OOM at startup** → weights (+ overhead) too large → quantize or add GPUs/TP.
- **Startup fine, OOM or preemption under load** → KV cache → reduce `max_model_len`, limit concurrency, FP8 KV, more GPUs.
- **OOM only on very long prompts** → prefill activations → chunked prefill, lower `max_num_batched_tokens`.
- **OOM with multiple processes on one GPU** → another process (or second replica) holds memory.

---

## 7. Trade-Offs

- **Utilization vs headroom:** higher `gpu_memory_utilization` gives more KV blocks (throughput) but less margin for activation spikes and fragmentation.
- **Context length vs concurrency:** KV memory is shared; doubling max context halves the concurrent sequences that fit.
- **KV precision vs quality:** FP8 KV roughly halves KV memory; validate quality on long-context tasks.
- **Offloading vs latency:** offloading avoids buying GPUs but can multiply TPOT.
- **Preemption policy:** recompute wastes compute; swap costs PCIe bandwidth.

### DevOps analogy—and where it breaks down
- **Analogy:** PagedAttention is like **OS virtual memory paging**: fixed-size pages, page tables, and sharing read-only pages. `gpu_memory_utilization` is like a **JVM heap max** — reserved up front.
- **Where it breaks down:** OS pages can be swapped to disk with modest impact; swapping KV cache over PCIe is far more expensive relative to GPU compute, and GPU memory cannot be overcommitted safely — allocation failure is immediate.

---

## 8. OOM Troubleshooting Runbook, Security & Operations

### OOM troubleshooting runbook
1. **Capture the error.** `torch.OutOfMemoryError: CUDA out of memory. Tried to allocate X MiB` — note whether it happens at **startup/model load**, **first request**, or **under load**.
2. **Identify occupants.** `nvidia-smi` (per-process memory), `nvidia-smi --query-compute-apps=pid,used_memory --format=csv`; on Kubernetes check for other pods sharing the GPU via time-slicing.
3. **Check engine logs.** vLLM logs model memory, KV cache size (GiB), and maximum concurrency for the configured `max_model_len`.
4. **Startup OOM:** weights + overhead exceed budget → use quantized weights, increase TP, lower utilization conflicts, or pick a larger GPU.
5. **Runtime OOM / preemption:** KV pressure → lower `max_model_len`, cap `max_num_seqs`, enable FP8 KV cache, reduce `gpu_memory_utilization` conflicts with other processes.
6. **Long-prompt OOM:** activation peaks → enable chunked prefill, lower batched token limits.
7. **Fragmentation:** PyTorch caching allocator fragmentation → consider `PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True` (PyTorch ≥ 2.1) where supported.
8. **Confirm and document:** re-test at target concurrency and context; record theoretical vs observed memory.

### Security & multi-tenancy isolation
- **Prefix-cache timing side channels:** shared prefix caches across tenants can leak whether another tenant sent a given prefix (cache hit → faster TTFT). Consider per-tenant cache isolation (e.g., cache salts) for sensitive tenants.
- **Memory residue:** freed KV blocks are reused; engines overwrite on allocation, but defense-in-depth favors tenant isolation for highly sensitive workloads.
- **GPU sharing:** Kubernetes time-slicing shares memory without hardware isolation; **MIG** partitions memory and compute on supported GPUs.
- **Offloaded data in host RAM:** KV/weights in CPU memory may be swapped to disk; disable swap or use encrypted memory/disks for sensitive data.
- **DoS via context length:** a tenant sending maximum-length prompts can exhaust KV blocks; enforce per-tenant token limits and admission control at the gateway.

### Production operational considerations
- Monitor KV cache usage, preemption counts, and queue depth (engine Prometheus metrics), plus DCGM framebuffer usage.
- Set `max_model_len` to realistic needs; oversized limits reduce achievable concurrency estimates and admission efficiency.
- Capacity plan with headroom (10–25%) and load-test at the target context distribution.

---

## 9. Hands-On Exercise (CPU-Runnable Memory Budgeting, Python stdlib)

```python
GiB = 2 ** 30

MODELS = {
    "Llama-3.1-8B":   {"params_b": 8.03,  "layers": 32,  "kv_heads": 8, "head_dim": 128},
    "Llama-3.1-70B":  {"params_b": 70.6,  "layers": 80,  "kv_heads": 8, "head_dim": 128},
    "Llama-3.1-405B": {"params_b": 405.0, "layers": 126, "kv_heads": 8, "head_dim": 128},
}
GPUS = {"L4": 24, "L40S": 48, "A100-80GB": 80, "H100-80GB": 80, "H200": 141}

def kv_bytes_per_token(m, kv_bytes=2):
    return 2 * m["layers"] * m["kv_heads"] * m["head_dim"] * kv_bytes

def budget(name, weight_bytes_per_param, context, concurrency,
           kv_bytes=2, overhead_gib=2.0, headroom=0.10):
    m = MODELS[name]
    weights = m["params_b"] * 1e9 * weight_bytes_per_param / GiB
    kv = kv_bytes_per_token(m, kv_bytes) * context * concurrency / GiB
    subtotal = weights + kv + overhead_gib
    total = subtotal * (1 + headroom)
    fits = [g for g, cap in GPUS.items() if cap >= total]
    return weights, kv, total, (fits[0] if fits else "needs multiple GPUs")

print(f"{'model':<15}{'w B/p':>6}{'ctx':>7}{'conc':>6}{'weights':>9}{'KV':>8}{'total':>8}  smallest GPU")
for name, wbp, ctx, conc in [
    ("Llama-3.1-8B", 2.0, 4096, 8),
    ("Llama-3.1-8B", 0.55, 8192, 16),
    ("Llama-3.1-70B", 1.0, 8192, 8),
    ("Llama-3.1-70B", 0.55, 32768, 4),
]:
    w, kv, tot, gpu = budget(name, wbp, ctx, conc)
    print(f"{name:<15}{wbp:>6}{ctx:>7}{conc:>6}{w:>9.2f}{kv:>8.2f}{tot:>8.2f}  {gpu}")
```

**Expected observations:** theoretical totals only; compare them with [Calculator 3](../calculators/total-gpu-vram-sizing.html). Notice how 70B at long context shifts the bottleneck from weights to KV cache.

### Measurable Acceptance Criteria
- [ ] Compute KV bytes per token for an 8B, 70B, and 405B GQA model and explain the GQA saving vs MHA.
- [ ] Build a total memory budget: weights + quantization overhead + KV + activations + CUDA/framework overhead + headroom.
- [ ] Explain internal vs external fragmentation and how PagedAttention reduces both.
- [ ] Walk through the OOM runbook for a startup OOM and a runtime OOM.
- [ ] Name two multi-tenant memory risks and a mitigation for each.

---

## 10. Recall Quiz & Architecture Review Questions

### Recall Quiz
1. **What is the KV cache formula per token?**
   - *Answer:* `2 x layers x num_kv_heads x head_dim x bytes_per_element`.
2. **Why does `nvidia-smi` show ~90% memory used by an idle vLLM server?**
   - *Answer:* vLLM pre-allocates KV cache blocks up to `gpu_memory_utilization` (default 0.9).
3. **What are the three kinds of KV memory waste PagedAttention targets?**
   - *Answer:* Reservation waste, internal fragmentation, and external fragmentation.
4. **Why is CPU offloading costly for decode latency?**
   - *Answer:* Offloaded weights/KV travel over PCIe (~32–64 GB/s per direction), tens of times slower than HBM bandwidth.
5. **How can prefix caching create a cross-tenant side channel?**
   - *Answer:* A tenant can infer whether another tenant used a prefix by observing faster TTFT on cache hits.

### Principal / Architecture Review Questions
1. *A 70B FP8 deployment on H100 80GB meets SLOs at 4k context but shows preemptions at 32k context with the same request rate. Diagnose and propose options with trade-offs.*
2. *Design memory isolation for a multi-tenant inference platform serving regulated customers alongside internal traffic.*
3. *When would you prefer FP8 KV cache over adding a second GPU, and how would you validate quality?*

---

## 11. Official Technical References

- [vLLM Documentation — PagedAttention design & engine args](https://docs.vllm.ai/en/latest/)
- [Efficient Memory Management for Large Language Model Serving with PagedAttention (vLLM paper)](https://arxiv.org/abs/2309.06180)
- [GQA: Training Generalized Multi-Query Transformer Models](https://arxiv.org/abs/2305.13245)
- [DeepSeek-V3 Technical Report (MLA)](https://arxiv.org/abs/2412.19437)
- [PyTorch CUDA Memory Management — expandable segments](https://pytorch.org/docs/stable/notes/cuda.html)
- [NVIDIA Multi-Instance GPU (MIG) User Guide](https://docs.nvidia.com/datacenter/tesla/mig-user-guide/)
- [llama.cpp — command-line options (GPU layer offload)](https://github.com/ggml-org/llama.cpp/blob/master/tools/cli/README.md)

*Model architecture values are from the official model `config.json` files (Llama-3.1, DeepSeek-V3), checked Dec 24, 2026.*

---

## 12. Memorable Principle

> **"Weights decide whether a model can start; KV cache decides how many users and how much context it can serve—budget both, page the cache, and keep headroom for the spikes you didn't forecast."**

---

[← Previous: INFRA-003 Model Formats and Quantization](INFRA-003.md) · [Visual HTML Version](html/INFRA-004.html) · [Advanced AI Infrastructure Track](../tracks/advanced-ai-infrastructure.md) · [Next: INFRA-005 Distributed Inference →](INFRA-005.md)
