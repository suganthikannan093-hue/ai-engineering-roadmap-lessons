# INFRA-013: AI FinOps (Cost per Million Tokens, Cost per Task/Tenant, Hosted vs Self-Hosted & Break-Even)

> **Specialization:** [Advanced AI Infrastructure](../tracks/advanced-ai-infrastructure.md) · **Visual HTML:** [INFRA-013.html](html/INFRA-013.html)
> **Estimated study duration:** 75–90 min · **Prerequisites:** [INFRA-012 (Autoscaling)](INFRA-012.md), [Day 52 (Reliability & FinOps)](../lessons/day-052.md)
- **Related interactive calculators:** [Calc 5: GPU Rental Cost](../calculators/gpu-rental-cost.html) · [Calc 6: Hosted vs Self-Hosted](../calculators/hosted-vs-self-hosted-cost.html) · [Calc 7: Cost per 1M Tokens](../calculators/cost-per-million-tokens.html) · [Calc 10: Capacity Planning](../calculators/capacity-planning.html)

---

## 1. Learning Objectives

- Compute Cost per Million Tokens (self-hosted and hosted API), Cost per Task/Agent Run, and Cost per Tenant from first principles
- Build an honest Hosted API vs Self-Hosted GPU break-even model that includes **realistic utilization (25–50%)**, N+1 redundancy, and SRE/platform ops overhead
- Identify the top 5 FinOps levers (model routing, quantization, prefix caching, prompt trimming, reserved/spot capacity) that cut AI spend by 50–80%

## 2. Concise Summary

An AI architecture that works technically but costs $3.00 per $1.00 customer ticket will get shut down by Finance! **AI FinOps** gives Principal Engineers the exact unit-economics math — cost per million tokens, cost per task, GPU utilization efficiency, and honest Hosted-vs-Self-Hosted break-even — so every platform decision has executive-grade ROI.

## 3. Plain-English Intuition & Problem-Driven Explanation

### Start here: plain-English intuition
Compare **Hosted APIs** vs **Self-Hosted GPUs** to **Uber vs Leasing a Car**. If you take 3 rides a week, Uber (pay-per-token API) is dramatically cheaper — zero insurance, zero parking, zero maintenance! If you drive 400 miles every single day with steady traffic, leasing your own car (self-hosted GPU fleet) slashes your cost per mile — **PROVIDED** you actually drive it! If you lease a Ferrari (8× H100) and let it sit parked in the garage 85% of the day (15% utilization), your 'cheap' self-hosted car costs **5× MORE per mile** than Uber!

### What problem existed before this?
Teams see a benchmark claiming 'self-hosted H100 serves 2,000 tok/s for $3/hr -> $0.42 per million tokens, 10× cheaper than APIs!' They spin up 8× H100s ($24/hr = $17,520/mo), serve only 15% average traffic across 24 hours, add N+1 HA redundancy ($35,040/mo), and discover their real self-hosted cost is **$12/million tokens — 4× more expensive than the hosted API!**

### Why were previous approaches insufficient?
Back-of-the-envelope calculations use **peak theoretical throughput at 100% 24×7 utilization** and forget diurnal troughs (nights/weekends), N+1 high availability, and engineering maintenance cost.

### So you use AI FinOps
Calculate **Realized Cost per 1M Tokens** using `monthly_gpu_cost / (sustained_tok_s × utilization × seconds_per_month / 1e6)`, track **Cost per Business Task** (not just raw tokens — an 8-step agent costs 10× more than a 1-step workflow!), and apply **Model Tiering** (route 80% of simple tasks to small/cheap models, 20% to frontier models).

### How it works internally
- **Self-Hosted Cost per 1M Tokens:** `(Hourly GPU Cost × N_GPUs × HA_Multiplier) / (Sustained_Tok_Per_Sec_Fleet × Avg_Utilization × 3,600 / 1,000,000)`. Notice utilization is in the *denominator*: cutting utilization from 50% to 10% multiplies your token cost by **5×**!
- **Hosted API Cost:** `(Input_Tokens × Input_Price + Output_Tokens × Output_Price) / 1,000,000` (minus prompt-caching discounts, typically 50–90% off cached input tokens). Zero idle cost!
- **Break-Even Volume:** `Monthly Fixed Self-Hosted Cost (GPUs + Ops) / Hosted Price per 1M Tokens`. Below break-even -> Hosted API wins on cost (unless strict data-residency/privacy mandates self-hosting). Above break-even with steady utilization -> Self-Hosted wins!
- **Cost per Task & Cost per Tenant:** Every Gateway response logs `(tenant_id, workflow_name, model, input_tokens, output_tokens, cached_tokens, estimated_usd)` so Finance and Product see exact margin per customer.
- **The 5 Highest-Leverage FinOps Optimizations:** (1) **Model Routing** (8B for classification/extraction, 70B/frontier only for hard reasoning -> 50–70% savings), (2) **Quantization** (BF16 -> FP8/INT4 halves GPUs needed -> ~50% savings), (3) **Prefix Caching** (50–80% prefill/input cost savings on agents), (4) **Output Token Caps & Concise Prompts** (output tokens cost 3–5× more than input tokens!), (5) **1-yr/3-yr Reserved GPUs or Spot for Batch** (30–65% off on-demand).

### DevOps / Kubernetes analogy (and where it breaks down)
- **Analogy:** Hosted API vs Self-Hosted GPUs is identical to **AWS Lambda (pay-per-invocation) vs Always-On Kubernetes EC2 Nodes** — Lambda wins at low/spiky volume; reserved nodes win at high, steady utilization.
- **Where the analogy breaks down:** In normal cloud FinOps, you can easily downsize an EC2 instance from `m6i.4xlarge` to `m6i.large` during low traffic. With a 70B LLM, **VRAM is a hard floor** — you cannot shrink a 70B FP8 model below ~2× 80 GB GPUs even if only 1 user is online at 3 AM!

> **Memorable principle:** Utilization is king in AI FinOps: an idle GPU is the most expensive token generator on earth — measure cost per business task, not just peak benchmark tok/s.

## 4. Visual Architecture & Request / Data Flow

```text
Monthly Cost ($)
  ^         /  Hosted API (linear with tokens, $0 idle!)
  |        /
  |  -----*------- Self-Hosted GPU Fleet (high fixed floor: GPUs + HA + Ops)
  |      /|
  +-----+-+-------------> Monthly Token Volume (Millions)
        ^ Break-Even Point: Left = Hosted API | Right = Self-Hosted (if steady util!)
```

*AI FinOps loop: attribute every dollar to a tenant/task, choose hosted vs self-hosted honestly, and optimize model tier + utilization.*

## 5. Worked Numerical Examples (Theoretical Estimates)

> *Note: All calculations below are **theoretical estimates** derived from published hardware/model formulas, not measured hardware benchmarks.*

### Example: Honest Hosted vs Self-Hosted Break-Even (Theoretical)

Suppose a self-hosted 70B FP8 deployment needs `2× H100` (`$3.00/GPU-hr`) with `2×` HA replicas (`4 GPUs total = $12/hr = $8,760/mo`) + `$2,500/mo` amortized platform ops = **$11,260/mo fixed**. A hosted API charges `$1.00 / 1M blended tokens`. **Break-even volume** = `$11,260 / $1.00 = 11.26 Billion tokens/month` (`~375M tokens/day` or `~4,340 tok/s` average 24×7!). If your app only uses `1 Billion tokens/month`, hosted API costs **$1,000/mo** vs **$11,260/mo** self-hosted — Hosted API is **11× cheaper**! (Always verify with Calculators 5, 6, and 7.)

## 6. Technology & Pattern Comparison

| Option | Fixed Cost | Variable Cost | Data Control | Best When |
| --- | --- | --- | --- | --- |
| Hosted API (Pay-per-token) | $0 | Linear per 1M tokens | Vendor DPA / Zero-Data-Retention | Low/spiky volume, rapid prototyping, frontier models |
| Self-Hosted On-Demand GPUs | High (hourly floor) | Near $0 up to capacity | Full VPC / Air-gapped | Medium steady volume or strict data residency |
| Self-Hosted Reserved / CUD GPUs | 30–50% lower fixed | Near $0 up to capacity | Full VPC | High, predictable 24×7 volume (> break-even) |
| Hybrid (Self-Hosted Base + API Burst) | Sized for base load | API pays only for peaks | Split by sensitivity tier | Enterprise platforms with sharp daytime peaks |

## 7. Decision Guide & Trade-Offs

### When to choose what
- Default to **Hosted API** (with Zero-Data-Retention DPA) until monthly spend crosses break-even OR regulatory/security policy mandates in-VPC self-hosting.
- Use **Hybrid Architecture** at scale: run Reserved self-hosted GPUs for your steady 24×7 baseline (~60–70% utilization!) and overflow daytime spikes to Hosted API or on-demand GPUs.

### Key trade-offs & limitations
- Chasing 90% GPU utilization minimizes $/token but leaves zero burst headroom, hurting p95 TTFT/TPOT SLOs.
- Aggressive model routing (sending easy queries to an 8B model) saves 60% cost, but requires a golden eval set to ensure quality does not silently drop.

## 8. Practical Code Example (stdlib Python)

### Hosted vs Self-Hosted Break-Even & Realized $/1M Tokens (stdlib Python)

Computes realistic self-hosted cost per million tokens (factoring in utilization, HA replicas, and ops overhead) and exact monthly break-even volume vs a hosted API.

```python
def finops_breakeven(
    gpus_per_replica: int, ha_replicas: int, gpu_hourly_usd: float,
    ops_monthly_usd: float, fleet_peak_tok_s: float, avg_utilization: float,
    hosted_blended_usd_per_1m: float
) -> dict:
    """Theoretical break-even model between self-hosted GPUs and a hosted API."""
    monthly_gpu_usd = gpus_per_replica * ha_replicas * gpu_hourly_usd * 730
    total_fixed_usd = monthly_gpu_usd + ops_monthly_usd
    monthly_tokens_m = (fleet_peak_tok_s * avg_utilization * 730 * 3600) / 1_000_000
    realized_usd_per_1m = total_fixed_usd / monthly_tokens_m if monthly_tokens_m > 0 else float("inf")
    breakeven_m_tokens = total_fixed_usd / hosted_blended_usd_per_1m
    return {
        "monthly_fixed_usd": round(total_fixed_usd, 2),
        "realized_self_hosted_usd_per_1m": round(realized_usd_per_1m, 3),
        "breakeven_million_tokens_per_month": round(breakeven_m_tokens, 1),
        "winner_at_this_util": "Self-Hosted" if realized_usd_per_1m < hosted_blended_usd_per_1m else "Hosted API",
    }

if __name__ == "__main__":
    print("At 15% util:", finops_breakeven(2, 2, 3.0, 2500, 3000, 0.15, 1.50))
    print("At 55% util:", finops_breakeven(2, 2, 3.0, 2500, 3000, 0.55, 1.50))
```

**Why this matters:** With the exact same GPUs, at 15% utilization self-hosted costs ~$9.50/1M tokens (Hosted API wins easily!), while at 55% utilization it drops to ~$2.59/1M tokens — showing why utilization is the single biggest lever in AI FinOps.

## 9. Hands-On Exercises

1. Run Calculators 5, 6, and 7 (`GPU Rental`, `Hosted vs Self-Hosted`, `Cost per 1M Tokens`) for your team's realistic monthly volume and export a 1-paragraph CFO summary.
2. List 3 ways Project Bastion can cut its monthly LLM bill by 50% without reducing analyst answer quality.

## 10. Troubleshooting Scenarios

| Symptom | Likely Root Cause | Concrete Fix |
| --- | --- | --- |
| Monthly LLM bill tripled overnight with no user growth | A new ReAct agent loop lacked `max_steps` or a prompt change broke Prefix Caching | Slice Gateway cost logs by `(workflow, tenant_id, model)` and enforce hard per-run and per-tenant daily budgets |

## 11. Security & Multi-Tenancy Considerations

- Unmetered AI endpoints are a direct **FinOps + Security** vulnerability (wallet-draining DoS). Enforce hard per-tenant daily/monthly token & dollar quotas at the AI Gateway with automated circuit breakers.

## 12. Production Operational Considerations

- Tag every LLM call with `tenant_id`, `feature_id`, `model`, and `env` so FinOps dashboards show exact unit economics (`$/resolved_ticket`, `$/active_user/month`).

## 13. Measurable Acceptance Criteria

- [ ] Can compute realized self-hosted $/1M tokens including utilization, HA, and ops overhead.
- [ ] Can build a defensible Hosted vs Self-Hosted vs Hybrid executive recommendation.

## 14. Recall Quiz (with Answers)

**Q1. Why do naive self-hosted vs hosted API comparisons often underestimate self-hosted costs by 3–5×?**

<details><summary>Show answer</summary>

They divide hourly GPU rent by peak 100%-utilization benchmark throughput while ignoring realistic diurnal utilization (20–45%), N+1 high availability replicas, and platform engineering/SRE maintenance costs.

</details>

**Q2. What is the 'Hybrid FinOps' strategy for spiky enterprise AI traffic?**

<details><summary>Show answer</summary>

Size Reserved self-hosted GPUs for the steady 24×7 baseline (keeping utilization high at 60–70%) and route daytime peaks or frontier-model escalations to a pay-per-token Hosted API.

</details>

## 15. Principal Engineer Interview & Architecture-Review Questions

**1. Your CFO says our AI spend jumped from $15K/mo to $90K/mo and wants a 50% reduction in 30 days without hurting quality. What is your plan?**
- *Strong Principal-level answer:* 1) Attribute spend by feature/tenant/model to find the top 2 cost drivers; 2) enforce prefix-stable prompts + Automatic Prefix Caching; 3) route 70–80% of simple classification/extraction calls from frontier models to small 8B/mini models verified on our golden eval set; 4) cap agent `max_steps` and output verbosity; 5) right-size or scale-to-zero idle dev/staging GPUs and evaluate reserved commitments for steady baseline.

## 16. References & Further Reading

- [FinOps Foundation — Cloud & AI FinOps Framework](https://www.finops.org/framework/) — Inform, Optimize, Operate lifecycle applied to GPU and token economics.

---

## Navigation

[← INFRA-012](INFRA-012.md) · [Specialization Index](../tracks/advanced-ai-infrastructure.md) · [Calculator Hub](../calculators/index.html) · [Visual HTML](html/INFRA-013.html) · [INFRA-014 →](INFRA-014.md)
