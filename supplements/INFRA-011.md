# INFRA-011: AI Reliability (TTFT, TPOT, Inter-Token Latency, Queue Latency, Tail Latency, Throughput & SLOs)

> **Specialization:** [Advanced AI Infrastructure](../tracks/advanced-ai-infrastructure.md) · **Visual HTML:** [INFRA-011.html](html/INFRA-011.html)
> **Estimated study duration:** 75–90 min · **Prerequisites:** [Day 52 (Reliability & FinOps)](../lessons/day-052.md), [INFRA-007 (Inference Orchestration)](INFRA-007.md)
- **Related interactive calculators:** [Calc 8: Inference Throughput](../calculators/inference-throughput.html) · [Calc 9: GPU Utilization](../calculators/gpu-utilization.html) · [Calc 11: SLO & Error Budgets](../calculators/slo-error-budgets.html)

---

## 1. Learning Objectives

- Define every AI latency metric in plain English: TTFT, TPOT, Inter-Token Latency (ITL), Queue Latency, End-to-End Latency, and Goodput
- Explain why 'average latency' and raw `nvidia-smi` GPU utilization % lie about user experience
- Write measurable AI Service Level Objectives (SLOs) and Error Budgets with burn-rate alerts

## 2. Concise Summary

Standard web metrics ('average HTTP 200 latency < 200 ms') make zero sense for streaming LLMs that take 8 seconds to generate a 400-token answer. **AI Reliability** measures what users actually feel — how fast the first word appears (**TTFT**), how smoothly words stream (**TPOT/ITL**), how long requests wait in line (**Queue Latency**), and what fraction of requests meet *both* speed and quality targets (**Goodput**).

## 3. Plain-English Intuition & Problem-Driven Explanation

### Start here: plain-English intuition
Imagine ordering a meal at a restaurant. **Queue Latency** is waiting at the front desk for a table. **TTFT (Time To First Token)** is waiting from sitting down until your first bite of appetizer arrives — if this takes > 2 seconds, you feel ignored! **TPOT (Time Per Output Token) / ITL (Inter-Token Latency)** is the steady rhythm between bites — humans read at ~5–8 words/sec (~10–15 tokens/sec, i.e., **TPOT < 65–100 ms**). If bites arrive smoothly, you're happy even on a long meal; if the waiter freezes for 3 seconds mid-bite (**p99 ITL spike**), the meal feels broken!

### What problem existed before this?
Platform teams monitored only `HTTP 200` status codes and `nvidia-smi` GPU utilization (`98%`). Dashboards looked completely green while users abandoned the chat app because p95 TTFT hit 9 seconds and streaming froze mid-sentence!

### Why were previous approaches insufficient?
Because an SSE stream returns `HTTP 200` on byte 1 (even if it errors or times out at token 50!), and `nvidia-smi` reports GPU utilization as 'was *any* CUDA kernel active during the sample window?' — a GPU can show **95% utilization** while doing tiny batch-1 decode using only 3% of its Tensor Cores!

### So you use AI Reliability
Instrument **Goodput-oriented AI SLIs**: `p95 TTFT`, `p95/p99 TPOT & ITL`, `queue_wait_ms`, `stream_completion_rate` (did the stream finish cleanly with `finish_reason: stop`?), and **Error Budgets** (e.g., 99.5% of requests meet TTFT <= 1.0 s AND TPOT <= 50 ms over 30 days).

### How it works internally
- **TTFT (Time To First Token):** `Queue Wait + Prefill Compute (+ KV Transfer if disaggregated)`. Sensitive to prompt length, prefix cache hit rate, and queue depth.
- **TPOT (Time Per Output Token):** `(Total Generation Time - TTFT) / (Output Tokens - 1)`. Average pace per token for one response. Target `<= 50 ms` (20+ tok/s) for snappy chat.
- **ITL (Inter-Token Latency):** Exact gap between consecutive tokens `t[i] - t[i-1]`. **p99 ITL** catches mid-stream freezes that average TPOT hides!
- **Throughput vs Goodput:** Raw *Throughput* is total tokens/sec across the GPU. *Goodput* counts ONLY requests that satisfied your TTFT and TPOT SLOs! Overloading a GPU raises raw throughput while collapsing Goodput to 0%.
- **Error Budget & Burn Rate:** At a **99.5% SLO** over 30 days (43,200 minutes), your error budget is `0.5% = 216 minutes` (or 5,000 bad requests per 1,000,000). Page on-call only on fast **burn rate** (e.g., burning > 2% of monthly budget in 1 hour), never on isolated blips.

### DevOps / Kubernetes analogy (and where it breaks down)
- **Analogy:** AI SLOs and Error Budgets follow the exact Google SRE Book framework (SLI -> SLO -> Error Budget -> multi-window burn-rate alerts).
- **Where the analogy breaks down:** In web APIs, a single p95 latency histogram covers the whole request. In streaming LLMs, **TTFT and TPOT are two separate SLO dimensions** with opposite bottlenecks (compute vs bandwidth), AND a request can return `HTTP 200` with fast TTFT yet still fail mid-stream or output garbage (semantic failure)!

> **Memorable principle:** Measure what users feel (TTFT, TPOT, p99 ITL, and Goodput), never vanity HTTP 200 or raw `nvidia-smi` percentages.

## 4. Visual Architecture & Request / Data Flow

```text
Request Arrives -> [Queue Wait] -> [Prefill] -> Token 1 (TTFT!) -> T2 -> T3 -> ... -> [DONE]
                   |<--------- TTFT --------->|                    |<-- ITL -->|
                                               |<--- TPOT = avg gap T2..TN --->|
```

*Break every LLM request into Queue Wait, TTFT, and per-token ITL/TPOT so you immediately see which layer broke.*

## 5. Worked Numerical Examples (Theoretical Estimates)

> *Note: All calculations below are **theoretical estimates** derived from published hardware/model formulas, not measured hardware benchmarks.*

### Example: Monthly Error Budget Calculation (Theoretical)

Project Bastion serves `2,000,000` requests/month with a **99.5% Goodput SLO** (TTFT <= 1,000 ms AND TPOT <= 60 ms AND clean stream completion). Allowed bad requests per 30 days = `2,000,000 × (1 - 0.995) = 10,000 requests`. If a bad rollout causes a 5% error rate on 40,000 requests in 1 hour (`2,000` bad requests = **20% of the entire monthly budget in 1 hour**, burn rate = `144×`), the fast-burn alert pages on-call immediately to trigger rollback!

## 6. Technology & Pattern Comparison

| Metric | What User Feels | Primary Bottleneck | Typical Interactive Target |
| --- | --- | --- | --- |
| Queue Latency | App feels hung before starting | Insufficient replicas / burst | < 100 ms (p95) |
| TTFT | Wait before first word appears | Prefill compute, prompt length, cache miss | < 500–1,000 ms (p95) |
| TPOT | Overall reading speed | HBM bandwidth, high batch size | < 40–60 ms (16–25+ tok/s) |
| p99 ITL | Mid-sentence stuttering / freezes | Prefill interference, KV preemption | < 150 ms (p99) |
| Goodput | Overall reliability | Combined SLO compliance | >= 99.5% of requests |

## 7. Decision Guide & Trade-Offs

### When to choose what
- Always track **separate SLOs** for interactive chat (strict TTFT < 1 s, TPOT < 50 ms) vs background batch jobs (loose TTFT < 30 s, maximize raw tokens/sec).
- Measure **Goodput**, never raw tokens/sec alone, when sizing capacity or comparing serving engines.

### Key trade-offs & limitations
- Tightening TTFT/TPOT SLOs forces lower maximum batch sizes per GPU, directly increasing GPU count and $/million tokens (reliability vs FinOps trade-off).
- Adding automatic multi-region / hosted-API fallback boosts availability from 99.5% to 99.95%, but requires verifying data-residency and prompt-compatibility policies.

## 8. Practical Code Example (stdlib Python)

### AI Goodput & Multi-Window SLO Error-Budget Checker (stdlib Python)

Evaluates a batch of LLM traces against TTFT, TPOT, and clean-completion SLOs and computes remaining monthly error budget.

```python
def evaluate_goodput(traces: list[dict], ttft_slo_ms: float = 1000, tpot_slo_ms: float = 60,
                     target_slo: float = 0.995) -> dict:
    total = len(traces)
    good = sum(
        1 for t in traces
        if t["completed"] and t["ttft_ms"] <= ttft_slo_ms and t["tpot_ms"] <= tpot_slo_ms
    )
    goodput = good / total if total else 1.0
    allowed_bad = total * (1.0 - target_slo)
    actual_bad = total - good
    budget_used_pct = (actual_bad / allowed_bad * 100.0) if allowed_bad > 0 else 0.0
    return {
        "total": total, "good": good,
        "goodput_pct": round(goodput * 100, 2),
        "error_budget_used_pct": round(budget_used_pct, 1),
    }

if __name__ == "__main__":
    sample = [{"completed": True, "ttft_ms": 420, "tpot_ms": 38}] * 198 + [
        {"completed": True, "ttft_ms": 1850, "tpot_ms": 42},  # TTFT breach
        {"completed": False, "ttft_ms": 300, "tpot_ms": 40},  # Mid-stream drop
    ]
    print("Goodput report:", evaluate_goodput(sample))
```

**Why this matters:** Even though 199 of 200 traces returned HTTP 200, Goodput catches both the TTFT breach and the mid-stream drop, showing 200% of a 99.5% error budget consumed!

## 9. Hands-On Exercises

1. Open Calculator 11 (SLO & Error Budgets) and compare allowed monthly downtime & bad requests for 99.0%, 99.5%, 99.9%, and 99.95% SLOs.
2. Draft a 1-page Reliability SLO table for Project Bastion separating interactive analyst triage (strict TTFT/TPOT) from overnight eval batch runs.

## 10. Troubleshooting Scenarios

| Symptom | Likely Root Cause | Concrete Fix |
| --- | --- | --- |
| HTTP 200 rate is 99.99% but users report truncated answers | SSE streams disconnect or hit `max_tokens` mid-sentence after returning initial HTTP 200 headers | Measure `finish_reason == 'stop'` and client-complete events as part of your Goodput SLI |
| p95 TTFT spikes every morning at 9:00 AM | Cold prefix caches + burst of concurrent logins exceeding replica queue capacity | Pre-warm prefix caches on startup, add scheduled pre-scaling before 9:00 AM, and enforce priority queues |

## 11. Security & Multi-Tenancy Considerations

- Reliability IS a security property (Availability in the CIA triad): an attacker sending deliberately crafted 32K-token prompts with `max_tokens=4096` can cause **Sponge / Token-Exhaustion DoS**. Enforce per-tenant token-rate limits, max input/output caps, and admission control at the AI Gateway.

## 12. Production Operational Considerations

- Export OpenTelemetry spans covering Gateway -> RAG Retrieval -> Rerank -> LLM TTFT -> LLM Stream Complete so every slow request pinpoints the exact layer.
- Pair primary self-hosted vLLM pools with a circuit-breaker fallback (smaller fast model or approved hosted API) when queue wait exceeds 2× TTFT SLO.

## 13. Measurable Acceptance Criteria

- [ ] Can define TTFT, TPOT, ITL, Queue Latency, and Goodput clearly without jargon.
- [ ] Can calculate error budgets and explain why HTTP 200 + `nvidia-smi` % are insufficient for LLM reliability.

## 14. Recall Quiz (with Answers)

**Q1. Why can `nvidia-smi` show 95% GPU utilization while your GPU is barely doing useful work?**

<details><summary>Show answer</summary>

`nvidia-smi` only reports the fraction of time *any* CUDA kernel was active, not how many Tensor Cores or how much HBM bandwidth was actually used; batch-1 decode can show >90% utilization while using < 5% of compute.

</details>

**Q2. What is the difference between Throughput and Goodput?**

<details><summary>Show answer</summary>

Throughput is raw tokens/sec generated regardless of delay; Goodput counts only requests that met both your TTFT and TPOT SLOs and finished cleanly.

</details>

## 15. Principal Engineer Interview & Architecture-Review Questions

**1. Define the SLIs, SLOs, and alerting strategy for an enterprise multi-tenant AI Gateway serving interactive chat and batch summarization.**
- *Strong Principal-level answer:* Split into two service classes: Interactive (99.5% Goodput: p95 TTFT <= 800 ms, p95 TPOT <= 50 ms, clean stream finish) and Batch (99.0% job completion within 15 min, no TPOT constraint). Alert on multi-window error-budget burn rate (e.g., 2% budget in 1 h = page, 5% in 6 h = ticket), never on single-minute CPU/GPU spikes.

## 16. References & Further Reading

- [Google SRE Workbook — Implementing SLOs & Alerting on Burn Rate](https://sre.google/workbook/alerting-on-slos/) — Industry-standard multi-window burn-rate alerting.
- [vLLM Metrics Documentation](https://docs.vllm.ai/en/latest/serving/metrics.html) — Exact Prometheus metric names for TTFT, TPOT, queue depth, and KV cache usage.

---

## Navigation

[← INFRA-010](INFRA-010.md) · [Specialization Index](../tracks/advanced-ai-infrastructure.md) · [Calculator Hub](../calculators/index.html) · [Visual HTML](html/INFRA-011.html) · [INFRA-012 →](INFRA-012.md)
