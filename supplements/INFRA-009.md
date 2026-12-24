# INFRA-009: Disaggregated Inference (Separating Compute-Bound Prefill from Bandwidth-Bound Decode with KV Cache Transfer)

> **Specialization:** [Advanced AI Infrastructure](../tracks/advanced-ai-infrastructure.md) · **Visual HTML:** [INFRA-009.html](html/INFRA-009.html)
> **Estimated study duration:** 60–75 min · **Prerequisites:** [INFRA-006 (Inference Optimization)](INFRA-006.md), [INFRA-008 (GPU Networking)](INFRA-008.md)

---

## 1. Learning Objectives

- Explain why Prefill (reading the prompt) and Decode (generating tokens) are opposite hardware workloads that fight when colocated on the same GPU
- Trace the Disaggregated Inference request flow: Prefill Pool -> KV Cache Transfer (RDMA) -> Decode Pool
- Decide when Chunked Prefill on colocated GPUs is enough vs when Disaggregated Prefill/Decode earns its extra networking complexity

## 2. Concise Summary

LLM inference has two radically different phases: **Prefill** (heavy parallel math — compute-bound) and **Decode** (reading weights token by token — memory-bandwidth-bound). Putting both on the same GPU causes them to interfere with each other. **Disaggregated Inference** splits them into two specialized, independently scaled GPU pools connected by fast KV-cache transfer.

## 3. Plain-English Intuition & Problem-Driven Explanation

### Start here: plain-English intuition
Imagine a busy bakery. **Baking dough (Prefill)** needs huge industrial ovens running at full heat in bursts. **Frosting cupcakes one by one (Decode)** needs steady, delicate handwork at a wide counter. If one baker tries to do both in a tiny kitchen, every time a huge tray of dough goes in, frosting stops for 2 minutes and customers complain! **Disaggregated Inference** puts all the ovens in Room A (**Prefill Pool**), puts all the frosting counters in Room B (**Decode Pool**), and installs a fast conveyor belt (**RDMA KV transfer**) to slide freshly baked trays from Room A straight into Room B — and lets you hire more bakers in Room A or Room B independently!

### What problem existed before this?
When colocated on the same GPU pool, a burst of 16K-token RAG prompts spikes GPU compute to 100%, causing streaming Decode users on the same GPU to suffer 500–2,000 ms pauses (bad p99 TPOT). Worse, you cannot scale Prefill capacity independently from Decode capacity when prompt-to-output ratios shift (e.g., 10,000-token RAG inputs producing 150-token summaries!).

### Why were previous approaches insufficient?
Chunked Prefill reduces interference, but colocated replicas still force Prefill and Decode to share the **exact same GPU SKU, TP degree, and replica count** — even though Prefill wants high TFLOPS (low TP) while Decode wants massive HBM bandwidth and large batch sizes!

### So you use Disaggregated Inference
Deploy two specialized Kubernetes pools (**Prefill Workers** and **Decode Workers**) orchestrated by `llm-d` / `vLLM` / `SGLang` / `NVIDIA Dynamo`: Prefill workers ingest the prompt, generate the initial KV cache + first token, stream the KV cache over **RDMA (NIXL / Mooncake)** to a Decode worker, and immediately move on to the next prompt.

### How it works internally
- **Step 1 (Route to Prefill):** Inference router sends the prompt to the Prefill pool (picking a worker with a warm prefix cache if available).
- **Step 2 (Compute-Bound Prefill):** Prefill GPU saturates Tensor Cores to compute all input KV blocks + Token #1 (setting **TTFT**).
- **Step 3 (KV Cache Transfer):** Prefill worker transfers the computed KV blocks directly from its HBM into the chosen Decode worker's HBM via **GPUDirect RDMA** (or NVLink inside a multi-GPU node), using libraries like NVIDIA NIXL / UCX.
- **Step 4 (Bandwidth-Bound Decode):** Decode worker batches dozens of active streams smoothly with **zero prefill interruption**, delivering rock-steady **TPOT / ITL**!
- **Independent Scaling:** If your workload is heavy RAG (8,000 input tokens -> 150 output tokens), you might run a `3:1` Prefill-to-Decode GPU ratio; for reasoning/coding models (500 input -> 4,000 output tokens), you flip to `1:3`!

### DevOps / Kubernetes analogy (and where it breaks down)
- **Analogy:** Disaggregated Inference is the GPU equivalent of **CQRS** (Day 86): separating heavy write/ingest workers from steady read/query servers so neither workload starves the other and each scales on its own metrics.
- **Where the analogy breaks down:** In web CQRS, you send tiny kilobyte JSON events over normal TCP. In Disaggregated Inference, a single 16K-token prompt's KV cache can be **hundreds of megabytes to several gigabytes** — if you don't have fast RDMA/NVLink between pools, KV transfer time will blow your TTFT budget!

> **Memorable principle:** Disaggregate Prefill and Decode only when fleet scale, RDMA networking, and strict tail-latency SLOs justify splitting one simple pool into two.

## 4. Visual Architecture & Request / Data Flow

```text
User Prompt (16K tokens)
       |
       v
[Inference Router] ---> [Prefill Pool (Compute-Optimized)]
                               |  Computes KV + Token 1 (TTFT)
                               |  RDMA KV Transfer (~15-30 ms)
                               v
                        [Decode Pool (Bandwidth/Batch-Optimized)]
                               |  Streams Tokens 2..N smoothly (steady TPOT)
                               v
                        User SSE Stream
```

*Disaggregated Prefill/Decode eliminates prefill-decode interference and enables independent pool scaling.*

## 5. Worked Numerical Examples (Theoretical Estimates)

> *Note: All calculations below are **theoretical estimates** derived from published hardware/model formulas, not measured hardware benchmarks.*

### Example: When KV Transfer Time Is Fast Enough (Theoretical)

For Llama-3.1-8B (128 KiB/token KV cache in FP16), an 8,192-token RAG prompt creates `8,192 × 128 KiB = 1.0 GiB` of KV cache. Over **400 Gbps RDMA (~45 GB/s)**, transfer takes `1.07 GB / 45 GB/s ≈ 24 ms` — tiny compared to a 400 ms TTFT SLO! On a 70B model (320 KiB/token), 8,192 tokens = `2.5 GiB`, taking `~58 ms` over 400G RDMA (or ~29 ms with FP8 KV cache). Over **10G Ethernet (~1.1 GB/s)**, 2.5 GiB would take **~2,400 ms** — completely disqualifying disaggregation without fast networking!

## 6. Technology & Pattern Comparison

| Architecture | Operational Complexity | Networking Required | Tail Latency (p99 TPOT) | Best For |
| --- | --- | --- | --- | --- |
| Colocated + Chunked Prefill | Low (1 pool) | Standard VPC Ethernet | Good (mild jitter on huge prompts) | Most teams (< 16 GPUs, mixed traffic) |
| Disaggregated Prefill/Decode | High (2 pools + KV transfer) | NVLink or 200G–400G RDMA | Excellent (rock-steady TPOT) | Large fleets (>= 16–32 GPUs), strict TTFT+TPOT SLOs, skewed in/out ratios |

## 7. Decision Guide & Trade-Offs

### When to choose what
- Start with **Colocated vLLM + Chunked Prefill + Prefix Caching** — it captures 80% of the benefit with 10% of the operational complexity.
- Move to **Disaggregated Prefill/Decode** (via `llm-d` / `SGLang` / `Dynamo`) ONLY when: (1) you run >= 16+ GPUs, (2) you have NVLink or high-speed RDMA, AND (3) strict simultaneous p99 TTFT + p99 TPOT SLOs or heavily skewed input/output ratios justify managing two pools.

### Key trade-offs & limitations
- Adds a new failure mode: if KV transfer stalls or drops, the request fails mid-flight or must recompute prefill.
- Requires careful pool-ratio autoscaling — under-provisioning Prefill spikes TTFT; under-provisioning Decode spikes TPOT.

## 8. Practical Code Example (stdlib Python)

### Disaggregated Prefill vs Decode Pool Ratio & KV Transfer Check (stdlib Python)

Checks whether your network bandwidth can transfer KV cache fast enough for disaggregation, and estimates the ideal Prefill:Decode GPU split for your prompt/output ratio.

```python
def check_disaggregation_viability(
    prompt_tokens: int, output_tokens: int,
    kv_kib_per_token: float, rdma_gb_s: float,
    prefill_tok_s_per_gpu: float, decode_tok_s_per_gpu: float
) -> dict:
    """Theoretical check for KV transfer latency and Prefill:Decode GPU ratio."""
    kv_gb = (prompt_tokens * kv_kib_per_token * 1024) / 1e9
    transfer_ms = (kv_gb / rdma_gb_s) * 1000.0
    prefill_gpu_sec = prompt_tokens / prefill_tok_s_per_gpu
    decode_gpu_sec = output_tokens / decode_tok_s_per_gpu
    ratio = prefill_gpu_sec / max(decode_gpu_sec, 1e-6)
    return {
        "kv_size_gb": round(kv_gb, 3),
        "kv_transfer_ms": round(transfer_ms, 1),
        "viable_under_100ms": transfer_ms < 100.0,
        "suggested_prefill_to_decode_gpu_ratio": f"{round(ratio, 2)} : 1",
    }

if __name__ == "__main__":
    print("RAG on 400G RDMA:", check_disaggregation_viability(8192, 200, 320, 45.0, 12000, 1500))
    print("RAG on 10G Eth:  ", check_disaggregation_viability(8192, 200, 320, 1.1,  12000, 1500))
```

**Why this matters:** On 400G RDMA the 2.68 GB KV cache transfers in ~60 ms (viable!) with a ~5.1:1 Prefill:Decode GPU ratio for heavy RAG; on 10G Ethernet transfer takes >2,400 ms (not viable).

## 9. Hands-On Exercises

1. Run the script for a reasoning workload (`prompt_tokens=600, output_tokens=3000`) and observe how the ideal Prefill:Decode GPU ratio flips completely!
2. Compare `Colocated + Chunked Prefill` vs `Disaggregated` in a 5-bullet executive recommendation for a 4-GPU vs 64-GPU cluster.

## 10. Troubleshooting Scenarios

| Symptom | Likely Root Cause | Concrete Fix |
| --- | --- | --- |
| Disaggregated TTFT is WORSE than colocated | KV transfer running over slow TCP instead of RDMA, or prompts are very short (< 500 tokens) | Verify RDMA transport (`NIXL`/`UCX`), quantize KV cache to FP8, or keep short prompts colocated |
| Decode pool starved while Prefill pool is 100% busy | Static 1:1 pool ratio on a heavy RAG workload | Autoscale Prefill pool on waiting-prefill queue and Decode pool independently on KV% / TPOT |

## 11. Security & Multi-Tenancy Considerations

- KV cache tensors transferred between Prefill and Decode nodes contain full mathematical representations of user prompts — isolate the RDMA/NVLink transfer fabric per security tier and never allow cross-tenant KV reuse.

## 12. Production Operational Considerations

- Alert separately on `prefill_queue_ms`, `kv_transfer_ms`, and `decode_tpot_ms` — never lump them into one opaque latency metric.
- Keep a graceful fallback (or colocated canary pool) so an RDMA fabric issue doesn't take down 100% of inference.

## 13. Measurable Acceptance Criteria

- [ ] Can explain why Prefill is compute-bound and Decode is bandwidth-bound in plain English.
- [ ] Can calculate KV transfer time over RDMA vs Ethernet and know when NOT to disaggregate.

## 14. Recall Quiz (with Answers)

**Q1. Why do Prefill and Decode fight when colocated on the same GPU?**

<details><summary>Show answer</summary>

Prefill saturates GPU Tensor Core compute in heavy bursts (blocking decode steps), while Decode is memory-bandwidth-bound and needs steady, uninterrupted millisecond ticks to stream tokens smoothly.

</details>

**Q2. What hardware prerequisite makes cross-node Disaggregated Inference viable?**

<details><summary>Show answer</summary>

High-bandwidth, low-latency GPUDirect RDMA (InfiniBand / 200G–400G RoCEv2) so multi-gigabyte KV caches transfer in tens of milliseconds instead of seconds.

</details>

## 15. Principal Engineer Interview & Architecture-Review Questions

**1. A 4-GPU startup asks if they should implement Disaggregated Prefill/Decode right away. What is your Principal-level answer?**
- *Strong Principal-level answer:* No — at 4 GPUs, disaggregation wastes capacity on fixed pool splits and adds RDMA/operational complexity. Use colocated vLLM with Chunked Prefill + Prefix Caching first; revisit disaggregation once fleet size exceeds ~16–32 GPUs and measured p99 TPOT/TTFT interference proves the ROI.

## 16. References & Further Reading

- [Zhong et al. — DistServe: Disaggregating Prefill and Decoding for Goodput-Optimized LLM Serving (OSDI 2024)](https://arxiv.org/abs/2401.09670) — Foundational paper proving independent prefill/decode scaling.
- [llm-d Disaggregated Serving Architecture](https://llm-d.ai/) — Kubernetes-native disaggregated serving with vLLM and NIXL.

---

## Navigation

[← INFRA-008](INFRA-008.md) · [Specialization Index](../tracks/advanced-ai-infrastructure.md) · [Calculator Hub](../calculators/index.html) · [Visual HTML](html/INFRA-009.html) · [INFRA-010 →](INFRA-010.md)
