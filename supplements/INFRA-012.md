# INFRA-012: Autoscaling (CPU vs GPU Signals, Request/Token/Queue/KV Pressure, Cold Starts & Scale-to-Zero)

> **Specialization:** [Advanced AI Infrastructure](../tracks/advanced-ai-infrastructure.md) · **Visual HTML:** [INFRA-012.html](html/INFRA-012.html)
> **Estimated study duration:** 60–75 min · **Prerequisites:** [INFRA-011 (AI Reliability)](INFRA-011.md), [Day 59 (AI Autoscaling)](../lessons/day-059.md)
- **Related interactive calculators:** [Calc 10: Capacity Planning](../calculators/capacity-planning.html)

---

## 1. Learning Objectives

- Explain why default Kubernetes CPU HPA completely fails for GPU LLM pods and which GPU/engine signals actually work
- Compare Request-rate, Token-rate, Waiting-Queue-Depth, and KV-Cache-Pressure scaling signals
- Design a realistic cold-start & scale-to-zero strategy that balances 3-minute GPU boot times against FinOps savings

## 2. Concise Summary

Scaling a normal Node.js microservice takes 5 seconds on CPU%. Scaling a 70B LLM pod takes **2–6 minutes** (provisioning a GPU VM + downloading 75 GB weights + loading VRAM + CUDA graph warmup) and CPU stays near 5% the whole time! This module teaches you how to autoscale GPU fleets *before* queues melt down.

## 3. Plain-English Intuition & Problem-Driven Explanation

### Start here: plain-English intuition
Imagine managing check-in counters at an airport. **CPU-based autoscaling** is checking how tired the security guard's feet are while ignoring the 200-person line out the door! **Waiting-Queue + KV-Cache-Pressure autoscaling** watches how full the waiting lounge is (**KV cache >= 75%**) and how many people are standing in line (**waiting queue > 2**), and opens a new counter *before* the line spills into the street. And because opening a GPU counter takes 3 minutes (not 3 seconds!), you keep a **minimum warm buffer** during business hours and only **scale to zero** for dev/nighttime pools where waiting 3 minutes is acceptable!

### What problem existed before this?
Teams attach a standard Kubernetes HorizontalPodAutoscaler (`targetCPUUtilizationPercentage: 70`) to a vLLM deployment. During a huge traffic spike, GPU KV cache hits 100%, 40 requests queue up and time out, and pod CPU sits calmly at 12% — so HPA **never adds a single replica!**

### Why were previous approaches insufficient?
Even raw `DCGM_FI_DEV_GPU_UTIL` is a poor scaling signal because a GPU serving just 2 users can report 90% utilization while still having plenty of KV cache and batch headroom for 20 more users!

### So you use Autoscaling
Use **KEDA** or **Kubernetes HPA with Prometheus Adapter** scaling on **Inference-Native Signals**: (1) **`vllm:gpu_cache_usage_perc`** (scale up around **70–75%**), (2) **`vllm:num_requests_waiting`** (scale up when **> 2–4** sustained for 30 s), and (3) **tokens/sec / p95 TTFT** — paired with **warm standby headroom** and **fast NVMe model loading**.

### How it works internally
- **KV Cache Pressure (`gpu_cache_usage_perc`):** The earliest leading indicator of impending preemption storms. Scaling out at 70–75% leaves runway to boot a new replica before hitting 95%+.
- **Waiting Queue Depth (`num_requests_waiting`):** Direct proof that current replicas cannot admit new requests immediately. Great fast-trigger signal.
- **Token-Based Scaling (`prompt_tokens/s + generation_tokens/s`):** Far more accurate than Requests/sec (RPS) because one 16K-token RAG request equals 32× the work of a 500-token chat!
- **Cold-Start Anatomy (Why GPUs Scale Slowly):** (a) Cloud VM provision (60–180 s) + (b) Container pull (15–30 s) + (c) Model weight load (15–120 s) + (d) CUDA graph / engine init (15–30 s) = **~2–5 minutes** if a new node is needed, vs **~30–45 seconds** if a warm GPU node is already running!
- **Scale-to-Zero Trade-Offs:** Saves 70–85% on dev/staging or overnight batch GPUs, but inflicts a 1–4 minute wait on the first morning user. For production interactive chat, keep `minReplicas >= 1` (or 2 across zones) during active hours, or route the first cold-start minute to a hosted API fallback!

### DevOps / Kubernetes analogy (and where it breaks down)
- **Analogy:** Scaling LLM pods on KV% and waiting queue is like scaling RabbitMQ/Kafka worker pools with KEDA on queue depth instead of CPU%.
- **Where the analogy breaks down:** A CPU worker pod boots in 3 seconds, so reacting *after* a queue builds is fine. Because a GPU node + 70B model takes 2–4 minutes to become Ready, reactive scaling alone cannot absorb sudden 5× spikes — you MUST combine **proactive buffer headroom (N+1), scheduled pre-scaling, and Gateway fallback/rate-limiting**!

> **Memorable principle:** Autoscale GPUs on KV cache pressure and waiting queue depth — never CPU% — and always budget for multi-minute cold starts.

## 4. Visual Architecture & Request / Data Flow

```text
vLLM Metrics (Prometheus) ---> [KEDA / HPA Controller]
  - gpu_cache_usage_perc > 75%     |
  - num_requests_waiting > 3       +---> Scale Out Replicas (+1..+N)
                                   |     (Pre-warmed GPU node + Local NVMe = ~35s!)
  - scaleDown stabilization: 10m   +---> Slow Scale In (avoid thrashing & dropping prefix caches!)
```

*Asymmetric GPU autoscaling: scale out early on KV%/queue, scale in slowly to preserve warm prefix caches, and fall back gracefully during cold boots.*

## 5. Worked Numerical Examples (Theoretical Estimates)

> *Note: All calculations below are **theoretical estimates** derived from published hardware/model formulas, not measured hardware benchmarks.*

### Example: Scale-to-Zero Savings vs Cold-Start Risk (Theoretical)

Suppose a staging 70B FP8 pool uses `2× H100` at `$3.00/GPU-hr` = `$6.00/hr`. Running 24×7 (730 hr/mo) costs **$4,380/mo**. If engineers only test 9 AM–6 PM on weekdays (`22 days × 9 hr = 198 hr/mo`), scaling to zero nights and weekends costs `198 × $6.00 = $1,188/mo` — saving **$3,192/mo (73%)**! On production interactive traffic, instead of scaling to zero, keep `minReplicas=1` off-peak and pre-scale to `3` at 8:45 AM.

## 6. Technology & Pattern Comparison

| Scaling Signal | Accuracy for LLMs | Reaction Speed | Recommendation |
| --- | --- | --- | --- |
| Pod CPU % | Terrible (stays ~5–15%) | Never fires | NEVER use for GPU LLM pods |
| Raw GPU Util % | Poor (saturates at low batch) | False scale-ups | Do NOT use as sole signal |
| Requests / sec (RPS) | Medium (ignores prompt length) | Fast | Only if prompt lengths are uniform |
| KV Cache % + Waiting Queue | Excellent (direct bottleneck) | Very fast | PRIMARY production signal |
| Token Rate + p95 TTFT | Excellent (SLO-aligned) | Medium | Best companion metric |

## 7. Decision Guide & Trade-Offs

### When to choose what
- Configure **asymmetric scaling**: fast scale-out (`stabilizationWindowSeconds: 30`) on `KV% > 75%` OR `waiting_queue > 3`, and **slow scale-in** (`stabilizationWindowSeconds: 600–900`) so you don't flap GPUs and destroy warm prefix caches!
- Use **Scale-to-Zero** for dev, staging, and sporadic batch jobs; keep `minReplicas >= 1–2` (or hosted-API fallback) for user-facing interactive SLOs.

### Key trade-offs & limitations
- Keeping 1 warm standby GPU node (over-provisioning) wastes ~$2K–$3K/month per GPU but cuts scale-out from 4 minutes to 35 seconds.
- Aggressive scale-in saves money during brief 5-minute lulls but causes repeated cold-start storms and cache misses when traffic returns.

## 8. Practical Code Example (stdlib Python)

### Asymmetric GPU Autoscaler Decision Engine (stdlib Python)

Implements an asymmetric KEDA-style scaler using KV cache % and waiting queue depth with scale-down cooldown protection.

```python
def decide_replicas(
    current: int, min_rep: int, max_rep: int,
    avg_kv_pct: float, total_waiting: int, minutes_since_last_scale_up: int
) -> tuple[int, str]:
    """Scale out fast on KV% or queue; scale in only when quiet AND past 10m cooldown."""
    if (avg_kv_pct >= 75.0 or total_waiting >= 3) and current < max_rep:
        step = 2 if (avg_kv_pct >= 90.0 or total_waiting >= 10) else 1
        return min(max_rep, current + step), f"SCALE_OUT (+{step}): kv={avg_kv_pct}%, waiting={total_waiting}"
    if avg_kv_pct <= 30.0 and total_waiting == 0 and current > min_rep:
        if minutes_since_last_scale_up < 10:
            return current, "HOLD: within 10m scale-down stabilization window"
        return current - 1, "SCALE_IN (-1): sustained low KV% and empty queue"
    return current, "STEADY: within target operating band"

if __name__ == "__main__":
    print(decide_replicas(2, 1, 8, avg_kv_pct=82.0, total_waiting=4, minutes_since_last_scale_up=15))
    print(decide_replicas(3, 1, 8, avg_kv_pct=20.0, total_waiting=0, minutes_since_last_scale_up=4))
    print(decide_replicas(3, 1, 8, avg_kv_pct=20.0, total_waiting=0, minutes_since_last_scale_up=12))
```

**Why this matters:** Notice the 10-minute stabilization guard prevents flapping (`HOLD`), while severe saturation (`KV >= 90%` or `waiting >= 10`) steps up by `+2` immediately.

## 9. Hands-On Exercises

1. Open Calculator 10 (Capacity Planning) and size a fleet for 500 peak req/min with N+1 redundancy and a 25% headroom buffer.
2. Write a KEDA `ScaledObject` spec (or pseudocode) querying Prometheus for `avg(vllm:gpu_cache_usage_perc) > 0.75`.

## 10. Troubleshooting Scenarios

| Symptom | Likely Root Cause | Concrete Fix |
| --- | --- | --- |
| HPA scales up to 8 pods, then all 6 new pods sit `Pending` for 5 minutes | Cloud Cluster Autoscaler out of regional GPU quota or spot capacity | Reserve on-demand quota for baseline, configure multi-zone fallback, and add Gateway hosted-API overflow |
| Replicas oscillate 2 -> 4 -> 2 -> 4 every 15 minutes | Missing scale-down stabilization window or scaling on noisy 10-second averages | Use 60 s rolling average + 10–15 minute scale-down cooldown |

## 11. Security & Multi-Tenancy Considerations

- A malicious tenant can trigger an **Autoscaling / Economic Denial of Sustainability (EDoS)** attack by flooding long prompts to force your cluster to spin up 20 expensive H100 nodes! Always cap `maxReplicas` AND enforce per-tenant token-rate quotas at the AI Gateway.

## 12. Production Operational Considerations

- Combine **reactive scaling** (KV% + queue) with **scheduled scaling** (pre-warm 15 minutes before known morning peaks) and **admission control** (shed low-priority batch traffic before interactive chat).

## 13. Measurable Acceptance Criteria

- [ ] Can explain why CPU% and raw GPU% fail as LLM autoscaling triggers.
- [ ] Can design an asymmetric scaling policy with cold-start mitigation and EDoS caps.

## 14. Recall Quiz (with Answers)

**Q1. Why does Kubernetes CPU HPA fail on vLLM pods?**

<details><summary>Show answer</summary>

Because matrix multiplication and KV cache live on the GPU; pod CPU stays near 5–15% even when the GPU is 100% saturated and requests are timing out.

</details>

**Q2. Why should GPU scale-in be much slower (10–15 min cooldown) than scale-out (30 s)?**

<details><summary>Show answer</summary>

Because scaling in too fast discards warm KV prefix caches and triggers expensive 2–4 minute cold starts if traffic bounces back minutes later.

</details>

## 15. Principal Engineer Interview & Architecture-Review Questions

**1. Your traffic jumps 4× every weekday at 9:00 AM, and GPU node cold starts take 3.5 minutes. How do you protect p95 TTFT SLOs without paying for 4× GPUs 24/7?**
- *Strong Principal-level answer:* Use scheduled pre-scaling (Cron/KEDA at 8:50 AM), pre-cache model weights on local NVMe, scale reactively on KV% > 75% / waiting queue > 3 during the day, and configure the AI Gateway to overflow excess burst traffic to a hosted API during the brief gap if an unscheduled spike hits.

## 16. References & Further Reading

- [KEDA — Kubernetes Event-Driven Autoscaling (Prometheus Scaler)](https://keda.sh/docs/latest/scalers/prometheus/) — Standard tool for scaling Kubernetes deployments on vLLM Prometheus metrics.

---

## Navigation

[← INFRA-011](INFRA-011.md) · [Specialization Index](../tracks/advanced-ai-infrastructure.md) · [Calculator Hub](../calculators/index.html) · [Visual HTML](html/INFRA-012.html) · [INFRA-013 →](INFRA-013.md)
