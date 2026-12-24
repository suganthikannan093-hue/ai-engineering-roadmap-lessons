# Advanced AI Infrastructure Specialization (15 Modules + 11 Interactive Calculators)

> **Purpose:** A complete, layman-friendly **15-module specialization** taking you from GPU hardware fundamentals to designing a secure, reliable, cost-governed **Production AI Platform** on Kubernetes. Every module is published in both **Markdown** and **visual HTML** with plain-English intuition, diagrams, worked numerical examples, runnable Python code, troubleshooting, security, and interactive quizzes.

- **Status (Dec 24, 2026):** **COMPLETE** — All **15 modules** ([INFRA-001](../supplements/INFRA-001.md)–[INFRA-015](../supplements/INFRA-015.md)) and all **11 interactive calculators** ([Calculator Hub](../calculators/index.html)) are live!
- **Interactive progress tracker:** [Personalized 8-Week Learning Dashboard](personalized-learning-dashboard.html)
- **Other learning paths:** [← All 3 Learning Paths](../index.html) · [Personalized 8-Week Track](personalized-ai-platform-architect.md) · [29-Week (203-Day) Roadmap](../roadmap.md) · [Publishing Tracker](../PUBLISHING_PROGRESS.md)

---

## Learning Sequence at a Glance

```text
 FOUNDATIONS                  MEMORY & PRECISION             SCALE-OUT SERVING
 [INFRA-001 GPU Hardware]  -> [INFRA-003 Formats & Quant] -> [INFRA-005 Distributed Inference]
 [INFRA-002 Software Stack]   [INFRA-004 GPU Memory]         [INFRA-006 Optimization]
                                                             [INFRA-007 Orchestration]
                                                                       |
 INTERCONNECT & KUBERNETES    OPERATIONS & ECONOMICS                   v
 [INFRA-008 GPU Networking]-> [INFRA-011 AI Reliability]  -> [INFRA-014 AI Supply-Chain Security]
 [INFRA-009 Disaggregated]    [INFRA-012 Autoscaling]        [INFRA-015 Production AI Platform]
 [INFRA-010 K8s GPU Infra]    [INFRA-013 AI FinOps]
```

---

## Module Index (All 15 Modules Published)

| # | Module | Core Topics | Markdown | Visual HTML |
|---:|---|---|---|---|
| 1 | GPU Hardware Architecture | SMs, CUDA/Tensor Cores, HBM vs GDDR, bandwidth, roofline | [INFRA-001](../supplements/INFRA-001.md) | [INFRA-001.html](../supplements/html/INFRA-001.html) |
| 2 | GPU Software Stack | Drivers, CUDA, Container Toolkit, GPU Operator, DCGM | [INFRA-002](../supplements/INFRA-002.md) | [INFRA-002.html](../supplements/html/INFRA-002.html) |
| 3 | Model Formats & Quantization | Safetensors, GGUF, FP16/BF16/FP8/INT4, AWQ, GPTQ | [INFRA-003](../supplements/INFRA-003.md) | [INFRA-003.html](../supplements/html/INFRA-003.html) |
| 4 | GPU Memory Management | Weights, KV cache, PagedAttention, fragmentation, OOM | [INFRA-004](../supplements/INFRA-004.md) | [INFRA-004.html](../supplements/html/INFRA-004.html) |
| 5 | Distributed Inference | Data, Tensor, Pipeline, Expert & Context Parallelism | [INFRA-005](../supplements/INFRA-005.md) | [INFRA-005.html](../supplements/html/INFRA-005.html) |
| 6 | Inference Optimization | Continuous batching, prefix caching, chunked prefill, speculative | [INFRA-006](../supplements/INFRA-006.md) | [INFRA-006.html](../supplements/html/INFRA-006.html) |
| 7 | Inference Orchestration | llama.cpp, vLLM, SGLang, TRT-LLM, KServe, Ray, llm-d, Gateway API | [INFRA-007](../supplements/INFRA-007.md) | [INFRA-007.html](../supplements/html/INFRA-007.html) |
| 8 | GPU Networking | PCIe, NVLink, NCCL, InfiniBand, GPUDirect RDMA | [INFRA-008](../supplements/INFRA-008.md) | [INFRA-008.html](../supplements/html/INFRA-008.html) |
| 9 | Disaggregated Inference | Separate Prefill & Decode pools, RDMA KV transfer | [INFRA-009](../supplements/INFRA-009.md) | [INFRA-009.html](../supplements/html/INFRA-009.html) |
| 10 | Kubernetes GPU Infrastructure | Tainted SKU pools, MIG vs Time-Slicing, NVMe model lifecycle | [INFRA-010](../supplements/INFRA-010.md) | [INFRA-010.html](../supplements/html/INFRA-010.html) |
| 11 | AI Reliability | TTFT, TPOT, p99 ITL, Queue latency, Goodput, Burn-Rate SLOs | [INFRA-011](../supplements/INFRA-011.md) | [INFRA-011.html](../supplements/html/INFRA-011.html) |
| 12 | Autoscaling | KV% & queue depth signals, cold starts, scale-to-zero | [INFRA-012](../supplements/INFRA-012.md) | [INFRA-012.html](../supplements/html/INFRA-012.html) |
| 13 | AI FinOps | $/1M tokens, $/task, Hosted vs Self-Hosted break-even | [INFRA-013](../supplements/INFRA-013.md) | [INFRA-013.html](../supplements/html/INFRA-013.html) |
| 14 | AI Supply-Chain Security | Provenance, Safetensors, Cosign signing, licensing, AI-BOM | [INFRA-014](../supplements/INFRA-014.md) | [INFRA-014.html](../supplements/html/INFRA-014.html) |
| 15 | Production AI Platform Architecture | Capstone: 6-plane multi-tenant platform, canary gates, ADRs | [INFRA-015](../supplements/INFRA-015.md) | [INFRA-015.html](../supplements/html/INFRA-015.html) |

---

## All 11 Interactive Calculators (Live)

| # | Calculator | Primary Modules | Status |
|---:|---|---|---|
| 1 | [Model Weight Memory](../calculators/model-weight-memory.html) | [INFRA-003](../supplements/INFRA-003.md) | **Live** |
| 2 | [KV Cache Memory](../calculators/kv-cache-memory.html) | [INFRA-004](../supplements/INFRA-004.md) | **Live** |
| 3 | [Total GPU VRAM Sizing](../calculators/total-gpu-vram-sizing.html) | [INFRA-004](../supplements/INFRA-004.md), [INFRA-005](../supplements/INFRA-005.md) | **Live** |
| 4 | [Quantization Comparison](../calculators/quantization-comparison.html) | [INFRA-003](../supplements/INFRA-003.md) | **Live** |
| 5 | [GPU Rental Cost](../calculators/gpu-rental-cost.html) | [INFRA-013](../supplements/INFRA-013.md) | **Live** |
| 6 | [Hosted API vs Self-Hosted Cost](../calculators/hosted-vs-self-hosted-cost.html) | [INFRA-013](../supplements/INFRA-013.md) | **Live** |
| 7 | [Cost per Million Tokens & per Task](../calculators/cost-per-million-tokens.html) | [INFRA-013](../supplements/INFRA-013.md) | **Live** |
| 8 | [Inference Throughput (Roofline)](../calculators/inference-throughput.html) | [INFRA-001](../supplements/INFRA-001.md), [INFRA-006](../supplements/INFRA-006.md) | **Live** |
| 9 | [GPU Utilization & Idle Waste](../calculators/gpu-utilization.html) | [INFRA-011](../supplements/INFRA-011.md), [INFRA-013](../supplements/INFRA-013.md) | **Live** |
| 10 | [Capacity Planning (Fleet Sizing)](../calculators/capacity-planning.html) | [INFRA-012](../supplements/INFRA-012.md), [INFRA-013](../supplements/INFRA-013.md) | **Live** |
| 11 | [SLO & Error Budgets](../calculators/slo-error-budgets.html) | [INFRA-011](../supplements/INFRA-011.md) | **Live** |

*All calculators present **theoretical sizing estimates** with explicit input units, assumptions, formulas, and limitations.*

---

## Navigation

- [← Home (All 3 Learning Paths)](../index.html) · [Personalized 8-Week Track](personalized-ai-platform-architect.md) · [Interactive Dashboard](personalized-learning-dashboard.html) · [Calculator Hub](../calculators/index.html)
