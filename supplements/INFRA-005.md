# INFRA-005: Distributed Inference (Tensor, Pipeline, Data, Expert & Context Parallelism Across Multi-GPU & Multi-Node)

> **Specialization:** [Advanced AI Infrastructure](../tracks/advanced-ai-infrastructure.md) · **Visual HTML:** [INFRA-005.html](html/INFRA-005.html)
> **Estimated study duration:** 75–90 min · **Prerequisites:** [INFRA-004 (GPU Memory)](INFRA-004.md), [INFRA-001 (GPU Hardware)](INFRA-001.md)
- **Related interactive calculators:** [Calc 3: Total GPU VRAM Sizing](../calculators/total-gpu-vram-sizing.html)

---

## 1. Learning Objectives

- Explain why a 70B or 405B parameter model cannot fit on one GPU and why splitting it requires choosing the right parallelism strategy
- Contrast Tensor Parallelism (TP), Pipeline Parallelism (PP), Data Parallelism (DP), Expert Parallelism (EP), and Context Parallelism (CP) in plain English
- Calculate memory per GPU and communication frequency for TP vs PP vs DP on real multi-GPU topologies
- Choose the right TP × PP × DP combination for single-node NVLink vs multi-node clusters

## 2. Concise Summary

When an AI model's weights and KV cache exceed a single GPU's VRAM — or when one GPU is too slow for your latency SLO — you spread the work across multiple GPUs. This module explains the five parallelism strategies (Data, Tensor, Pipeline, Expert, and Context) in plain English so you never over-split across slow network links.

## 3. Plain-English Intuition & Problem-Driven Explanation

### Start here: plain-English intuition
Imagine baking 1,000 cakes for a wedding. **Data Parallelism (DP)** is having 4 identical kitchens, each baking 250 whole cakes independently (more throughput, same time per cake!). **Tensor Parallelism (TP)** is putting 4 chefs around *one* giant mixing bowl so they chop, stir, and frost every single layer together (faster single cake, but they must stand elbow-to-elbow talking constantly!). **Pipeline Parallelism (PP)** is an assembly line: Kitchen 1 bakes the sponge, passes it down the hall to Kitchen 2 for frosting, then Kitchen 3 for decoration (fits a huge recipe across buildings, less chatter, but adds handoff wait time). **Expert Parallelism (EP)** puts the chocolate chef in Room A and the fruit chef in Room B so only the needed specialist works on each order. **Context Parallelism (CP)** splits a 100-page recipe book across 4 readers who each read 25 pages at once!

### What problem existed before this?
A 70B-parameter model in BF16 (2 bytes/param) needs **~140 GB** just for model weights — before adding a single byte of KV cache! Even an 80 GB H100 GPU throws an instant Out-Of-Memory (OOM) error. Meanwhile, a 405B model in BF16 needs **~810 GB** — larger than an entire 8×80 GB GPU server!

### Why were previous approaches insufficient?
Offloading model weights to CPU RAM over PCIe (~32–64 GB/s) is **50–100× slower** than GPU HBM (~3,350 GB/s on H100), turning a 40-token/sec model into an unusable 1-token/sec crawl. You need multiple GPUs pooling their VRAM and memory bandwidth together.

### So you use Distributed Inference
Combine **Data Parallelism (DP)** for throughput, **Tensor Parallelism (TP)** inside a fast NVLink node for low latency and fitting large weights, **Pipeline Parallelism (PP)** across nodes when a model exceeds one server, **Expert Parallelism (EP)** for Mixture-of-Experts (MoE) models, and **Context Parallelism (CP)** for ultra-long prompts (100K–1M tokens).

### How it works internally
- **Data Parallelism (DP):** Full copy of model weights on every replica. Zero cross-replica GPU communication! Linearly multiplies throughput (requests/sec), does NOT reduce memory per GPU or single-request latency.
- **Tensor Parallelism (TP):** Splits every weight matrix (Attention heads and MLP layers) horizontally/vertically across `TP` GPUs. Every single transformer layer runs **2 All-Reduce** synchronizations across GPUs — so TP *demands* ultra-fast intra-node NVLink (600–900 GB/s), never slow Ethernet!
- **Pipeline Parallelism (PP):** Assigns Layers 1–40 to Node 1 and Layers 41–80 to Node 2. Only tiny activation tensors cross the inter-node network once per stage boundary (point-to-point Send/Recv), making PP viable across nodes, at the cost of pipeline bubbles and slightly higher latency.
- **Expert Parallelism (EP):** Used for Mixture-of-Experts (MoE) models like DeepSeek-V3 or Mixtral where only 2–8 of 64+ experts activate per token. Different experts live on different GPUs, routed via All-to-All communication.
- **Context Parallelism (CP / Ring Attention):** Splits a massive input sequence (e.g., 256K tokens) along the *sequence length* dimension across GPUs so KV cache and attention compute don't OOM a single GPU.

### DevOps / Kubernetes analogy (and where it breaks down)
- **Analogy:** Data Parallelism is a standard Kubernetes `Deployment` with `replicas: 4` behind a LoadBalancer. Tensor Parallelism is a tightly coupled HPC cluster sharing memory over an ultra-low-latency fabric. Pipeline Parallelism is a multi-stage processing pipeline passing messages from Stage 1 to Stage 2.
- **Where the analogy breaks down:** In Kubernetes, scaling `replicas` from 1 to 4 gives ~4× throughput with almost zero code changes. Scaling `TP` from 1 to 4 does *not* give 4× speed — All-Reduce synchronization overhead eats 15–35% of the gain, and if you accidentally span TP across two servers over 100 Gbps Ethernet, latency collapses instead of improving!

> **Memorable principle:** Scale out with Data Parallelism first, scale across NVLink with Tensor Parallelism second, and cross node boundaries with Pipeline Parallelism only when a model outgrows one server.

## 4. Visual Architecture & Request / Data Flow

```text
SINGLE 8xH100 NODE (NVLink 900 GB/s)            TWO NODES (InfiniBand / Ethernet)
+------------------------------------+         +---------------+       +---------------+
| Replica 1 (DP=1): TP=4 (GPUs 0..3) |         | Node 1 (PP=1) | ----> | Node 2 (PP=2) |
|   All-Reduce over NVLink every lyr |         | Layers 1..40  | Send  | Layers 41..80 |
| Replica 2 (DP=2): TP=4 (GPUs 4..7) |         |  (TP=8 inside)| Activ |  (TP=8 inside)|
+------------------------------------+         +---------------+       +---------------+
```

*Golden rule of distributed inference: always prefer DP > intra-node TP > inter-node PP.*

## 5. Worked Numerical Examples (Theoretical Estimates)

> *Note: All calculations below are **theoretical estimates** derived from published hardware/model formulas, not measured hardware benchmarks.*

### Example A: Sizing Llama-3.1-70B (BF16) on an 8× H100 (80 GB) Node

Total BF16 weights ≈ `70.6B × 2 bytes ≈ 131.5 GiB`. Cannot fit on 1× 80 GB GPU. With **TP=2**, weights per GPU = `131.5 / 2 = 65.8 GiB`, leaving only ~14 GiB for KV cache + runtime overhead (tight!). With **TP=4**, weights per GPU = `32.9 GiB`, leaving **~47 GiB/GPU** for KV cache and giving ~3× higher effective memory bandwidth per token! On an 8-GPU node, you run **2 independent DP replicas of TP=4** (total `DP=2 × TP=4 = 8 GPUs`) instead of 1 giant TP=8 replica — maximizing both KV capacity and fault isolation.

### Example B: Why TP=4 Across PCIe Hurts (All-Reduce Count)

An 80-layer 70B model runs **2 All-Reduces per layer = 160 All-Reduces per single generated token!** If each All-Reduce takes 25 microseconds over NVLink, total sync overhead = `160 × 0.025 ms = 4.0 ms/token` (acceptable). Over slow PCIe/Ethernet at 300 microseconds per All-Reduce, sync alone burns `160 × 0.30 ms = 48 ms/token` — capping generation below 20 tok/s before even counting math!

## 6. Technology & Pattern Comparison

| Strategy | What is split? | Comm pattern | Needs NVLink? | Best for |
| --- | --- | --- | --- | --- |
| Data Parallel (DP) | Requests (full model copy) | None between GPUs | No | Scaling throughput (QPS) & fault isolation |
| Tensor Parallel (TP) | Matrices inside each layer | 2× All-Reduce / layer | YES (critical) | Fitting >1-GPU models & cutting single-user latency |
| Pipeline Parallel (PP) | Whole layers across stages | Point-to-point Send/Recv | Helpful, not required | Models exceeding 1 full 8-GPU node (e.g. 405B BF16) |
| Expert Parallel (EP) | MoE experts across GPUs | All-to-All token dispatch | High-BW fabric | Large Mixture-of-Experts models (Mixtral, DeepSeek) |
| Context Parallel (CP) | Sequence tokens (KV) | Ring attention / All-Gather | High-BW fabric | Ultra-long prompts (128K–1M tokens) |

## 7. Decision Guide & Trade-Offs

### When to choose what
- If the quantized model + KV budget fits comfortably on **1 GPU**, always use **DP=N, TP=1** (highest efficiency, zero comm overhead).
- If it needs 2–8 GPUs, use **TP=2, 4, or 8 inside a single NVLink node** — never split TP across two separate servers unless you have InfiniBand/RDMA and have benchmarked it.
- If it exceeds 1 full node (e.g., 405B BF16), use **TP=8 intra-node × PP=2 inter-node**.
- Never pick TP=3, 5, 6, or 7 unless attention head count divides evenly — powers of 2 (`2, 4, 8`) align cleanly with GQA KV-head counts.

### Key trade-offs & limitations
- Higher TP reduces per-token latency (more aggregate HBM bandwidth) but lowers GPU efficiency per dollar due to All-Reduce sync overhead.
- Higher PP avoids All-Reduce chatter across nodes but adds pipeline bubble idle time unless batch size is large enough to keep all stages busy.
- Multi-GPU replicas have a larger blast radius: if 1 GPU in a TP=8 replica fails (Xid error), all 8 GPUs drop out together.

## 8. Practical Code Example (stdlib Python)

### Distributed Parallelism Placement Advisor (stdlib Python)

Calculates per-GPU weight memory, remaining KV headroom, and recommends a clean (DP, TP, PP) topology for a given model and node spec.

```python
def recommend_parallelism(
    params_b: float, bytes_per_param: float,
    gpu_vram_gb: float, gpus_per_node: int, total_gpus: int,
    kv_headroom_gb: float = 18.0
) -> dict:
    """Theoretical topology advisor preferring DP > intra-node TP > inter-node PP."""
    weights_gb = params_b * bytes_per_param * 1.05
    usable_per_gpu = gpu_vram_gb * 0.90
    min_gpus_needed = 1
    for g in [1, 2, 4, 8, 16, 32]:
        if (weights_gb / g) + (kv_headroom_gb / max(1, min(g, gpus_per_node))) <= usable_per_gpu:
            min_gpus_needed = g
            break
    tp = min(min_gpus_needed, gpus_per_node)
    pp = max(1, (min_gpus_needed + tp - 1) // tp)
    dp = max(1, total_gpus // (tp * pp))
    return {
        "weights_gb": round(weights_gb, 1),
        "TP": tp, "PP": pp, "DP": dp,
        "weights_per_gpu_gb": round(weights_gb / (tp * pp), 1),
        "free_for_kv_per_gpu_gb": round(usable_per_gpu - weights_gb / (tp * pp), 1),
    }

if __name__ == "__main__":
    print("70B BF16 on 8x H100 80GB:", recommend_parallelism(70.6, 2.0, 80, 8, 8))
    print("70B FP8  on 8x H100 80GB:", recommend_parallelism(70.6, 1.0, 80, 8, 8))
    print("405B BF16 on 16x H100 80GB:", recommend_parallelism(405.0, 2.0, 80, 8, 16))
```

**Why this matters:** Notice how quantizing 70B from BF16 to FP8 drops minimum TP from 4 down to 2, instantly doubling your independent DP replicas from 2 to 4 on the exact same 8-GPU server!

## 9. Hands-On Exercises

1. Run the script above for an 8B FP16 model, a 70B INT4 model, and a 405B FP8 model on 8× H100 (80 GB) and 8× L4 (24 GB). Record which ones fit on 1 GPU vs need TP=4 vs need PP=2.
2. Explain in 3 plain-English sentences to a non-technical manager why running `2 replicas × TP=4` is safer and often higher-throughput than `1 replica × TP=8`.

## 10. Troubleshooting Scenarios

| Symptom | Likely Root Cause | Concrete Fix |
| --- | --- | --- |
| TP=4 hangs at startup with NCCL timeout | GPUs cannot reach each other over shared memory (`/dev/shm` too small in K8s pod) or P2P blocked | Mount `emptyDir` with `medium: Memory` at `/dev/shm` (>= 16 GiB) and verify `nvidia-smi topo -m` |
| Adding more GPUs (TP=2 -> TP=4) made decode SLOWER | Server lacks NVLink (PCIe-only) or model is too small so All-Reduce latency exceeds compute savings | Switch to DP replicas (TP=1 or TP=2) or move to an NVLink node |
| OOM on rank 0 only in Pipeline Parallelism | Embedding + LM head layers sit on stage 0/last stage, using more VRAM than middle stages | Rebalance layers per stage or lower `--gpu-memory-utilization` slightly |

## 11. Security & Multi-Tenancy Considerations

- Inter-node PP/TP traffic carries raw hidden-state activations (which can leak prompt content just like embeddings). Encrypt or isolate GPU cluster networks on dedicated VPC/RDMA fabrics.
- Avoid sharing a single TP=8 multi-node replica across untrusted security zones; use separate DP replicas per sensitivity tier.

## 12. Production Operational Considerations

- Always inspect `nvidia-smi topo -m` before setting `TP > 1` so you know whether GPUs are connected by NVLink (`NV#`) or PCIe (`SYS`/`PHB`).
- Monitor `nccl` collective stall time and GPU Xid errors; one unhealthy GPU in a TP group requires draining and replacing the whole replica pod.

## 13. Measurable Acceptance Criteria

- [ ] Can pick DP, TP, PP, EP, or CP for any given model size and hardware topology and justify the choice with memory and All-Reduce math.
- [ ] Can explain why TP belongs inside an NVLink node while PP/DP scale across nodes.

## 14. Recall Quiz (with Answers)

**Q1. Why does Tensor Parallelism (TP) require NVLink while Data Parallelism (DP) does not?**

<details><summary>Show answer</summary>

TP runs 2 All-Reduce synchronizations across GPUs on every single transformer layer for every generated token (160 syncs/token on an 80-layer model), so slow links kill latency. DP replicas are completely independent with zero GPU-to-GPU communication.

</details>

**Q2. Does increasing Data Parallelism (DP) from 1 to 4 make a single user's response faster?**

<details><summary>Show answer</summary>

No — DP increases total system throughput (4× more concurrent requests) and reduces queueing under load, but each individual request still runs on one replica at the same per-token speed.

</details>

**Q3. When do you choose Pipeline Parallelism (PP) over Tensor Parallelism (TP)?**

<details><summary>Show answer</summary>

When a model is too large to fit inside a single NVLink node (e.g., 405B BF16 needing 16× 80 GB GPUs across 2 nodes): use TP=8 inside each node and PP=2 across the inter-node link.

</details>

## 15. Principal Engineer Interview & Architecture-Review Questions

**1. You have an 8× H100 (80 GB) NVLink node to serve Llama-3.1-70B in FP8 (~75 GB weights). Would you deploy 1× TP=8, 2× TP=4, or 4× TP=2?**
- *Strong Principal-level answer:* Compare latency SLO vs throughput goal: 4× TP=2 gives highest aggregate throughput and best fault isolation (1 GPU failure loses 25% capacity, not 100%) with ~42 GB/GPU free for KV cache. Choose 2× TP=4 only if strict low-TPOT single-user latency requires 4× HBM bandwidth per token. Rarely choose 1× TP=8 unless serving extreme context lengths.

## 16. References & Further Reading

- [Shoeybi et al. — Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism](https://arxiv.org/abs/1909.08053) — Original Tensor Parallelism design used in vLLM and TensorRT-LLM.
- [vLLM Documentation — Distributed Inference and Serving](https://docs.vllm.ai/en/latest/serving/distributed_serving.html) — Practical flags for `--tensor-parallel-size` and `--pipeline-parallel-size`.

---

## Navigation

[← INFRA-004](INFRA-004.md) · [Specialization Index](../tracks/advanced-ai-infrastructure.md) · [Calculator Hub](../calculators/index.html) · [Visual HTML](html/INFRA-005.html) · [INFRA-006 →](INFRA-006.md)
