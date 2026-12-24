# INFRA-006: Inference Optimization (PagedAttention, Prefix Caching, Continuous Batching, Chunked Prefill & Speculative Decoding)

> **Specialization:** [Advanced AI Infrastructure](../tracks/advanced-ai-infrastructure.md) · **Visual HTML:** [INFRA-006.html](html/INFRA-006.html)
> **Estimated study duration:** 75–90 min · **Prerequisites:** [INFRA-004 (GPU Memory)](INFRA-004.md), [INFRA-005 (Distributed Inference)](INFRA-005.md)
- **Related interactive calculators:** [Calc 8: Inference Throughput](../calculators/inference-throughput.html) · [Calc 2: KV Cache Memory](../calculators/kv-cache-memory.html)

---

## 1. Learning Objectives

- Explain why naive batching wastes 60–80% of GPU capacity and how Continuous (iteration-level) Batching fixes it
- Explain PagedAttention, Automatic Prefix Caching (APC), Chunked Prefill, and Speculative Decoding in plain English
- Quantify the fundamental throughput-vs-latency trade-off and choose the right optimization knobs for chat, RAG, and agent workloads

## 2. Concise Summary

Buying faster GPUs is expensive; using the GPUs you already own 5× smarter is free! Modern inference engines (vLLM, SGLang, TensorRT-LLM) unlock 5–20× higher throughput over naive PyTorch using five software breakthroughs: Continuous Batching, PagedAttention, Prefix Caching, Chunked Prefill, and Speculative Decoding.

## 3. Plain-English Intuition & Problem-Driven Explanation

### Start here: plain-English intuition
Imagine a restaurant kitchen serving 4 tables. **Static Batching** refuses to serve Table 1's dessert until Table 4 finishes a 7-course banquet — everyone sits idle! **Continuous Batching** frees Table 1 the instant they finish and seats a new diner immediately. **PagedAttention** is like storing luggage in small uniform lockers instead of reserving an entire empty hotel room per guest. **Prefix Caching** is pre-making one giant pot of tomato base sauce when 50 customers all order pasta with the exact same system prompt! **Chunked Prefill** stops one customer's 100-item catering order from freezing the grill for everyone else by slicing it into small 5-item bursts. **Speculative Decoding** has a fast junior chef draft 5 slices in a row while the master chef checks all 5 in *one* quick glance!

### What problem existed before this?
Early LLM servers ran one request at a time (or static batches padded to the longest sequence). Because decode reads the entire model's weights from HBM for every single token, serving batch size 1 utilizes **< 2% of GPU Tensor Core compute** — you pay for a Ferrari and drive it in a school zone!

### Why were previous approaches insufficient?
Simply increasing static batch size caused two disasters: (1) short answers sat waiting for the longest answer in the batch (terrible tail latency), and (2) contiguous KV cache reservations wasted 60–80% of VRAM on unused padding, crashing with OOM at small batch sizes.

### So you use Inference Optimization
Combine **Continuous Batching** (swap finished requests every single token step), **PagedAttention** (fixed-size KV blocks, < 4% waste), **Automatic Prefix Caching** (reuse KV blocks for shared system prompts & agent histories), **Chunked Prefill** (mix small prefill slices with decode so TTFT doesn't stall TPOT), and **Speculative Decoding** (verify multiple draft tokens in parallel to break the decode memory-bandwidth wall).

### How it works internally
- **Continuous (Iteration-Level) Batching:** Scheduler re-evaluates the active batch on *every single forward pass* (~20–50 ms). The moment Request A emits `<EOS>`, its KV blocks are freed and waiting Request E joins on the very next step.
- **PagedAttention:** Splits each sequence's KV cache into small non-contiguous blocks (e.g., 16 tokens/block) tracked by a logical-to-physical block table — identical to OS virtual memory paging — eliminating external fragmentation and enabling copy-on-write sharing.
- **Automatic Prefix Caching (APC / RadixAttention):** Hashes each full KV block's token prefix. When 100 RAG or agent requests share the same 2,000-token system prompt + tool definitions (or ReAct steps 1..5), the engine skips prefill compute completely for cached blocks — cutting TTFT by 50–90%!
- **Chunked Prefill:** A single 16,000-token prompt can monopolize GPU compute for 500+ ms, stalling decode tokens for every other user on the GPU ('prefill-decode interference'). Chunked prefill slices long prompts into e.g. 512-token chunks interleaved with decode steps so streaming stays silky smooth.
- **Speculative Decoding:** Uses a tiny fast draft model (or n-gram/EAGLE head) to guess `K = 4–5` next tokens cheaply, then runs *one* batched verification pass on the target model. Because verifying 5 tokens reads weights from HBM *once* (same bandwidth cost as 1 token!), accepted tokens give a **1.5–2.5× single-user speedup** with **mathematically identical output distribution**!

### DevOps / Kubernetes analogy (and where it breaks down)
- **Analogy:** Continuous batching is an event-loop worker pool (like NGINX/Envoy multiplexing HTTP/2 streams); Prefix Caching is a CDN/Redis cache for repeated prefixes; PagedAttention is Linux virtual memory 4 KB pages.
- **Where the analogy breaks down:** In Redis, caching a key only saves CPU/DB time. In Prefix Caching, **cached KV blocks occupy scarce GPU VRAM** — if you cache unique one-off prompts, you evict useful blocks, and in multi-tenant systems, **sharing prefix caches across different tenants can create a timing side-channel** (Tenant B measures faster TTFT to infer whether Tenant A asked the same prompt)!

> **Memorable principle:** Optimize software before buying more GPUs: continuous batching, paged KV, prefix caching, and chunked prefill turn idle silicon into 5–10× more usable throughput.

## 4. Visual Architecture & Request / Data Flow

```text
STATIC BATCHING (Wasteful):
Req 1: [====][idle idle idle idle]  <- stuck waiting for Req 2!
Req 2: [========================]

CONTINUOUS BATCHING + CHUNKED PREFILL (Smooth):
Slot 1: [Req 1====][Req 3======][Req 5====]
Slot 2: [Req 2====][Prefill-chunk][Req 2====][Req 4===]
```

*How the five inference optimizations stack inside a modern serving engine.*

## 5. Worked Numerical Examples (Theoretical Estimates)

> *Note: All calculations below are **theoretical estimates** derived from published hardware/model formulas, not measured hardware benchmarks.*

### Example A: Prefix Caching Savings on an 8-Step ReAct Agent (Theoretical)

Recall from Day 92: an 8-step ReAct agent starts with a 1,500-token system prompt + tool schema and adds 400 tokens/step, sending **23,200 total input tokens** across 8 turns. Without prefix caching, the GPU computes prefill on all 23,200 tokens. With **Prefix Caching**, Step 2 reuses Step 1's 1,500 tokens and computes only 400 new tokens; Step 3 computes only 400 new tokens... Total new prefill tokens = `1,500 + 7 × 400 = 4,300 tokens` — an **81.5% reduction in prefill compute**!

### Example B: Speculative Decoding Speedup (Theoretical)

Suppose a target 70B model takes `30 ms` per decode step (33 tok/s), and a tiny 1B draft model proposes `K = 4` tokens in `4 ms total` (`1 ms/token`). Verification of all 4 tokens in one batch takes `~32 ms` (still bandwidth-bound!). If on average `3.2` tokens are accepted per cycle, effective speed = `3.2 / 0.036 ≈ 89 tok/s` — a **2.7× single-stream speedup** with zero quality loss! (Note: speculative decoding shines at low batch sizes; at huge batch sizes where GPU compute is already saturated, it stops helping.)

## 6. Technology & Pattern Comparison

| Optimization | Primary Win | Main Cost / Trade-Off | Best Workload |
| --- | --- | --- | --- |
| Continuous Batching | 3–10× higher throughput | Slightly higher per-token latency at high concurrency | Always ON in production |
| PagedAttention | 2–4× higher concurrency (less VRAM waste) | Tiny block-table lookup overhead | Always ON in production |
| Prefix Caching (APC) | 50–90% faster TTFT on shared prefixes | VRAM usage + multi-tenant timing side-channel risk | Agents, RAG, shared system prompts |
| Chunked Prefill | Eliminates decode stalls (smooth TPOT) | Slightly longer TTFT for huge prompts | Mixed chat + long-doc RAG |
| Speculative Decoding | 1.5–2.5× lower TPOT (faster single user) | Extra draft-model VRAM; hurts at very high batch sizes | Low-concurrency coding / interactive chat |

## 7. Decision Guide & Trade-Offs

### When to choose what
- Always enable **PagedAttention + Continuous Batching** (default in vLLM/SGLang/TensorRT-LLM).
- Enable **Prefix Caching** whenever requests share system prompts, few-shot examples, or multi-turn agent history — and partition cache namespaces by tenant if strict isolation is required.
- Enable **Chunked Prefill** when long RAG prompts (4K–32K tokens) share GPUs with latency-sensitive interactive chat.
- Enable **Speculative Decoding** only for low-to-medium concurrency workloads where single-user speed (TPOT) matters more than peak batch throughput.

### Key trade-offs & limitations
- Throughput vs Latency is a fundamental curve: increasing `max-num-seqs` raises tokens/sec/GPU (lower cost) until GPU compute or KV cache saturates, after which TTFT and TPOT spike sharply.
- Quantizing KV cache to FP8 doubles concurrency capacity but can slightly degrade needle-in-a-haystack recall on ultra-long contexts — always run your golden eval set!

## 8. Practical Code Example (stdlib Python)

### Prefix Cache Hit-Rate & Agent Prefill Savings Simulator (stdlib Python)

Simulates an 8-step ReAct agent with and without Automatic Prefix Caching (16-token KV blocks) to quantify exact prefill token savings.

```python
def simulate_agent_prefill(system_tokens: int, step_tokens: int, steps: int, block_size: int = 16) -> dict:
    """Compare total prefill tokens computed without vs with block-level prefix caching."""
    no_cache_total = 0
    cached_blocks = 0
    with_cache_total = 0
    cur_len = system_tokens
    for _ in range(steps):
        no_cache_total += cur_len
        reusable = cached_blocks * block_size
        new_tokens = max(0, cur_len - reusable)
        with_cache_total += new_tokens
        cached_blocks = cur_len // block_size
        cur_len += step_tokens
    savings_pct = (1 - with_cache_total / no_cache_total) * 100
    return {
        "no_cache_prefill_tokens": no_cache_total,
        "with_prefix_cache_tokens": with_cache_total,
        "prefill_compute_saved_pct": round(savings_pct, 1),
    }

if __name__ == "__main__":
    print("8-step ReAct agent:", simulate_agent_prefill(1500, 400, steps=8))
```

**Why this matters:** Block-level prefix caching reuses every full 16-token KV block from prior turns, cutting prefill compute by over 80% on multi-step agent loops.

## 9. Hands-On Exercises

1. Run the simulator for a 12-step agent with a 3,000-token system prompt + tool definitions and compare prefix-cache savings.
2. Use Calculator 8 (Inference Throughput) to explore how increasing batch size moves a GPU from memory-bandwidth-bound toward compute-bound.

## 10. Troubleshooting Scenarios

| Symptom | Likely Root Cause | Concrete Fix |
| --- | --- | --- |
| Streaming chat pauses for 800 ms every few seconds ('stuttering tokens') | Long prefill requests are preempting decode on the same GPU | Enable `--enable-chunked-prefill` and tune `--max-num-batched-tokens` (e.g., 2048) |
| Prefix cache hit rate is 0% even though system prompt looks identical | Dynamic timestamp (`Current time: 09:14:22`) placed at the VERY TOP of the system prompt invalidates every downstream block hash! | Put static instructions/tools FIRST and dynamic timestamps/user IDs LAST in the prompt |

## 11. Security & Multi-Tenancy Considerations

- **Prefix-Cache Timing Side-Channel:** Never share prefix caches across untrusted tenants if prompts contain confidential tenant data — an attacker can probe TTFT to guess whether another tenant recently queried a sensitive prefix. Scope prefix caches per tenant or share only public static system prompts.

## 12. Production Operational Considerations

- Track `vllm:gpu_prefix_cache_hit_rate`, `vllm:num_requests_waiting`, and `vllm:num_preemptions_total` in Prometheus. Rising preemptions mean KV cache is oversubscribed.
- Keep prompt templates prefix-stable (static system prompt + static tool schemas first, dynamic per-request variables last) to maximize cache hits.

## 13. Measurable Acceptance Criteria

- [ ] Can explain all 5 optimizations in plain English and identify which metric (TTFT, TPOT, VRAM, or throughput) each improves.
- [ ] Knows why placing a dynamic timestamp at byte 0 of a system prompt destroys prefix caching.

## 14. Recall Quiz (with Answers)

**Q1. Why does placing `Current timestamp: ...` at the very start of your system prompt ruin Prefix Caching?**

<details><summary>Show answer</summary>

Prefix caches hash KV blocks sequentially from token 0; changing token 1 changes the hash of every subsequent block, dropping cache hit rate to 0%.

</details>

**Q2. Why does Speculative Decoding speed up low-concurrency decode without hurting answer quality?**

<details><summary>Show answer</summary>

Because single-request decode is memory-bandwidth-bound, verifying 4–5 drafted tokens in one batch costs almost the same HBM read time as 1 token, and rejection sampling guarantees the exact same mathematical output distribution as the target model.

</details>

**Q3. What problem does Chunked Prefill solve?**

<details><summary>Show answer</summary>

It stops long input prompts from monopolizing the GPU for hundreds of milliseconds and causing stuttering inter-token latency (TPOT) for other streaming users.

</details>

## 15. Principal Engineer Interview & Architecture-Review Questions

**1. Your RAG + Agent platform has great throughput on benchmarks, but live chat users complain that streaming freezes for 1–2 seconds randomly. Diagnose and fix.**
- *Strong Principal-level answer:* Classic prefill-decode interference: long RAG/agent prefills are blocking active decode batches (or KV cache preemptions are swapping requests to CPU). Check `num_preemptions_total` and prefill lengths, enable Chunked Prefill + Prefix Caching (with static prompt prefixes first), and if traffic is large enough, move to Disaggregated Prefill/Decode (INFRA-009).

## 16. References & Further Reading

- [Kwon et al. — Efficient Memory Management for Large Language Model Serving with PagedAttention (SOSP 2023)](https://arxiv.org/abs/2309.06180) — The vLLM paper.
- [Zheng et al. — SGLang: Efficient Execution of Structured Language Model Programs (RadixAttention)](https://arxiv.org/abs/2312.07104) — Tree-structured KV prefix caching.
- [Leviathan et al. — Fast Inference from Transformers via Speculative Decoding](https://arxiv.org/abs/2211.17192) — Mathematical proof of lossless speculative decoding.

---

## Navigation

[← INFRA-005](INFRA-005.md) · [Specialization Index](../tracks/advanced-ai-infrastructure.md) · [Calculator Hub](../calculators/index.html) · [Visual HTML](html/INFRA-006.html) · [INFRA-007 →](INFRA-007.md)
