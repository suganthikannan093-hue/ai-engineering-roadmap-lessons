# INFRA-007: Inference Orchestration (llama.cpp, vLLM, SGLang, TensorRT-LLM, KServe, Ray Serve, llm-d & Gateway API Inference Extension)

> **Specialization:** [Advanced AI Infrastructure](../tracks/advanced-ai-infrastructure.md) · **Visual HTML:** [INFRA-007.html](html/INFRA-007.html)
> **Estimated study duration:** 75–90 min · **Prerequisites:** [INFRA-006 (Inference Optimization)](INFRA-006.md), [Day 58 (Serving Engines)](../lessons/day-058.md)

---

## 1. Learning Objectives

- Distinguish the two layers of LLM serving: the **Engine** (runs the GPU math: llama.cpp, vLLM, SGLang, TensorRT-LLM) vs the **Orchestration & Routing Layer** (scales and routes across Kubernetes: KServe, Ray Serve, llm-d, Gateway API Inference Extension)
- Explain why standard Kubernetes round-robin LoadBalancers fail badly for LLM inference and how **Inference-Aware Routing** (KV-cache affinity + queue depth) fixes it
- Select the right engine + Kubernetes orchestration stack for local dev, standard production, structured agent loops, and ultra-low-latency high-scale fleets

## 2. Concise Summary

Running one vLLM container on one GPU is easy; operating 50 replicas serving 10 models across a Kubernetes cluster with prefix-cache-aware routing, zero-downtime rollouts, and strict SLOs is **Inference Orchestration**. This module compares every major engine and Kubernetes serving layer so you pick the simplest stack that meets your scale.

## 3. Plain-English Intuition & Problem-Driven Explanation

### Start here: plain-English intuition
Think of an airline. The **Inference Engine** (vLLM, SGLang, TensorRT-LLM, llama.cpp) is the **jet engine** bolted to each plane — it turns fuel (electricity + VRAM) into thrust (tokens/sec). The **Orchestration & Routing Layer** (KServe, Ray Serve, llm-d, Gateway API Inference Extension) is **Air Traffic Control**: it decides how many planes to launch, which runway handles VIP urgent flights vs bulk cargo, and makes sure a plane already warmed up with your passenger manifest (KV prefix cache!) gets your follow-up flight instead of sending you to a cold plane across the airport!

### What problem existed before this?
Standard Kubernetes Services (`ClusterIP` / NGINX round-robin) assume every HTTP request takes ~10 ms and is stateless. LLM requests take **2–30 seconds**, vary 100× in token length, and have **warm KV prefix caches** living on specific pods! Blind round-robin sends Turn 2 of a conversation to a cold pod (0% cache hit) or piles a 32K-token prompt onto a pod whose KV cache is already 98% full — causing timeouts and OOM preemptions while neighbor pods sit 30% idle!

### Why were previous approaches insufficient?
Plain HTTP autoscalers and round-robin proxies cannot see inside GPU pods (KV cache utilization, waiting queue depth, or which pod holds a warm prefix cache or LoRA adapter).

### So you use Inference Orchestration
Pair the right **Inference Engine** (`vLLM` default, `SGLang` for heavy prefix-tree/structured agent workloads, `TensorRT-LLM` for maximum NVIDIA hardware extraction at fixed shapes, `llama.cpp` for local CPU/Apple Silicon/edge) with **Inference-Aware Kubernetes Routing** (`Gateway API Inference Extension` / `llm-d` / `KServe` / `Ray Serve`) that routes by live KV-cache usage, queue depth, LoRA adapter locality, and prefix-cache affinity.

### How it works internally
- **llama.cpp:** C/C++ zero-dependency runtime for GGUF quantized models on laptops, CPUs, Apple Silicon, and edge devices. Great for local dev and air-gapped edge; not built for high-concurrency multi-tenant datacenter GPU batching.
- **vLLM:** The Kubernetes workhorse. PagedAttention, continuous batching, chunked prefill, FP8/AWQ/GPTQ, OpenAI-compatible API, huge model-day-0 support. Best default choice for 80% of platform teams.
- **SGLang:** Built around **RadixAttention** (a prefix tree that aggressively reuses KV caches across multi-turn agents, tree-of-thought, and structured JSON decoding via compressed FSMs). Shines for complex agentic/JSON workloads.
- **TensorRT-LLM (NVIDIA):** Compiles models into custom CUDA/TensorRT engine binaries tuned to an exact GPU SKU (e.g., H100 FP8). Highest peak performance on NVIDIA hardware, but slower build/compile workflow and tighter SKU coupling.
- **KServe:** Kubernetes-native ML serving CRD (`InferenceService`), integrates cleanly with Knative/Istio/Gateway API, model storage initializers, and canary rollouts.
- **Ray Serve:** Python-native distributed serving over Ray clusters; shines when you need custom Python multi-model pipelines (e.g., custom preprocessing + embedding + rerank + LLM DAG) or multi-node orchestration.
- **Gateway API Inference Extension & llm-d:** Kubernetes-native **inference-aware routing** (Endpoint Picker / EPP). Instead of blind round-robin, the gateway queries pod metrics (KV cache %, waiting queue, loaded LoRA adapter, prefix hash) and routes each request to the *best* replica — plus `llm-d` orchestrates distributed KV-cache-aware and disaggregated prefill/decode serving natively on Kubernetes!

### DevOps / Kubernetes analogy (and where it breaks down)
- **Analogy:** Choosing `vLLM` vs `TensorRT-LLM` is like choosing standard NGINX vs a hand-tuned DPDK/C++ proxy. Adding Gateway API Inference Extension / `llm-d` is like upgrading from dumb L4 round-robin to Envoy locality-aware + least-request routing with session affinity.
- **Where the analogy breaks down:** In web apps, sticky sessions route by a simple cookie. In LLM serving, **prefix-cache affinity must be balanced against KV-cache pressure** — if 50 users share one popular system prompt, pinning ALL 50 to Pod 1 overloads Pod 1's KV cache! Inference-aware routers score `(prefix_hit_bonus - kv_utilization_penalty - queue_penalty)` dynamically on every request.

> **Memorable principle:** Dumb round-robin breaks stateful LLM fleets — route by live KV cache pressure, queue depth, and warm prefix locality.

## 4. Visual Architecture & Request / Data Flow

```text
Client -> [Gateway API + Inference Extension (EPP)]
                  |  (reads live KV%, queue depth, prefix hash, LoRA)
        +---------+---------+---------+
        v                   v         v
  [vLLM Pod 1]        [vLLM Pod 2]  [vLLM Pod 3]
  KV: 45% (Warm Pfx)  KV: 92% Busy  KV: 30% Cold
  --> Routed HERE!
```

*Modern Kubernetes AI serving stack: separate the GPU execution engine from inference-aware routing and lifecycle orchestration.*

## 5. Worked Numerical Examples (Theoretical Estimates)

> *Note: All calculations below are **theoretical estimates** derived from published hardware/model formulas, not measured hardware benchmarks.*

### Example: Inference-Aware Routing Score vs Round-Robin (Theoretical)

Suppose 3 vLLM pods serve a 70B model. Pod 1 has KV cache 45% full, queue=0, and holds the caller's 4,000-token prefix (`prefix_hit=1`). Pod 2 has KV cache 92% full, queue=6, `prefix_hit=0`. Pod 3 has KV cache 30% full, queue=0, `prefix_hit=0`. Using a simple router score `cost = kv_pct + 15*queue - 30*prefix_hit`: Pod 1 = `45 + 0 - 30 = 15` (**winner!**), Pod 3 = `30`, Pod 2 = `182` (avoided!). Blind round-robin has a 33% chance of hitting overloaded Pod 2 and a 67% chance of missing Pod 1's warm prefix cache.

## 6. Technology & Pattern Comparison

| Tool | Layer | Strength | Main Trade-Off |
| --- | --- | --- | --- |
| llama.cpp | Engine | Runs anywhere (CPU/Mac/edge), GGUF | Not for high-concurrency datacenter GPUs |
| vLLM | Engine | Best default, day-0 models, rich K8s ecosystem | Slightly behind hand-tuned TRT-LLM on fixed NVIDIA SKUs |
| SGLang | Engine | RadixAttention prefix trees + fast JSON constrained decoding | Smaller enterprise ops ecosystem than vLLM |
| TensorRT-LLM | Engine | Peak NVIDIA GPU performance (FP8/FP4) | Heavy per-GPU engine compilation step; NVIDIA-only |
| KServe | K8s Orchestration | Clean Kubernetes CRDs, GitOps/ArgoCD friendly | Less flexible for complex custom Python DAGs |
| Ray Serve | Orchestration | Python-native multi-model graphs & multi-node | Operates a Ray control plane inside K8s |
| Gateway API Inf. Ext. / llm-d | Routing + K8s | KV/queue/prefix-aware routing & disaggregated serving | Newer ecosystem (verify version compatibility) |

## 7. Decision Guide & Trade-Offs

### When to choose what
- **Local laptop / offline dev:** `llama.cpp` (or Ollama built on it).
- **Default Kubernetes GPU serving (Project Bastion):** `vLLM` managed via Helm/ArgoCD (or `KServe`) + **Gateway API Inference Extension** (`llm-d`) once you run >= 3 replicas or shared-prefix agents.
- **Heavy multi-turn structured-JSON agents:** Benchmark `SGLang` alongside `vLLM` on your actual prompt distribution.
- **Massive fixed-model NVIDIA fleet where 15% extra throughput saves $500K/yr:** Invest in `TensorRT-LLM`.

### Key trade-offs & limitations
- Engine lock-in vs performance: TensorRT-LLM gives peak NVIDIA efficiency but requires rebuilding engine artifacts whenever you change GPU SKU (L4 -> H100) or model version.
- Adding Ray Serve + KServe + custom gateways simultaneously creates unnecessary operational complexity — pick ONE orchestration layer that matches your team's GitOps/ArgoCD workflow.

## 8. Practical Code Example (stdlib Python)

### Inference-Aware Endpoint Picker (KV% + Queue + Prefix Affinity) in Python

Demonstrates the core routing logic used by Kubernetes Gateway API Inference Extension / llm-d to beat blind round-robin.

```python
def pick_best_pod(pods: list[dict], request_prefix_hash: str) -> dict:
    """Lower score wins: penalize high KV% and waiting queue, reward warm prefix cache."""
    def score(p: dict) -> float:
        kv_penalty = p["kv_cache_pct"] * 1.0
        queue_penalty = p["waiting_queue"] * 15.0
        prefix_bonus = 30.0 if request_prefix_hash in p["warm_prefixes"] else 0.0
        overload_penalty = 200.0 if p["kv_cache_pct"] >= 90 else 0.0
        return kv_penalty + queue_penalty + overload_penalty - prefix_bonus

    return min(pods, key=score)

if __name__ == "__main__":
    fleet = [
        {"name": "vllm-0", "kv_cache_pct": 45, "waiting_queue": 0, "warm_prefixes": {"pfx-bastion-v1"}},
        {"name": "vllm-1", "kv_cache_pct": 92, "waiting_queue": 6, "warm_prefixes": {"pfx-bastion-v1"}},
        {"name": "vllm-2", "kv_cache_pct": 30, "waiting_queue": 0, "warm_prefixes": set()},
    ]
    winner = pick_best_pod(fleet, "pfx-bastion-v1")
    print("Selected replica:", winner["name"])
```

**Why this matters:** Even though `vllm-1` also has the warm prefix, its 92% KV utilization triggers the overload guard, routing traffic cleanly to `vllm-0` (warm + healthy) over cold `vllm-2`.

## 9. Hands-On Exercises

1. Modify `pick_best_pod` so that if `vllm-0` rises to 85% KV cache and `waiting_queue = 3`, traffic automatically spills over to cold `vllm-2`.
2. Write a 10-line ADR comparing `vLLM + Gateway API Inference Extension` vs `Ray Serve` for a GitOps/ArgoCD Kubernetes platform team.

## 10. Troubleshooting Scenarios

| Symptom | Likely Root Cause | Concrete Fix |
| --- | --- | --- |
| One vLLM pod hits 99% KV cache and times out while 3 other pods sit at 20% | Standard L4 Service or sticky cookie routing ignoring live KV% and long-running streams | Switch to inference-aware routing (Gateway API Inference Extension / llm-d) or least-in-flight-requests |
| Pod takes 8 minutes to become Ready on rollout | Downloading 140 GB model weights from public internet on every pod start | Pre-stage weights on regional GCS/S3 with fast CSI/node-local NVMe cache or OCI artifact streaming |

## 11. Security & Multi-Tenancy Considerations

- Never expose raw vLLM/SGLang `/v1/completions` ports directly to users — always place an authenticated AI Gateway in front enforcing JWT/OIDC auth, tenant quotas, and prompt/output guardrails.
- Pin exact container image digests (`@sha256:...`) and model revision SHAs in your KServe/Helm manifests (see INFRA-014).

## 12. Production Operational Considerations

- Configure Kubernetes `readinessProbe` on `/health` with generous `startupProbe` timeouts (model loading into VRAM can take 60–180 seconds!).
- Use `preStop` lifecycle hooks + `terminationGracePeriodSeconds: 60` so in-flight SSE token streams finish gracefully during rolling updates.

## 13. Measurable Acceptance Criteria

- [ ] Can draw the 4-layer Kubernetes AI serving stack (AI Gateway -> Inference Router -> Serving Engine -> GPU Node Pool) and justify each component.
- [ ] Can explain why round-robin LoadBalancers degrade LLM tail latency and prefix-cache hit rate.

## 14. Recall Quiz (with Answers)

**Q1. What is the difference between an Inference Engine (vLLM/SGLang) and an Orchestration/Routing layer (KServe/llm-d/Gateway API Inference Extension)?**

<details><summary>Show answer</summary>

The engine executes GPU math and manages VRAM/batching on a single replica; the orchestration/routing layer handles Kubernetes lifecycle, autoscaling, and smart routing across many replicas based on KV cache %, queue depth, and prefix affinity.

</details>

**Q2. Why does standard Kubernetes round-robin routing perform poorly for LLM serving?**

<details><summary>Show answer</summary>

Because LLM requests are long-lived, vary wildly in compute cost, and benefit hugely from warm KV prefix caches; round-robin ignores pod KV saturation and breaks prefix locality.

</details>

**Q3. When would you choose `vLLM` vs `TensorRT-LLM` vs `llama.cpp`?**

<details><summary>Show answer</summary>

`vLLM` is the best default for Kubernetes GPU fleets; `TensorRT-LLM` is for massive fixed-model NVIDIA fleets where peak efficiency justifies engine compilation overhead; `llama.cpp` is for local laptops, CPUs, and edge devices.

</details>

## 15. Principal Engineer Interview & Architecture-Review Questions

**1. You run a 10-replica vLLM fleet on GKE serving multi-turn coding agents. How do you cut p95 TTFT by 50% without adding GPUs?**
- *Strong Principal-level answer:* 1) Audit system prompts to ensure static prefix comes first; 2) enable Automatic Prefix Caching + Chunked Prefill; 3) replace round-robin Service routing with prefix-aware + KV-utilization-aware routing (Gateway API Inference Extension / llm-d) so follow-up turns land on warm pods without overloading any single pod.

## 16. References & Further Reading

- [Kubernetes Gateway API Inference Extension](https://gateway-api-inference-extension.sigs.k8s.io/) — Official Kubernetes SIG-Network project for KV/queue/LoRA-aware LLM routing.
- [llm-d Project (Kubernetes-native distributed LLM inference)](https://llm-d.ai/) — Prefix-aware routing and disaggregated prefill/decode on Kubernetes + vLLM.
- [KServe Documentation](https://kserve.github.io/website/) — Standardized Kubernetes ML inference CRDs.

---

## Navigation

[← INFRA-006](INFRA-006.md) · [Specialization Index](../tracks/advanced-ai-infrastructure.md) · [Calculator Hub](../calculators/index.html) · [Visual HTML](html/INFRA-007.html) · [INFRA-008 →](INFRA-008.md)
