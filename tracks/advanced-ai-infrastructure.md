# Advanced AI Infrastructure Specialization

> **Purpose:** A 15-module specialization that takes an experienced Kubernetes / cloud / platform engineer from GPU hardware fundamentals to designing a secure, reliable, cost-governed **production AI platform**. It complements the [29-week (203-day) comprehensive roadmap](../roadmap.md) and the [Personalized 8-Week Accelerated Track](personalized-ai-platform-architect.md) without changing any original Day 1–203 numbering.

- **Status (Publishing Day 3 — Dec 24, 2026):** Modules [INFRA-001](../supplements/INFRA-001.md)–[INFRA-004](../supplements/INFRA-004.md) published in Markdown and visual HTML. `INFRA-005`–`INFRA-015` are scheduled across Batches 4–12.
- **Calculators:** [Calculator Hub](../calculators/index.html) — [1. Model Weight Memory](../calculators/model-weight-memory.html), [2. KV Cache Memory](../calculators/kv-cache-memory.html), [3. Total GPU VRAM Sizing](../calculators/total-gpu-vram-sizing.html) live; Calculators 4–11 scheduled.
- **Link policy:** Published items are clickable relative links. Not-yet-published items (`INFRA-005`–`INFRA-015`, Days 84–203, Calculators 4–11) appear as inline code and will be upgraded to links as their batches land.
- **Publishing tracker:** [PUBLISHING_PROGRESS.md](../PUBLISHING_PROGRESS.md)

---

## Who This Specialization Is For

- Platform / DevOps / SRE engineers who already run Kubernetes and want to operate **GPU inference** correctly.
- Architects preparing for **Staff/Principal** interviews on AI infrastructure, system design, and AI security.
- Security engineers who need to understand the infrastructure attack surface: model artifacts, GPU sharing, multi-tenant KV caches, and supply chain.

**Assumed background:** Linux, containers, Kubernetes scheduling and networking, GitOps, observability basics, and the LLM inference lifecycle from [Day 22](../lessons/day-022.md)/[Day 24](../lessons/day-024.md).

---

## Learning Sequence at a Glance

```
 FOUNDATIONS                 MEMORY & PRECISION            SCALE-OUT SERVING
 [INFRA-001 GPU Hardware] -> [INFRA-003 Formats & Quant] -> [INFRA-005 Distributed Inference]
 [INFRA-002 GPU Software] -> [INFRA-004 GPU Memory Mgmt] -> [INFRA-006 Inference Optimization]
                                                          -> [INFRA-007 Inference Orchestration]
        |                                                          |
        v                                                          v
 INTERCONNECT & PLACEMENT                                   OPERATIONS & ECONOMICS
 [INFRA-008 GPU Networking] -> [INFRA-009 Disaggregated] -> [INFRA-011 AI Reliability]
 [INFRA-010 Kubernetes GPU]                                 [INFRA-012 Autoscaling]
                                                            [INFRA-013 AI FinOps]
                                                                   |
                                                                   v
 SECURITY & CAPSTONE: [INFRA-014 AI Supply-Chain Security] -> [INFRA-015 Production AI Platform Architecture]
```

Recommended order is numeric (INFRA-001 → INFRA-015). Modules 001–004 are the prerequisites for everything that follows, because every later sizing, scaling, and cost decision depends on understanding hardware bottlenecks and memory budgets.

---

## Module Index (All 15 Mandatory Modules)

| # | Module | Core topics | Status | Markdown | Visual HTML |
|---:|---|---|---|---|---|
| 1 | GPU Hardware Architecture | SMs, CUDA cores, Tensor Cores, memory hierarchy, HBM vs GDDR, bandwidth, compute- vs memory-bound | **Published** | [INFRA-001](../supplements/INFRA-001.md) | [INFRA-001.html](../supplements/html/INFRA-001.html) |
| 2 | GPU Software Stack | NVIDIA drivers, CUDA, CUDA libraries, Container Toolkit, GPU Operator, device plugins, DCGM, compatibility | **Published** | [INFRA-002](../supplements/INFRA-002.md) | [INFRA-002.html](../supplements/html/INFRA-002.html) |
| 3 | Model Formats and Quantization | GGUF, Safetensors, FP32/FP16/BF16/FP8/INT8/INT4, GPTQ, AWQ, mixed precision, quality trade-offs | **Published** | [INFRA-003](../supplements/INFRA-003.md) | [INFRA-003.html](../supplements/html/INFRA-003.html) |
| 4 | GPU Memory Management | Weights, quantization overhead, KV cache, runtime buffers, fragmentation, CPU offloading, OOM troubleshooting | **Published** | [INFRA-004](../supplements/INFRA-004.md) | [INFRA-004.html](../supplements/html/INFRA-004.html) |
| 5 | Distributed Inference | Tensor, pipeline, data, expert, and context parallelism; multi-GPU and multi-node | Scheduled (Batch 4) | `INFRA-005` | `INFRA-005.html` |
| 6 | Inference Optimization | PagedAttention, prefix caching, continuous batching, chunked prefill, speculative decoding, KV cache optimization, throughput vs latency | Scheduled (Batch 4) | `INFRA-006` | `INFRA-006.html` |
| 7 | Inference Orchestration | llama.cpp, vLLM, SGLang, TensorRT-LLM, KServe, Ray Serve, llm-d, Gateway API Inference Extension, inference-aware routing | Scheduled (Batch 5) | `INFRA-007` | `INFRA-007.html` |
| 8 | GPU Networking | PCIe, NVLink, NCCL, InfiniBand, RDMA, inter-node communication, distributed communication overhead | Scheduled (Batch 6) | `INFRA-008` | `INFRA-008.html` |
| 9 | Disaggregated Inference | Compute-bound prefill, bandwidth-bound decode, separate worker pools, KV cache transfers, independent scaling | Scheduled (Batch 6) | `INFRA-009` | `INFRA-009.html` |
| 10 | Kubernetes GPU Infrastructure | GPU node pools, scheduling, resource management, MIG, time-slicing, workload isolation, model loading and lifecycle | Scheduled (Batch 7) | `INFRA-010` | `INFRA-010.html` |
| 11 | AI Reliability | TTFT, TPOT, inter-token latency, queue latency, tail latency, throughput, availability, GPU utilization, reliability SLOs | Scheduled (Batch 8) | `INFRA-011` | `INFRA-011.html` |
| 12 | Autoscaling | CPU- vs GPU-based, request-, token-, and queue-depth scaling, KV cache pressure, cold starts, scale-to-zero | Scheduled (Batch 9) | `INFRA-012` | `INFRA-012.html` |
| 13 | AI FinOps | Cost per million tokens / task / tenant, utilization, hosted vs self-hosted, GPU rental economics, break-even, capacity planning | Scheduled (Batch 10) | `INFRA-013` | `INFRA-013.html` |
| 14 | AI Supply-Chain Security | Model provenance, trusted artifacts, licensing, signed container images, dependencies, integrity verification, secure lifecycle | Scheduled (Batch 11) | `INFRA-014` | `INFRA-014.html` |
| 15 | Production AI Platform Architecture | Gateways, routing, multi-tenancy, security isolation, observability, deployment strategies, cost governance, reliability, ADRs | Scheduled (Batch 12) | `INFRA-015` | `INFRA-015.html` |

---

## Module Details: Prerequisites, Outcomes & Practice

### Published modules

#### [INFRA-001: GPU Hardware Architecture](../supplements/INFRA-001.md) · [HTML](../supplements/html/INFRA-001.html)
- **Prerequisites:** [Day 24](../lessons/day-024.md), [Day 43](../lessons/day-043.md)
- **You will be able to:** map SMs, CUDA/Tensor Cores and the memory hierarchy; apply the roofline model to prefill vs decode; compute theoretical decode ceilings from bandwidth.
- **Practice:** stdlib roofline estimator; GPU SKU selection exercise.

#### [INFRA-002: GPU Software Stack](../supplements/INFRA-002.md) · [HTML](../supplements/html/INFRA-002.html)
- **Prerequisites:** [INFRA-001](../supplements/INFRA-001.md), [Day 57](../lessons/day-057.md)
- **You will be able to:** explain driver vs user-space CUDA split, Container Toolkit/CDI injection, GPU Operator, device plugins, DCGM; diagnose driver/CUDA skew.
- **Practice:** CI/GitOps compatibility validator.

#### [INFRA-003: Model Formats and Quantization](../supplements/INFRA-003.md) · [HTML](../supplements/html/INFRA-003.html)
- **Prerequisites:** [INFRA-001](../supplements/INFRA-001.md), [INFRA-002](../supplements/INFRA-002.md), [Day 50](../lessons/day-050.md)
- **You will be able to:** compare Safetensors/GGUF/pickle safety; compute bytes per parameter for FP32→INT4 and K-quants; explain GPTQ, AWQ, mixed precision; evaluate quality and safety trade-offs.
- **Practice:** group-wise quantization error simulation (CPU, stdlib); [Calculator 1 — Model Weight Memory](../calculators/model-weight-memory.html).

#### [INFRA-004: GPU Memory Management](../supplements/INFRA-004.md) · [HTML](../supplements/html/INFRA-004.html)
- **Prerequisites:** [INFRA-003](../supplements/INFRA-003.md), [Day 24](../lessons/day-024.md), [Day 45](../lessons/day-045.md)
- **You will be able to:** budget weights + KV cache + activations + overhead; compute KV memory for MHA/GQA/MQA; explain fragmentation and PagedAttention; run an OOM runbook; reason about multi-tenant memory isolation.
- **Practice:** memory budgeting script; [Calculator 2 — KV Cache Memory](../calculators/kv-cache-memory.html), [Calculator 3 — Total GPU VRAM Sizing](../calculators/total-gpu-vram-sizing.html).

### Scheduled modules (outlines)

| Module | Prerequisites | Planned outcome |
|---|---|---|
| `INFRA-005` Distributed Inference | [INFRA-004](../supplements/INFRA-004.md) | Choose TP/PP/DP/EP/CP degrees for a model and cluster topology |
| `INFRA-006` Inference Optimization | [INFRA-004](../supplements/INFRA-004.md) | Explain and tune batching, caching, and speculative decoding trade-offs |
| `INFRA-007` Inference Orchestration | `INFRA-006`, [Day 58](../lessons/day-058.md) | Select and compare serving engines and Kubernetes serving layers |
| `INFRA-008` GPU Networking | `INFRA-005` | Estimate communication overhead for multi-GPU/multi-node inference |
| `INFRA-009` Disaggregated Inference | `INFRA-006`, `INFRA-008` | Design separate prefill/decode pools and KV transfer paths |
| `INFRA-010` Kubernetes GPU Infrastructure | [INFRA-002](../supplements/INFRA-002.md), [Day 57](../lessons/day-057.md) | Design GPU node pools, MIG/time-slicing and model lifecycle |
| `INFRA-011` AI Reliability | [Day 52](../lessons/day-052.md), `INFRA-007` | Define SLIs/SLOs for TTFT, TPOT, tail latency and availability |
| `INFRA-012` Autoscaling | [Day 59](../lessons/day-059.md), `INFRA-011` | Choose scaling signals and handle cold starts / scale-to-zero |
| `INFRA-013` AI FinOps | [Day 52](../lessons/day-052.md), `INFRA-012` | Build cost-per-token/task/tenant and break-even models |
| `INFRA-014` AI Supply-Chain Security | [INFRA-003](../supplements/INFRA-003.md) | Design provenance, signing, scanning and integrity verification |
| `INFRA-015` Production AI Platform Architecture | All previous modules | Produce a complete multi-tenant platform architecture with ADRs |

---

## Mapping to the Original 29-Week Roadmap

The original roadmap keeps its own dates and numbering. Use this table to study each INFRA module alongside the roadmap week that introduces the same theme.

| 29-week roadmap week | Roadmap theme | Original lessons | INFRA modules |
|---|---|---|---|
| Week 4 | Transformer internals | [Day 22](../lessons/day-022.md)–[Day 28](../lessons/day-028.md) | Foundation for [INFRA-001](../supplements/INFRA-001.md), [INFRA-004](../supplements/INFRA-004.md) (attention, KV cache) |
| Week 6 | Fine-tuning: LoRA, QLoRA, distillation | [Day 36](../lessons/day-036.md)–[Day 42](../lessons/day-042.md) | [INFRA-003](../supplements/INFRA-003.md) (4-bit bases, NF4) |
| Week 7 | Inference fundamentals and serving engines | [Day 43](../lessons/day-043.md)–[Day 49](../lessons/day-049.md) | [INFRA-001](../supplements/INFRA-001.md), [INFRA-004](../supplements/INFRA-004.md), `INFRA-006`, `INFRA-007` |
| Week 8 | Quantisation, batching and hosted-vs-self-hosted economics | [Day 50](../lessons/day-050.md)–[Day 56](../lessons/day-056.md) | [INFRA-003](../supplements/INFRA-003.md), `INFRA-006`, `INFRA-013` |
| Week 9 | GPUs on Kubernetes, KServe/Ray and autoscaling (M3) | [Day 57](../lessons/day-057.md)–[Day 63](../lessons/day-063.md) | [INFRA-002](../supplements/INFRA-002.md), `INFRA-007`, `INFRA-010`, `INFRA-012` |
| Weeks 10–11 | Buffer / holiday | [Day 64](../lessons/day-064.md)–[Day 77](../lessons/day-077.md) | Optional catch-up on INFRA-001–004 |
| Weeks 17–19 | Evals, adversarial evals, observability and cost attribution | `Day 113`–`Day 133` | `INFRA-011`, `INFRA-013` |
| Weeks 20–22 | AI security deep track and red teaming | `Day 134`–`Day 154` | `INFRA-014` |
| Weeks 23–25 | Production AI platform: gateways, routing, multi-tenancy, CI/CD, SLOs, FinOps | `Day 155`–`Day 175` | `INFRA-011`, `INFRA-012`, `INFRA-013`, `INFRA-015` |
| Weeks 26–29 | Architecture, governance and capstone | `Day 176`–`Day 203` | `INFRA-015` |

---

## Mapping to the Personalized 8-Week Accelerated Track

| Accelerated week | Focus | INFRA modules |
|---|---|---|
| [Week 1](personalized-ai-platform-architect.md#week-1-llm-internals) | LLM internals | Foundation (attention, KV cache) |
| [Week 2](personalized-ai-platform-architect.md#week-2-gpu-fundamentals-and-inference) | GPU fundamentals and inference | [INFRA-001](../supplements/INFRA-001.md), [INFRA-003](../supplements/INFRA-003.md), [INFRA-004](../supplements/INFRA-004.md) |
| [Week 3](personalized-ai-platform-architect.md#week-3-model-serving-and-benchmarking) | Model serving and benchmarking | `INFRA-006`, `INFRA-007` |
| [Week 4](personalized-ai-platform-architect.md#week-4-gpu-infrastructure-on-kubernetes) | GPU infrastructure on Kubernetes | [INFRA-002](../supplements/INFRA-002.md), `INFRA-005`, `INFRA-008`, `INFRA-009`, `INFRA-010`, `INFRA-012` |
| [Week 5](personalized-ai-platform-architect.md#week-5-ai-applications-and-rag) | AI applications and RAG | — (application track) |
| [Week 6](personalized-ai-platform-architect.md#week-6-agent-architecture-and-security) | Agent architecture and security | `INFRA-014` |
| [Week 7](personalized-ai-platform-architect.md#week-7-ai-evaluations-and-observability) | Evaluations and observability | `INFRA-011` |
| [Week 8](personalized-ai-platform-architect.md#week-8-production-ai-platform-architecture) | Production AI platform architecture | `INFRA-013`, `INFRA-015` |

---

## Interactive Calculators

| # | Calculator | Related modules | Status |
|---:|---|---|---|
| 1 | [Model Weight Memory](../calculators/model-weight-memory.html) | [INFRA-003](../supplements/INFRA-003.md) | **Live** |
| 2 | [KV Cache Memory](../calculators/kv-cache-memory.html) | [INFRA-004](../supplements/INFRA-004.md) | **Live** |
| 3 | [Total GPU Memory / VRAM Sizing](../calculators/total-gpu-vram-sizing.html) | [INFRA-004](../supplements/INFRA-004.md) | **Live** |
| 4 | Quantization comparison | [INFRA-003](../supplements/INFRA-003.md) | `Scheduled (Batch 5)` |
| 5 | GPU rental cost | `INFRA-013` | `Scheduled (Batch 5)` |
| 6 | Hosted API vs self-hosted cost | `INFRA-013` | `Scheduled (Batch 6)` |
| 7 | Cost per million tokens | `INFRA-013` | `Scheduled (Batch 7)` |
| 8 | Inference throughput | `INFRA-006`, `INFRA-011` | `Scheduled (Batch 8)` |
| 9 | GPU utilization | `INFRA-011`, `INFRA-013` | `Scheduled (Batch 9)` |
| 10 | Capacity planning | `INFRA-012`, `INFRA-013` | `Scheduled (Batch 10)` |
| 11 | SLO and error budgets | `INFRA-011` | `Scheduled (Batch 11)` |

All calculators present **theoretical sizing estimates** and state their input units, assumptions, formulas, and limitations. They are not measured hardware benchmarks.

---

## Suggested Study Plan (Self-Paced)

| Phase | Modules | Est. time | Deliverable |
|---|---|---:|---|
| Foundations | INFRA-001, INFRA-002 | 2–2.5 h | GPU SKU + software stack compatibility checklist |
| Memory & precision | [INFRA-003](../supplements/INFRA-003.md), [INFRA-004](../supplements/INFRA-004.md) | 2–2.5 h | Memory budget for 3 model/precision combinations using Calculators 1–3 |
| Scale-out serving | `INFRA-005`–`INFRA-007` | 3–4 h | Serving engine + parallelism decision record |
| Interconnect & placement | `INFRA-008`–`INFRA-010` | 3–4 h | Multi-GPU topology and Kubernetes GPU pool design |
| Operations & economics | `INFRA-011`–`INFRA-013` | 3–4 h | SLO + autoscaling + cost model |
| Security & capstone | `INFRA-014`, `INFRA-015` | 3–4 h | Production AI platform architecture with threat model |

---

## Navigation

- [← Personalized 8-Week Accelerated Track](personalized-ai-platform-architect.md) · [29-Week Roadmap](../roadmap.md) · [README](../README.md) · [Lesson Index](../index.html)
- Start here: [INFRA-001: GPU Hardware Architecture](../supplements/INFRA-001.md) · [Calculator Hub](../calculators/index.html)
