# Personalized 8-Week Accelerated Track: AI Platform Architect (AI Security Focus)

> **Purpose:** A focused, 8-week accelerated path layered on top of the [29-week (203-day) comprehensive AI Engineering Roadmap](../roadmap.md). It preserves every original lesson, study date, and Project Bastion milestone while sequencing the highest-leverage material for an experienced Kubernetes, Cloud, and Platform/DevOps engineer transitioning into a **Principal-level AI Platform Architect** specializing in **AI Security**.

---

## How This Track Works

- **Designed for experienced infrastructure engineers:** Assumes strong fluency in Kubernetes/GKE, cloud networking, IAM, containers, Helm/ArgoCD/GitOps, Terraform/IaC, PostgreSQL, and production observability. It does **not** spend time re-teaching basic DevOps—only where AI workloads break classic infrastructure assumptions.
- **Weekly rhythm:**
  - **Monday–Friday:** ~1 hour/day focused study (Mandatory items fit inside 60 minutes; Recommended and Optional deep dives expand on weekends or as needed).
  - **Saturday–Sunday:** 2–3 hours/day hands-on lab, benchmarking, architecture design, or security verification toward that week's **Practical Deliverable**.
- **Reading classifications:**
  - **Mandatory** — Core knowledge required to pass the weekly acceptance criteria.
  - **Recommended** — High-value reinforcement, security lens, or architectural context.
  - **Optional deep dive** — Extra depth when you want to go beyond the 1-hour weekday cap.
- **Link status:** Published lessons (Days 1–100, [INFRA-001](../supplements/INFRA-001.md)–[INFRA-004](../supplements/INFRA-004.md)) are clickable links. Scheduled lessons/supplements from upcoming publishing batches (Dec 24 – Jan 6) are shown in code formatting and will become live links automatically as each batch lands.

### Target Time Allocation (Planning Guideline)

| Focus Area | Target Share | Primary Weeks |
|---|---:|---|
| **AI Platform Engineering** (GPU infra, serving, K8s AI, routing, FinOps) | **35%** | Weeks 2, 3, 4, 8 |
| **AI Security Engineering** (threat modeling, RAG/agent security, MCP isolation, supply chain) | **30%** | Weeks 4, 6, 7, 8 |
| **AI & System Architecture** (C4, ADRs, trade-off analysis, SLOs, executive comms) | **20%** | Weeks 1, 4, 8 |
| **AI Application Engineering** (reliable clients, structured outputs, RAG, agents) | **10%** | Weeks 5, 6 |
| **Model Training & Fine-Tuning** (concepts & decision boundaries only) | **5%** | Week 1 (overview) |

---

## Track Navigation

- [Week 1: LLM Internals](#week-1-llm-internals)
- [Week 2: GPU Fundamentals and Inference](#week-2-gpu-fundamentals-and-inference)
- [Week 3: Model Serving and Benchmarking](#week-3-model-serving-and-benchmarking)
- [Week 4: GPU Infrastructure on Kubernetes](#week-4-gpu-infrastructure-on-kubernetes)
- [Week 5: AI Applications and RAG](#week-5-ai-applications-and-rag)
- [Week 6: Agent Architecture and Security](#week-6-agent-architecture-and-security)
- [Week 7: AI Evaluations and Observability](#week-7-ai-evaluations-and-observability)
- [Week 8: Production AI Platform Architecture](#week-8-production-ai-platform-architecture)

---

## Week 1: LLM Internals

**Goal:** Build a rock-solid mechanical mental model of how transformer LLMs process prompts and generate tokens—so every downstream GPU memory, latency, quantization, and security decision is grounded in first principles.

- **Original lesson references:** [Day 1](../lessons/day-001.md) ([HTML](../html/day-001.html)), [Day 22](../lessons/day-022.md) ([HTML](../html/day-022.html)), [Day 24](../lessons/day-024.md) ([HTML](../html/day-024.html)), [Day 27](../lessons/day-027.md) ([HTML](../html/day-027.html))

### Daily Study Plan (Weekday ~1h + Weekend Lab)

| Session | Priority | Resource & Essential Sections | Est. Time |
|---|---|---|---:|
| Mon | **Mandatory** | [Day 1: LLM mechanics, tokens, context windows & API anatomy](../lessons/day-001.md) — Focus on tokenization, context budget, logits, and sampling | 60m |
| Tue | **Mandatory** | [Day 22: Transformer architecture, embeddings & self-attention](../lessons/day-022.md) — Focus on Q/K/V projections, scaled dot-product attention, and residual stream | 60m |
| Wed | **Mandatory** | [Day 24: MHA vs GQA vs MQA, KV cache & prefill vs decode](../lessons/day-024.md) — Focus on why KV cache grows linearly with sequence length and how GQA shrinks it | 60m |
| Thu | **Recommended** | [Day 27: Dense vs Mixture-of-Experts (MoE) & training vs inference](../lessons/day-027.md) — Focus on total vs active parameters and MoE routing memory implications | 60m |
| Fri | **Optional deep dive** | Review [Day 23](../lessons/day-023.md) & [Day 25](../lessons/day-025.md) for deeper attention math and sampling controls | 45m |
| Sat–Sun | **Mandatory Lab** | **Weekly Deliverable:** Diagram and narrate the complete LLM inference lifecycle | 2–3h |

### Week 1 Practical Deliverable
Explain and diagram the complete inference lifecycle, from receiving an input prompt to generating output tokens (tokenization → embedding lookup → transformer layers / Q-K-V attention → prefill KV population → autoregressive decode loop → logits, sampling, stop conditions).

### Week 1 Acceptance Criteria
- [ ] Explain every core transformer component (embeddings, attention, MLP/FFN, normalization, residual stream).
- [ ] Distinguish total parameters from active parameters (Dense vs MoE) and explain why both matter for VRAM vs FLOPs.
- [ ] Explain self-attention (MHA/GQA/MQA) and KV cache mechanics.
- [ ] Contrast training, prefill (compute-bound), and decode (memory-bandwidth-bound).
- [ ] Produce a correctly labeled, readable inference architecture diagram committed to your notes/repo.

---

## Week 2: GPU Fundamentals and Inference

**Goal:** Understand GPU hardware bottlenecks, numerical precision, quantization formats, and exact GPU VRAM sizing so you can size hardware accurately and debug OOMs without guesswork.

- **Original lesson references:** [Day 43](../lessons/day-043.md), [Day 45](../lessons/day-045.md), [Day 50](../lessons/day-050.md)
- **Supplemental references:** [INFRA-001: GPU Hardware Architecture](../supplements/INFRA-001.md) ([HTML](../supplements/html/INFRA-001.html)), [INFRA-003: Model Formats & Quantization](../supplements/INFRA-003.md) ([HTML](../supplements/html/INFRA-003.html)), [INFRA-004: GPU Memory Management](../supplements/INFRA-004.md) ([HTML](../supplements/html/INFRA-004.html))

### Daily Study Plan

| Session | Priority | Resource & Essential Sections | Est. Time |
|---|---|---|---:|
| Mon | **Mandatory** | [INFRA-001: GPU Hardware Architecture](../supplements/INFRA-001.md) — SMs, CUDA vs Tensor Cores, HBM vs GDDR, roofline model, compute vs memory-bound | 60m |
| Tue | **Mandatory** | [Day 43: Inference fundamentals — VRAM, bandwidth & serving anatomy](../lessons/day-043.md) — Focus on memory hierarchy and prefill/decode bottlenecks | 60m |
| Wed | **Mandatory** | [Day 50: Quantization, precision (FP16/BF16/FP8/INT8/INT4), GPTQ/AWQ/GGUF](../lessons/day-050.md) + [INFRA-003: Model Formats & Quantization](../supplements/INFRA-003.md) | 60m |
| Thu | **Mandatory** | [Day 45: KV cache & VRAM budgeting](../lessons/day-045.md) + [INFRA-004: GPU Memory Management](../supplements/INFRA-004.md) — Focus on weight memory, KV cache math, fragmentation, and runtime overhead | 60m |
| Fri | **Recommended** | [Day 52: Quantization quality & economics trade-offs](../lessons/day-052.md) — Skim decision tables on quantization vs quality degradation | 45m |
| Sat–Sun | **Mandatory Lab** | **Weekly Deliverable:** Build & verify GPU memory sizing calculations (and cross-check with the [Calculator Hub](../calculators/index.html): [Model Weight Memory](../calculators/model-weight-memory.html), [KV Cache Memory](../calculators/kv-cache-memory.html), [Total GPU VRAM Sizing](../calculators/total-gpu-vram-sizing.html)) | 2–3h |

### Week 2 Practical Deliverable
Calculate model memory requirements accurately across at least 3 model sizes/precisions (e.g., 8B BF16, 8B INT4 AWQ, 70B FP8/INT4) and create/validate an interactive GPU memory sizing calculator.

### Week 2 Acceptance Criteria
- [ ] Calculate theoretical model weight sizes across FP32, FP16/BF16, FP8, INT8, and INT4.
- [ ] Account for quantization metadata (group scales/zero-points) and mixed-precision layers (embeddings, lm_head, LayerNorm).
- [ ] Calculate architecture-dependent KV cache requirements (layers, KV heads via GQA, head_dim, precision, context length, concurrency).
- [ ] Estimate runtime activation buffers, CUDA context overhead, fragmentation, and safety headroom (15–25%).
- [ ] Select appropriately sized GPU SKUs (e.g., L4, A10G, L40S, A100 80GB, H100 80GB) with explicit justification.
- [ ] Clearly distinguish theoretical VRAM estimates from actual measured GPU allocations.

---

## Week 3: Model Serving and Benchmarking

**Goal:** Master modern inference engines, scheduling optimizations, latency/throughput metrics, and reproducible benchmarking so you can defend hosted-vs-self-hosted recommendations with data.

- **Original lesson references:** [Day 46](../lessons/day-046.md), [Day 47](../lessons/day-047.md), [Day 48](../lessons/day-048.md), [Day 49](../lessons/day-049.md), [Day 52](../lessons/day-052.md)
- **Supplemental references:** [INFRA-006](../supplements/INFRA-006.md) (Inference Optimization, Batch 4), [INFRA-007](../supplements/INFRA-007.md) (Inference Orchestration, Batch 5)

### Daily Study Plan

| Session | Priority | Resource & Essential Sections | Est. Time |
|---|---|---|---:|
| Mon | **Mandatory** | [Day 46: Serving engines — vLLM, SGLang, TensorRT-LLM, llama.cpp, Ollama, MLX](../lessons/day-046.md) | 60m |
| Tue | **Mandatory** | [Day 47: Recall + security lens on serving engines](../lessons/day-047.md) + [INFRA-006](../supplements/INFRA-006.md) (PagedAttention, continuous batching, prefix caching, chunked prefill, speculative decoding) | 60m |
| Wed | **Mandatory** | [Day 52: Hosted vs self-hosted economics & TTFT/TPOT/ITL metrics](../lessons/day-052.md) + [INFRA-007](../supplements/INFRA-007.md) (engine selection) | 60m |
| Thu | **Recommended** | [Day 48: Serving benchmark methodology & load profiles](../lessons/day-048.md) — Focus on reproducible workload design | 60m |
| Fri | **Optional deep dive** | [Day 49: Ship serving lab & ADR notes](../lessons/day-049.md) + [Day 53](../lessons/day-053.md) | 45m |
| Sat–Sun | **Mandatory Lab** | **Weekly Deliverable:** Produce a measured inference benchmark and cost report | 2–3h |

### Week 3 Practical Deliverable
Produce a reproducible inference benchmark and cost report comparing at least two supported inference engines (or configurations) under equivalent model settings and representative benign workloads.

### Week 3 Acceptance Criteria
- [ ] Compare at least two supported inference engines (e.g., vLLM vs SGLang or llama.cpp vs vLLM).
- [ ] Use equivalent model weights, quantization, prompt/output distributions, and benign workloads.
- [ ] Measure across multiple concurrency levels (e.g., 1, 4, 16, 32 concurrent requests).
- [ ] Record GPU utilization, VRAM usage, TTFT (p50/p95), TPOT/ITL (p50/p95), and aggregate tokens/sec.
- [ ] Calculate cost per million tokens across realistic utilization bands (20%, 50%, 80%).
- [ ] Document exact hardware, driver/engine versions, and benchmark limitations (never fabricate unexecuted runs).

---

## Week 4: GPU Infrastructure on Kubernetes

**Goal:** Leverage your Kubernetes/GKE expertise to architect production-grade, multi-node, inference-aware GPU platforms—covering the NVIDIA software stack, GPU Operator, MIG/time-slicing, KServe/Ray Serve/llm-d, parallelism, and inference autoscaling.

- **Original lesson references:** [Day 57](../lessons/day-057.md), [Day 58](../lessons/day-058.md), [Day 59](../lessons/day-059.md), [Day 60](../lessons/day-060.md), [Day 61](../lessons/day-061.md), [Day 62](../lessons/day-062.md), [Day 63](../lessons/day-063.md)
- **Supplemental references:** [INFRA-002: GPU Software Stack](../supplements/INFRA-002.md) ([HTML](../supplements/html/INFRA-002.html)), [INFRA-005](../supplements/INFRA-005.md) (Distributed Inference, Batch 4), [INFRA-008](../supplements/INFRA-008.md) (GPU Networking, Batch 6), [INFRA-009](../supplements/INFRA-009.md) (Disaggregated Inference, Batch 6), [INFRA-010](../supplements/INFRA-010.md) (Kubernetes GPU Infrastructure, Batch 7), [INFRA-012](../supplements/INFRA-012.md) (Autoscaling, Batch 9)

### Daily Study Plan

| Session | Priority | Resource & Essential Sections | Est. Time |
|---|---|---|---:|
| Mon | **Mandatory** | [INFRA-002: GPU Software Stack](../supplements/INFRA-002.md) + [Day 57: GPUs on Kubernetes & GPU Operator](../lessons/day-057.md) | 60m |
| Tue | **Mandatory** | [Day 58: KServe, Ray Serve, llm-d & Gateway API Inference Extension](../lessons/day-058.md) + [INFRA-010](../supplements/INFRA-010.md) (MIG, time-slicing, node pools, model caching) | 60m |
| Wed | **Mandatory** | [Day 59: Inference-aware autoscaling, queue depth & KV pressure](../lessons/day-059.md) + [INFRA-012](../supplements/INFRA-012.md) (cold starts, scale-to-zero trade-offs) | 60m |
| Thu | **Mandatory** | [INFRA-005](../supplements/INFRA-005.md) (TP/PP/DP/EP/CP parallelism) + [INFRA-008](../supplements/INFRA-008.md) (NVLink, NCCL, RDMA) + [INFRA-009](../supplements/INFRA-009.md) (Prefill/Decode disaggregation) | 60m |
| Fri | **Recommended** | [Day 60](../lessons/day-060.md), [Day 61](../lessons/day-061.md), [Day 62](../lessons/day-062.md), [Day 63: Milestone M3 & ADR-003](../lessons/day-063.md) — Focus on Pod Security, NetworkPolicy, and ADR-003 | 60m |
| Sat–Sun | **Mandatory Lab** | **Weekly Deliverable:** Design a complete Kubernetes-native inference platform for GKE | 2–3h |

### Week 4 Practical Deliverable
Design a Kubernetes-native inference platform suitable for GKE, including architecture diagrams, GPU resource management, model rollout strategy, and a comparison of standalone vLLM versus distributed llm-d / Gateway API Inference Extension.

### Week 4 Acceptance Criteria
- [ ] Produce a complete Kubernetes inference platform architecture diagram (node pools, GPU Operator/DCGM, gateway, serving pods, model cache/registry).
- [ ] Explain each infrastructure component and its failure modes.
- [ ] Design GPU resource management (node pools, taints/tolerations, MIG vs time-slicing isolation trade-offs).
- [ ] Compare standalone vLLM deployments with distributed llm-d (cache-aware & load-aware routing, disaggregated P/D).
- [ ] Define model loading, caching, versioning, and progressive rollout strategies.
- [ ] Document reliability, Pod Security/NetworkPolicy, and cost considerations.

---

## Week 5: AI Applications and RAG

**Goal:** Build production-grade LLM application patterns—reliable streaming clients, schema-validated structured outputs, hybrid RAG retrieval, context engineering, and retrieval evaluation with strict tenant access controls.

- **Original lesson references:** [Day 8](../lessons/day-008.md), [Day 15](../lessons/day-015.md), [Day 20](../lessons/day-020.md), plus [Day 78](../lessons/day-078.md) through [Day 83](../lessons/day-083.md), and [Day 84](../lessons/day-084.md) through [Day 91](../lessons/day-091.md)

### Daily Study Plan

| Session | Priority | Resource & Essential Sections | Est. Time |
|---|---|---|---:|
| Mon | **Mandatory** | [Day 8: Structured outputs & schema validation](../lessons/day-008.md) + [Day 15: Reliable LLM clients, retries & streaming](../lessons/day-015.md) | 60m |
| Tue | **Mandatory** | [Day 78](../lessons/day-078.md)–[Day 80](../lessons/day-080.md) (Embeddings, document ingestion, chunking strategies, vector databases) | 60m |
| Wed | **Mandatory** | [Day 81](../lessons/day-081.md)–[Day 83](../lessons/day-083.md), [Day 84](../lessons/day-084.md) (Semantic vs keyword vs hybrid search, reranking, context engineering) | 60m |
| Thu | **Mandatory** | [Day 85](../lessons/day-085.md)–[Day 88](../lessons/day-088.md) (Retrieval quality evaluation, RAG vs fine-tuning vs long context, data lifecycle & tenant ACLs) | 60m |
| Fri | **Recommended** | [Day 20: Milestone M1 patterns](../lessons/day-020.md) + [Day 89](../lessons/day-089.md)–[Day 91](../lessons/day-091.md) (RAG security & testing) | 45m |
| Sat–Sun | **Mandatory Lab** | **Weekly Deliverable:** Build a tested RAG-backed application using synthetic or public documents | 2–3h |

### Week 5 Practical Deliverable
Build and test a RAG-backed application using synthetic or public documents that compares retrieval strategies (e.g., dense vector vs hybrid + reranking) and enforces per-tenant metadata ACLs server-side.

### Week 5 Acceptance Criteria
- [ ] Implement reproducible document ingestion and chunking with metadata provenance.
- [ ] Implement retrieval and grounded generation with structured citations and schema validation.
- [ ] Compare at least two retrieval approaches (e.g., vector-only vs hybrid BM25 + vector/rerank).
- [ ] Evaluate retrieval recall/precision and groundedness on a synthetic/public test set.
- [ ] Include automated unit and integration tests (including tenant ACL isolation tests).
- [ ] Document trade-offs between RAG, long-context prompting, and fine-tuning.

---

## Week 6: Agent Architecture and Security

**Goal:** Architect secure, bounded agentic systems and MCP tool execution planes—applying OWASP Top 10 for LLM & Agentic Applications to prevent prompt injection, confused-deputy tool abuse, and supply-chain compromise.

- **Original lesson references:** [Day 92](../lessons/day-092.md)–[Day 112](../lessons/day-112.md) (all live)
- **Supplemental references:** [INFRA-014](../supplements/INFRA-014.md) (AI Supply-Chain Security, Batch 11)

### Daily Study Plan

| Session | Priority | Resource & Essential Sections | Est. Time |
|---|---|---|---:|
| Mon | **Mandatory** | [Day 92](../lessons/day-092.md)–[Day 95](../lessons/day-095.md) (Agent execution lifecycle, tool calling, bounded state machines vs open loops, memory scoping) | 60m |
| Tue | **Mandatory** | [Day 96](../lessons/day-096.md)–[Day 99](../lessons/day-099.md) (Model Context Protocol / MCP architecture, server/client boundaries, schema validation) | 60m |
| Wed | **Mandatory** | [Day 100](../lessons/day-100.md)–[Day 104](../lessons/day-104.md) (Direct & indirect prompt injection, confused deputy attacks, sandboxing, egress controls) | 60m |
| Thu | **Mandatory** | [Day 105](../lessons/day-105.md)–[Day 108](../lessons/day-108.md) (OWASP LLM & Agentic Top 10, least-privilege OAuth/IAM, human-in-the-loop approval gates) + [INFRA-014](../supplements/INFRA-014.md) | 60m |
| Fri | **Recommended** | [Day 109](../lessons/day-109.md)–[Day 112](../lessons/day-112.md) (Milestone M4 secured multi-tenant agent integration & threat model review) | 60m |
| Sat–Sun | **Mandatory Lab** | **Weekly Deliverable:** Build a threat-modeled, sandboxed agent/MCP workflow with deterministic security controls | 2–3h |

### Week 6 Practical Deliverable
Deliver a threat-modeled multi-tenant agent/MCP reference implementation (using synthetic/benign tools) with enforced tool allowlists, tenant-scoped credentials, egress isolation, approval gates for side-effecting calls, and automated defensive security tests.

### Week 6 Acceptance Criteria
- [ ] Document the complete agent execution loop, step/token budgets, and failure/termination boundaries.
- [ ] Enforce deterministic tool-argument validation and least-privilege identity/scopes outside the LLM prompt.
- [ ] Produce an OWASP LLM/Agentic threat model covering indirect prompt injection, SSRF, data exfiltration, and supply-chain integrity.
- [ ] Demonstrate automated defensive regression tests verifying unauthorized tool calls and cross-tenant data access are blocked.
- [ ] Require explicit human approval (or policy gate) before any state-mutating or external-egress action.

---

## Week 7: AI Evaluations and Observability

**Goal:** Treat AI quality, safety, and serving telemetry as first-class CI/CD and SRE signals—correlating OpenTelemetry GenAI traces with GPU DCGM metrics and gating deployments on reproducible evaluation suites.

- **Original lesson references:** [Day 113](../lessons/day-113.md)–[Day 133](../lessons/day-133.md) (live)
- **Supplemental references:** [INFRA-011](../supplements/INFRA-011.md) (AI Reliability & SLOs, Batch 8)

### Daily Study Plan

| Session | Priority | Resource & Essential Sections | Est. Time |
|---|---|---|---:|
| Mon | **Mandatory** | [Day 113](../lessons/day-113.md)–[Day 116](../lessons/day-116.md) (Golden datasets, deterministic vs LLM-as-a-judge evals, judge calibration & inter-rater consistency) | 60m |
| Tue | **Mandatory** | [Day 117](../lessons/day-117.md)–[Day 120](../lessons/day-120.md) (Judge manipulation defense, 150-transcript Judge Card calibration, adversarial ASR/Wilson CI & over-refusal benchmarks) | 60m |
| Wed | **Mandatory** | [Day 121](../lessons/day-121.md)–[Day 125](../lessons/day-125.md) (C4/arc42 architecture, agent security benchmarks, contamination, private held-out sets & adversarial eval lab) | 60m |
| Thu | **Mandatory** | [INFRA-011](../supplements/INFRA-011.md) (AI Reliability: TTFT/TPOT/ITL/queue latency, GPU monitoring, error budgets) + [Day 126](../lessons/day-126.md)–[Day 129](../lessons/day-129.md) | 60m |
| Fri | **Recommended** | [Day 130](../lessons/day-130.md), [Day 131](../lessons/day-131.md)–[Day 133](../lessons/day-133.md) (Evaluation gates in CI/CD, Milestone M5 review) | 45m |
| Sat–Sun | **Mandatory Lab** | **Weekly Deliverable:** Build a quality and reliability dashboard using controlled evaluation data | 2–3h |

### Week 7 Practical Deliverable
Build a quality and reliability observability setup using controlled/synthetic evaluation data that links application traces, token/cost attribution, serving metrics, and CI/CD regression gates.

### Week 7 Acceptance Criteria
- [ ] Establish measurable quality and safety criteria on a versioned evaluation dataset.
- [ ] Validate judge consistency (measure variance or agreement against human/deterministic labels).
- [ ] Track latency (TTFT/TPOT/E2E), throughput, token consumption, and cost attribution per tenant/workflow.
- [ ] Correlate application-level OTel traces with model-serving / GPU metrics.
- [ ] Connect evaluation thresholds directly to CI/CD release gates.
- [ ] Enforce PII/secret redaction and RBAC on stored traces and evaluation artifacts.
- [ ] Demonstrate automated regression detection using a controlled degraded prompt/model test.

---

## Week 8: Production AI Platform Architecture

**Goal:** Synthesize everything into a Principal-level enterprise AI platform architecture—combining LLM gateways, multi-tenant governance, progressive delivery, FinOps capacity planning, C4/ATAM trade-off analysis, and executive communication.

- **Original lesson references:** [Day 2](../lessons/day-002.md), [Day 9](../lessons/day-009.md), [Day 16](../lessons/day-016.md), [Day 65](../lessons/day-065.md), [Day 72](../lessons/day-072.md), plus [Day 155](../lessons/day-155.md) through [Day 160](../lessons/day-160.md) (live), and [Day 161](../lessons/day-161.md) through [Day 170](../lessons/day-170.md) (live), and [Day 171](../lessons/day-171.md) through [Day 175](../lessons/day-175.md) (live)
- **Supplemental references:** [INFRA-013](../supplements/INFRA-013.md) (AI FinOps, Batch 10), [INFRA-015](../supplements/INFRA-015.md) (Production AI Platform Architecture, Batch 12)

### Daily Study Plan

| Session | Priority | Resource & Essential Sections | Est. Time |
|---|---|---|---:|
| Mon | **Mandatory** | [Day 155](../lessons/day-155.md)–[Day 159](../lessons/day-159.md) (LLM gateways, model routing/fallback, token-based rate limiting, tenant quotas, backpressure & overload protection) | 60m |
| Tue | **Mandatory** | [Day 160](../lessons/day-160.md) through [Day 164](../lessons/day-164.md) (Multi-tenancy, model registry & provenance, GitOps progressive delivery, disaster recovery) | 60m |
| Wed | **Mandatory** | [INFRA-013](../supplements/INFRA-013.md) (AI FinOps: cost per 1M tokens/task/tenant, capacity planning, build vs buy) + [Day 165](../lessons/day-165.md)–[Day 169](../lessons/day-169.md) | 60m |
| Thu | **Mandatory** | [INFRA-015](../supplements/INFRA-015.md) (Production AI Platform Architecture) + [Day 65: Architect soft skills & writing](../lessons/day-065.md) + [Day 72: C4 model](../lessons/day-072.md) | 60m |
| Fri | **Recommended** | [Day 2](../lessons/day-002.md), [Day 9](../lessons/day-009.md), [Day 16](../lessons/day-016.md), [Day 170](../lessons/day-170.md), and [Day 171](../lessons/day-171.md)–[Day 175](../lessons/day-175.md) (ATAM trade-off analysis, architecture fitness functions, AI governance) | 60m |
| Sat–Sun | **Mandatory Capstone** | **Weekly Deliverable:** Publish a complete Principal-grade AI Platform Architecture Proposal | 3h |

### Week 8 Practical Deliverable
Publish a complete AI Platform Architecture Proposal covering C4 diagrams, ADRs, reliability SLOs, multi-tenant security isolation, a realistic FinOps cost & capacity model, and a 1-page executive summary.

### Week 8 Acceptance Criteria
- [ ] Produce C4 Level 1 (System Context) and Level 2 (Container) architecture diagrams.
- [ ] Document key architectural decisions, rejected alternatives, and explicit revisit triggers (ADRs).
- [ ] Define measurable SLIs, SLOs, and error budgets for availability, TTFT, TPOT, and evaluation quality.
- [ ] Detail multi-tenant isolation, authentication, token rate limiting, and AI security controls end-to-end.
- [ ] Produce a realistic cost and capacity model (explicitly separating theoretical estimates from measured inputs).
- [ ] Define autoscaling, failover, and progressive rollout strategies.
- [ ] Document key technical, operational, and governance risks with mitigations.
- [ ] Write a crisp <= 1-page executive summary suitable for engineering and security leadership.

---

## Companion Resources

- **Comprehensive 29-Week Curriculum:** [README.md](../README.md) · [Full Roadmap](../roadmap.md)
- **Advanced AI Infrastructure Supplements (published so far):**
  - [INFRA-001: GPU Hardware Architecture](../supplements/INFRA-001.md) ([Visual HTML](../supplements/html/INFRA-001.html))
  - [INFRA-002: GPU Software Stack](../supplements/INFRA-002.md) ([Visual HTML](../supplements/html/INFRA-002.html))
  - [INFRA-003: Model Formats and Quantization](../supplements/INFRA-003.md) ([Visual HTML](../supplements/html/INFRA-003.html))
  - [INFRA-004: GPU Memory Management](../supplements/INFRA-004.md) ([Visual HTML](../supplements/html/INFRA-004.html))
- **Upcoming Companion Tools (Batches 3–13):**
  - [Advanced AI Infrastructure specialization index](advanced-ai-infrastructure.md) (Batch 3)
  - [Interactive Learning Dashboard](personalized-learning-dashboard.html) (Batch 4)
  - [Calculator Hub](../calculators/index.html) — 11 interactive educational calculators (Calculators 1–3 live; 4–11 in Batches 5–11)
- **Publishing Status:** [PUBLISHING_PROGRESS.md](../PUBLISHING_PROGRESS.md)
