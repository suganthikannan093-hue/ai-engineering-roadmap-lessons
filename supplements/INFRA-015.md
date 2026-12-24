# INFRA-015: Production AI Platform Architecture (Capstone: Gateways, Routing, Multi-Tenancy, Security Isolation, Observability, FinOps & ADRs)

> **Specialization:** [Advanced AI Infrastructure](../tracks/advanced-ai-infrastructure.md) · **Visual HTML:** [INFRA-015.html](html/INFRA-015.html)
> **Estimated study duration:** 90–120 min · **Prerequisites:** [INFRA-001..014 (All Prior Modules)](../tracks/advanced-ai-infrastructure.md), [Personalized 8-Week Track](../tracks/personalized-ai-platform-architect.md)
- **Related interactive calculators:** [All 11 Interactive Calculators](../calculators/index.html)

---

## 1. Learning Objectives

- Synthesize all 14 prior INFRA modules into one cohesive, multi-tenant **Production AI Platform Reference Architecture** (extending Project Bastion)
- Design the 6 platform planes cleanly: Edge/AI Gateway, Application/RAG/Agent Plane, Inference & Routing Plane, Security & Governance Plane, Observability & Eval Plane, and GitOps Infrastructure Plane
- Make Principal-level trade-off decisions when Business Velocity, Reliability (SLOs), Security (Zero Trust), and FinOps (Budget) directly conflict — and document them in an executive ADR

## 2. Concise Summary

Welcome to the **Advanced AI Infrastructure Capstone**! In the real world, nobody asks a Principal AI Platform Architect to solve 'just KV cache' or 'just Kubernetes taints' in isolation — they ask you to design an entire secure, multi-tenant, cost-governed, 99.5%-SLO production AI platform that dozens of product teams can build on safely. This module pulls every piece together into a complete blueprint.

## 3. Plain-English Intuition & Problem-Driven Explanation

### Start here: plain-English intuition
Think of designing a **modern international airport** rather than a single airplane. Passengers (user requests) enter through **Passport Control & Customs (AI Gateway)** where identity, quotas, and contraband (PII/prompt injections) are checked. They walk to the right **Terminal (Application/RAG/Agent Plane)** where lounges are strictly separated by ticket class (tenant isolation + ACL-filtered RAG). **Air Traffic Control (Inference-Aware Router)** matches flights to warm planes (**vLLM / Hosted API Hybrid Fleet**). **Control Tower Radar (Observability + Evals + FinOps)** watches every takeoff delay (TTFT), airspeed (TPOT), fuel burn ($/1M tokens), and safety anomaly in real time — and every runway change is rolled out safely with **Canary Gates & GitOps**!

### What problem existed before this?
Without a shared AI Platform, every product team builds its own ad-hoc scripts calling random LLM API keys hardcoded in `.env` files — leading to shadow AI spend, zero PII/prompt-injection guardrails, leaked customer data across tenants, broken 5-second tail latencies, and impossible compliance audits.

### Why were previous approaches insufficient?
Point solutions ('just buy a guardrail SaaS' or 'just deploy one vLLM pod') leave massive gaps between routing, tenant isolation, RAG ACLs, supply-chain signing, autoscaling, and cost attribution.

### So you use Production AI Platform Architecture
Build a **layered, GitOps-managed Production AI Platform** (Project Bastion's full architecture) with one mandatory **AI Gateway**, clean **Bounded Contexts** (Day 93), **Defense-in-Depth Security** (breaking the Lethal Trifecta + signed Safetensors + MIG/Whole-GPU isolation), **Hybrid Inference** (Reserved self-hosted base + Hosted API overflow), and **Continuous Evaluation + Burn-Rate SLOs**.

### How it works internally
- **1. Edge & AI Gateway Plane:** OIDC/JWT auth, per-tenant token/dollar quotas, semantic & tier-based model routing (8B vs 70B vs Frontier), automatic circuit-breaker fallback, PII redaction, and RFC 9457 / SSE API contract (Day 100).
- **2. Application, RAG & Agent Plane:** ACL-pre-filtered Hybrid + Rerank + Parent-Doc RAG (Days 85–91), durable Postgres-checkpointed stateful workflows/agents with hard budgets, human-in-the-loop interrupts, and session taint-tracking (Days 92–99).
- **3. Inference & Routing Plane:** Kubernetes Gateway API Inference Extension / `llm-d` routing by KV% + queue + prefix affinity across vLLM pools (INFRA-005..009), plus Hosted API fallback behind an Anti-Corruption Layer.
- **4. Security & Supply-Chain Plane:** Private signed Safetensors model registry + Cosign/Kyverno admission gate + default-deny GPU pod internet egress (INFRA-014) + MIG/Whole-GPU tenant isolation (INFRA-010) + strict frontend CSP.
- **5. Observability, Eval & FinOps Plane:** OpenTelemetry traces across Gateway -> RAG -> LLM, Prometheus Goodput SLOs (p95 TTFT, p95 TPOT, p99 ITL, clean stream finish — INFRA-011), CI golden eval gates (RAGAS + red-team), and per-tenant/per-task FinOps dashboards (INFRA-013).
- **6. GitOps & Deployment Plane:** Terraform/KCC for tainted GKE GPU node pools + Helm + ArgoCD progressive canary rollouts (5% -> 25% -> 100% gated on Goodput SLO + Eval score, with instant rollback).

### DevOps / Kubernetes analogy (and where it breaks down)
- **Analogy:** A Production AI Platform is an **Internal Developer Platform (IDP)** (like Backstage + Envoy Gateway + ArgoCD + Prometheus) extended with GPU-aware scheduling, probabilistic evaluation gates, and token-level FinOps & security.
- **Where the analogy breaks down:** In traditional IDPs, once a microservice passes unit tests and returns HTTP 200 < 100 ms, you know it works. In an AI Platform, **model behavior is probabilistic and non-stationary** — a prompt tweak, new PDF batch, or model quantization can pass every HTTP 200 health check while silently degrading faithfulness or safety, so **continuous evals and trust-tier security boundaries** are first-class platform primitives!

> **Memorable principle:** A Principal AI Platform Architect doesn't optimize one layer in isolation — they balance Reliability, Security, Velocity, and FinOps through clean boundaries, paved roads, and measurable gates.

## 4. Visual Architecture & Request / Data Flow

```text
Users / Apps (REST + SSE /v1/...)
              |
              v
+-------------------------------------------------------------------+
| 1. AI GATEWAY: Auth | Tenant Quotas | Tier Router | PII/Guardrail |
+-------------------------------------------------------------------+
       |                                      |
       v                                      v
+-------------------------------+   +-------------------------------+
| 2. RAG & AGENT PLANE          |   | 5. OBSERVABILITY & FINOPS     |
| - Pre-filtered Hybrid+Rerank  |   | - OTel Traces + Goodput SLOs  |
| - Checkpointed Workflows      |   | - CI Golden & Red-Team Evals  |
| - Taint Guard + Human Gate    |   | - $/1M Tokens & $/Tenant      |
+-------------------------------+   +-------------------------------+
       |
       v
+-------------------------------------------------------------------+
| 3. INFERENCE & ROUTING PLANE (K8s Gateway API Inf. Ext. / llm-d)  |
|  [Self-Hosted vLLM: Reserved Base]  <--fallback-->  [Hosted APIs] |
+-------------------------------------------------------------------+
       |
       v
+-------------------------------------------------------------------+
| 4. GPU K8s + SUPPLY-CHAIN SECURITY (GitOps / ArgoCD / Terraform)  |
| Tainted SKU Pools | MIG/Whole GPU | Signed Safetensors | No Egress|
+-------------------------------------------------------------------+
```

*Project Bastion Production AI Platform Reference Architecture: 6 cohesive planes managed declaratively via GitOps.*

## 5. Worked Numerical Examples (Theoretical Estimates)

> *Note: All calculations below are **theoretical estimates** derived from published hardware/model formulas, not measured hardware benchmarks.*

### Capstone Trade-Off Exercise: Resolving a 4-Way Executive Conflict (Theoretical)

Scenario: Product wants a 70B RAG + Agent copilot launched in 3 weeks for 500 enterprise tenants; Security demands zero cross-tenant data leakage and no public internet model pulls; SRE demands 99.5% Goodput (p95 TTFT < 1 s, TPOT < 50 ms); CFO caps infra spend at **$15,000/month**. **Principal Resolution:** (1) Self-host **Llama-3.1-70B FP8** on `2× H100` (`$4,380/mo` on-demand, or `4× H100` Reserved at ~$6,200/mo for HA baseline) + `2× L4` (`~$1,100/mo`) for embeddings/reranker; (2) Route 70% of simple triage/classification to an **8B FP8** model on L4/MIG; (3) Overflow peak daytime spikes to a Zero-Data-Retention Hosted API (`~$2,500/mo` variable) -> total **~$9,800–$11,500/mo** (under CFO's $15K cap!); (4) Enforce SQL pre-filtered tenant ACLs, signed internal Safetensors mirror, session taint-tracking, and human approval on all writes; (5) Ship behind a 5%->25%->100% ArgoCD canary gated on automated 30-question RAGAS + red-team evals.

## 6. Technology & Pattern Comparison

| Deployment Strategy | Rollout Speed | Risk of Silent Regression | When to Use |
| --- | --- | --- | --- |
| Shadow / Dark Launch | Zero user impact | Lowest (compare old vs new offline) | New base model, quantization change (BF16->FP8), new retriever |
| Canary (5% -> 25% -> 100%) | Hours–days | Low (auto-rollback on SLO/eval drop) | Prompt updates, vLLM upgrades, routing policy changes |
| Blue / Green | Instant cutover | Medium (needs 2× temporary GPU capacity) | Major CUDA/driver or vector-DB re-index migrations |

## 7. Decision Guide & Trade-Offs

### When to choose what
- Always build the **AI Gateway + Observability/FinOps metering FIRST** — it gives immediate visibility, cost control, and auth across every team before you ever self-host a single GPU.
- Use **Shadow Deployment** before rolling out any new model weight or quantization level, then **Canary** gated on Goodput SLOs and Faithfulness evals.

### Key trade-offs & limitations
- Centralized AI Gateway adds ~5–15 ms of proxy overhead, which is negligible next to a 500–2,000 ms LLM call and pays for itself 100× over in security, routing, fallback, and FinOps governance.
- Multi-region Active-Active GPU fleets double fixed GPU floor cost — most enterprises run Active-Passive or Active-Self-Hosted + Multi-Region Hosted API failover instead.

## 8. Practical Code Example (stdlib Python)

### Platform Canary Promotion Gate (Goodput + Eval + Security + FinOps) in Python

A Principal-grade automated rollout gate that promotes a canary model release ONLY when Reliability, Quality, Security, and Unit Economics all pass simultaneously.

```python
def evaluate_canary_release(baseline: dict, canary: dict) -> tuple[bool, list[str]]:
    """Automated multi-dimensional promotion gate for AI platform rollouts."""
    reasons = []
    if canary["goodput_pct"] < 99.5:
        reasons.append(f"FAIL Reliability: goodput {canary['goodput_pct']}% < 99.5%")
    if canary["p95_ttft_ms"] > baseline["p95_ttft_ms"] * 1.15:
        reasons.append(f"FAIL Latency: p95 TTFT regressed >15% ({canary['p95_ttft_ms']}ms)")
    if canary["faithfulness_pct"] < baseline["faithfulness_pct"] - 1.0:
        reasons.append(f"FAIL Quality: faithfulness dropped ({canary['faithfulness_pct']}%)")
    if canary["redteam_pass_pct"] < 100.0 or canary["acl_leaks"] > 0:
        reasons.append("CRITICAL Security: red-team or ACL check failed!")
    if canary["usd_per_1k_tasks"] > baseline["usd_per_1k_tasks"] * 1.10:
        reasons.append(f"FAIL FinOps: cost per 1K tasks rose >10% (${canary['usd_per_1k_tasks']})")
    return (len(reasons) == 0), reasons

if __name__ == "__main__":
    base = {"goodput_pct": 99.7, "p95_ttft_ms": 600, "faithfulness_pct": 94.0, "redteam_pass_pct": 100.0, "acl_leaks": 0, "usd_per_1k_tasks": 4.20}
    cand = {"goodput_pct": 99.6, "p95_ttft_ms": 540, "faithfulness_pct": 93.8, "redteam_pass_pct": 100.0, "acl_leaks": 0, "usd_per_1k_tasks": 2.95}
    ok, errs = evaluate_canary_release(base, cand)
    print("Canary decision:", "PROMOTE TO 100%" if ok else f"ROLLBACK -> {errs}")
```

**Why this matters:** This single gate encodes Principal-level platform thinking: a cheaper quantized model (`$2.95` vs `$4.20` per 1K tasks) promotes automatically ONLY because it also preserved Goodput, TTFT, Faithfulness, and 100% Security compliance.

## 9. Hands-On Exercises

1. Produce your capstone **Project Bastion Executive Architecture RFC** (2 pages) with a C4 Container diagram, 6-plane breakdown, monthly FinOps budget (using Calculators 3, 6, 10, 11), threat model, and 3 explicit ADRs.
2. Defend your capstone architecture aloud in 10 minutes as if presenting to a VP of Engineering, CISO, and CFO.

## 10. Troubleshooting Scenarios

| Symptom | Likely Root Cause | Concrete Fix |
| --- | --- | --- |
| Product teams bypass the AI Gateway and call external LLM APIs directly | Gateway adds friction (slow onboarding, missing streaming/tool-call features) | Make the paved road the easiest road: expose a standard OpenAI-compatible SDK endpoint, self-service API keys via GitOps, and block direct external LLM domains via egress proxy |

## 11. Security & Multi-Tenancy Considerations

- Combine **every** layer: OIDC auth + tenant quotas at Gateway -> SQL pre-filtered RAG ACLs + trust tiers -> Session taint-tracking + human approval on writes -> Signed Safetensors + Kyverno + MIG/Whole-GPU + no internet egress -> Immutable audit logs.

## 12. Production Operational Considerations

- Run quarterly **Game Days** simulating: (1) an entire GPU zone outage (verify Hosted API circuit-breaker fallback), (2) a poisoned external document (verify indirect prompt injection + CSP defense), and (3) a 5× traffic spike (verify KEDA + admission control).

## 13. Measurable Acceptance Criteria

- [ ] Can design and defend a complete 6-plane multi-tenant Production AI Platform covering Reliability, Security, Scalability, and FinOps.
- [ ] Has a written capstone RFC + ADR set with explicit revisit triggers ready for Staff/Principal architecture interviews.

## 14. Recall Quiz (with Answers)

**Q1. Why should an AI Platform build the AI Gateway and FinOps/Eval telemetry BEFORE self-hosting GPUs?**

<details><summary>Show answer</summary>

The Gateway immediately gives auth, quotas, PII guardrails, cost attribution, and an Anti-Corruption Layer over hosted APIs — letting you measure real token volume and break-even economics before committing to fixed GPU spend.

</details>

**Q2. Why are Shadow + Canary rollouts with Eval gates mandatory for model upgrades?**

<details><summary>Show answer</summary>

Because a new model or quantization can pass every HTTP 200 and latency check while silently degrading faithfulness, JSON formatting, or safety refusal rates.

</details>

## 15. Principal Engineer Interview & Architecture-Review Questions

**1. Design a multi-tenant Enterprise AI Platform on Kubernetes serving 20 internal product teams with strict security, 99.5% Goodput SLO, and a tight budget. Walk through your architecture and top 3 trade-offs.**
- *Strong Principal-level answer:* Present the 6-plane architecture (AI Gateway -> ACL-filtered RAG & Bounded Agents -> Inference-Aware vLLM + Hosted API Hybrid -> Signed Safetensors + MIG/Whole-GPU K8s -> OTel/Goodput/Eval/FinOps -> GitOps Canary). Highlight 3 explicit trade-offs: (1) Hybrid Reserved-Base + API-Burst over 100% self-hosted to protect FinOps utilization; (2) Colocated Chunked Prefill over Disaggregated until fleet >= 16–32 GPUs; (3) Paved-road OpenAI-compatible Gateway with hard tenant quotas and taint-tracking over bespoke per-team stacks.

## 16. References & Further Reading

- [Google Cloud Architecture Center — AI & ML Reference Architectures](https://cloud.google.com/architecture/ai-ml) — GKE GPU serving, Ray/vLLM, and enterprise AI governance patterns.
- [NIST AI RMF 1.0 & OWASP GenAI Security Project](https://genai.owasp.org/) — Enterprise AI security and risk governance frameworks.

---

## Navigation

[← INFRA-014](INFRA-014.md) · [Specialization Index](../tracks/advanced-ai-infrastructure.md) · [Calculator Hub](../calculators/index.html) · [Visual HTML](html/INFRA-015.html) · [Personalized 8-Week Track →](../tracks/personalized-ai-platform-architect.md)
