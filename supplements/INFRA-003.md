# INFRA-003: Model Formats and Quantization (GGUF, Safetensors, FP32 to INT4, GPTQ, AWQ)

- **Specialization:** Advanced AI Infrastructure (Module 3 of 15)
- **Estimated study duration:** 60–75 minutes
- **Prerequisites:** [INFRA-001: GPU Hardware Architecture](INFRA-001.md), [INFRA-002: GPU Software Stack](INFRA-002.md), [Day 50: Quantisation, batching and hosted-vs-self-hosted economics](../lessons/day-050.md)
- **Visual HTML version:** [INFRA-003.html](html/INFRA-003.html)
- **Previous module:** [INFRA-002: GPU Software Stack](INFRA-002.md) · **Next module:** [INFRA-004: GPU Memory Management](INFRA-004.md) · **Accelerated Track:** [Week 2 — GPU Fundamentals and Inference](../tracks/personalized-ai-platform-architect.md#week-2-gpu-fundamentals-and-inference)
- **Companion calculator:** [Calculator 1 — Model Weight Memory](../calculators/model-weight-memory.html)

---

## 1. Learning Objectives

By the end of this module, you will be able to:
1. Explain **why** model artifacts moved from Python pickle checkpoints to **Safetensors** (safe loading) and **GGUF** (single-file, self-describing, CPU/edge inference).
2. Describe the bit layout, range, and precision of **FP32, FP16, BF16, FP8 (E4M3/E5M2), INT8, and INT4**, and compute **bytes per parameter** for each.
3. Explain how **GPTQ**, **AWQ**, and **llama.cpp K-quants** work internally, including **group scales, zero-points, calibration, and mixed-precision tensor assignment**.
4. Calculate **theoretical checkpoint sizes** including **quantization metadata overhead** and **FP16 retention of sensitive tensors**.
5. Evaluate **quantization quality trade-offs** using perplexity, KL divergence, and task-level evals—including security/red-team evals.
6. Choose a format and precision for a given deployment target (GPU serving, CPU/edge, fine-tuning base) and defend the choice in an architecture review.

---

## 2. Concise Summary

A model's **weights** are just numbers, and the **number format** decides how many bytes each weight occupies, how accurately it is represented, and which hardware can multiply it quickly. **Quantization** maps high-precision weights (FP32/BF16) onto fewer bits (FP8/INT8/INT4) using **scales** (and sometimes **zero-points**) per tensor, channel, or group. Done well, it cuts weight memory **2–4x** and often speeds up **memory-bandwidth-bound decode**. Done carelessly, it silently degrades reasoning, multilingual quality, tool-calling reliability, or safety behavior. The **file format** (Safetensors vs GGUF vs legacy pickle) separately decides **how safely and portably** those weights are stored and loaded.

---

## 3. Problem-Driven Conceptual Explanation

### What problem existed before modern formats and quantization?
Early deep-learning checkpoints were commonly saved with Python's `pickle` (e.g., legacy PyTorch `.bin`/`.pt` files). Pickle is a **stack-based virtual machine**: loading a file can execute arbitrary code embedded in it. Sharing checkpoints from public hubs therefore meant **executing untrusted code on load**. Separately, large models were stored in FP32 (4 bytes per parameter): a 70B model needs ~280 GB just for weights, far beyond a single GPU.

### Why were previous approaches insufficient?
- **Security:** `torch.load` on pickle-based files could run attacker-controlled code; scanning after the fact is unreliable.
- **Memory:** FP16/BF16 halves memory but a 70B model still needs ~140 GB.
- **Portability:** Framework-specific checkpoints bundled Python metadata and were awkward for CPU, laptop, and edge runtimes.

### So you use Safetensors / GGUF + Quantization
- **Safetensors** stores a JSON header (tensor names, dtypes, shapes, byte offsets) followed by raw tensor bytes. Loading is a **memory-mapped read**, not code execution, and the format validates offsets.
- **GGUF** (GPT-Generated Unified Format, used by **llama.cpp**) is a single binary file containing key-value metadata (architecture, tokenizer, chat template, quantization type) plus tensors, designed for fast **mmap** loading and for running on CPUs, Apple Silicon, and GPUs.
- **Quantization** reduces bits per weight. Because decode is usually **memory-bandwidth-bound** (see [INFRA-001](INFRA-001.md)), fewer bytes per weight can also mean more tokens per second.

### How quantization works internally
1. **Find the range.** For a group of weights, compute the maximum absolute value (symmetric) or min/max (asymmetric).
2. **Derive a scale.** Symmetric INT8: `scale = max(|w|) / 127`. Asymmetric INT4: `scale = (max - min) / 15`, with a **zero-point** so that the integer 0 maps to the float 0.
3. **Quantize.** `q = round(w / scale) + zero_point`, clamped to the integer range.
4. **Dequantize at compute time.** `w' = (q - zero_point) * scale`. The error `w' - w` is the **quantization noise**.
5. **Smaller groups = less error, more metadata.** Per-tensor scales are cheap but coarse; **group size 128** (common in GPTQ/AWQ) gives each 128 weights their own scale.

### Post-training quantization methods
- **GPTQ** — layer-by-layer **weight-only** quantization that uses approximate second-order (Hessian) information from a small **calibration set** to adjust remaining weights and compensate for rounding error. Typically 4-bit or 3-bit with group size 128.
- **AWQ (Activation-aware Weight Quantization)** — observes that a small fraction (~1%) of **salient weight channels** matter most, identified by **activation magnitudes** (not weight magnitudes). It scales those channels up before quantization (and folds the inverse scale into the preceding layer), protecting them without mixed-precision storage.
- **llama.cpp K-quants (Q4_K_M, Q5_K_M, Q6_K, Q8_0)** — block quantization with **super-blocks** that store quantized scales; the `_M`/`_S`/`_L` suffixes indicate a **mixture**: some sensitive tensors (e.g., attention `v_proj`, `ffn_down`) use higher-bit types.
- **FP8 (E4M3)** — a floating-point format, so it keeps a wide dynamic range relative to INT8; common for weights **and** activations on Hopper/Ada/Blackwell GPUs with native FP8 Tensor Cores. DeepSeek-V3, for example, was released with **block-wise FP8** weights (128x128 blocks).

---

## 4. Visual Architecture & Data Flow

### Numeric format bit layouts
```
FP32  [S|EEEEEEEE|MMMMMMMMMMMMMMMMMMMMMMM]  1 sign + 8 exponent + 23 mantissa  = 4 bytes
FP16  [S|EEEEE|MMMMMMMMMM]                  1 sign + 5 exponent + 10 mantissa  = 2 bytes
BF16  [S|EEEEEEEE|MMMMMMM]                  1 sign + 8 exponent +  7 mantissa  = 2 bytes
FP8   [S|EEEE|MMM]  (E4M3)                  1 sign + 4 exponent +  3 mantissa  = 1 byte
FP8   [S|EEEEE|MM]  (E5M2)                  1 sign + 5 exponent +  2 mantissa  = 1 byte
INT8  [bbbbbbbb]                            signed integer -128..127           = 1 byte
INT4  [bbbb]                                signed integer  -8..7             = 0.5 byte
```
- **FP16** has more mantissa bits (precision) but a small exponent range (overflow/underflow risk).
- **BF16** keeps FP32's exponent range (same dynamic range) with fewer mantissa bits—preferred for training and widely used for inference.

### Safetensors file layout
```
+------------------+----------------------------------------------+----------------------------+
| 8 bytes          | N bytes JSON header                          | Raw tensor data            |
| header length N  | {"t": {"dtype":"BF16","shape":[..],          | [tensor t bytes][tensor u] |
| (little-endian)  |         "data_offsets":[start,end]}, ...}    | contiguous, mmap-friendly  |
+------------------+----------------------------------------------+----------------------------+
        No executable code. Loader validates offsets, dtypes and sizes before reading.
```

### GGUF file layout
```
+--------+---------+----------------+---------------------+------------------+
| "GGUF" | version | tensor_count   | metadata_kv_count   | metadata KVs     |
| magic  |         |                |                     | arch, tokenizer, |
|        |         |                |                     | quant type, ...  |
+--------+---------+----------------+---------------------+------------------+
| tensor info (name, dims, type, offset) ...   | padding | tensor data blocks |
+----------------------------------------------+---------+--------------------+
```

### Quantization pipeline (data flow)
```
 BF16/FP16 Safetensors (HF hub, pinned revision)
        |
        +--> verify hash/signature --> scan (e.g., ModelScan) --> license check
        |
        v
 +-------------------+     calibration data (representative, license-clean)
 | Quantizer         | <-----------------------------------------------
 | GPTQ / AWQ /      |
 | FP8 / llama.cpp   |
 +-------------------+
        |
        v
 Quantized artifact (Safetensors-GPTQ/AWQ/FP8 or GGUF Q4_K_M...)
        |
        +--> quality eval (perplexity, task eval, tool-calling, safety eval)
        |
        v
 Serving engine (vLLM / SGLang / TensorRT-LLM / llama.cpp) --> dequant in kernel --> matmul
```

---

## 5. Worked Numerical Examples (Theoretical Sizes)

> **Disclaimer:** All sizes below are **theoretical calculations** from parameter counts and bits-per-weight, except where a row is explicitly labeled as a **published llama.cpp file-size table** value. They are not measured GPU allocations; runtime memory is covered in [INFRA-004](INFRA-004.md).

### Example A: Llama-3.1-8B (8.03B parameters) across precisions
Formula: `bytes = parameters x bits_per_weight / 8`; `GiB = bytes / 2^30`.

| Precision | Bits/weight | Bytes/param | Theoretical size (GiB) | Notes |
|---|---:|---:|---:|---|
| FP32 | 32 | 4.000 | 29.91 | Rarely used for serving |
| FP16 / BF16 | 16 | 2.000 | 14.96 | Baseline for GPU serving |
| FP8 / INT8 | 8 | 1.000 | 7.48 | Plus scale metadata |
| INT4 (ideal) | 4 | 0.500 | 3.74 | Lower bound, no metadata |
| INT4, group 128 + FP16 scale | 4.125 | 0.516 | 3.86 | Scale adds 16/128 = 0.125 bits/weight |
| INT4, group 128 + FP16 scale + INT4 zero-point | 4.156 | 0.520 | 3.89 | Asymmetric quantization |
| Q4_K_M (llama.cpp table, Llama-3.1-8B) | ~4.89 | ~0.61 | 4.58 | Published llama.cpp size incl. mixed K-quant tensors |
| Q5_K_M (llama.cpp table) | ~5.70 | ~0.71 | 5.33 | Published llama.cpp table |
| Q6_K (llama.cpp table) | ~6.56 | ~0.82 | 6.14 | Published llama.cpp table |
| Q8_0 (llama.cpp table) | ~8.50 | ~1.06 | 7.95 | Published llama.cpp table (8-bit + FP16 scale per 32) |

**Group-scale overhead derivation:** one FP16 scale (16 bits) per 128 weights = `16/128 = 0.125` bits per weight, i.e., **+3.1%** over pure 4-bit. With group size 32 the overhead grows to `16/32 = 0.5` bits/weight (**+12.5%**).

### Example B: Mixed precision — keeping embeddings in FP16
Llama-3.1-8B has vocabulary 128,256 and hidden size 4,096, with **untied** input embeddings and output (`lm_head`) matrices:
- Embedding parameters = `128,256 x 4,096 = 525.3M` each, so **~1.05B** for both matrices (~13% of 8.03B).
- If the body is INT4 (0.5 B/param) but both matrices stay FP16 (2 B/param):
  - Body: `(8.03 - 1.05)B x 0.5 = 3.49 GB`
  - Embeddings + lm_head: `1.05B x 2 = 2.10 GB`
  - Total ≈ **5.59 GB** vs **4.02 GB** if everything were INT4 — mixed precision costs ~1.6 GB but protects quality-sensitive layers.
- Lesson: small models feel mixed-precision retention more, because embeddings are a larger share of parameters.

### Example C: 70B model on one vs multiple GPUs
- 70B BF16 ≈ `70e9 x 2 = 140 GB` → does not fit one 80 GB GPU; needs tensor parallelism (`INFRA-005`) or quantization.
- 70B FP8 ≈ 70 GB → fits an 80 GB GPU **only weights**, leaving almost nothing for KV cache.
- 70B INT4 ≈ 35 GB (+ metadata) → fits one 48 GB L40S for weights, but KV cache for long contexts still needs headroom.

### Example D: DeepSeek-V3 (671B total parameters, MoE)
- Weight memory depends on **total** parameters (all experts must be stored), not active parameters (~37B per token).
- Released FP8 weights ≈ `671e9 x 1 byte ≈ 671 GB` plus block scales → requires multi-GPU/multi-node capacity even before KV cache.

---

## 6. Technology Comparison

### 6.1 File formats

| Format | Safe to load untrusted? | Typical use | Quantization support | Notes |
|---|---|---|---|---|
| **Pickle (`.bin`, `.pt`, `.ckpt`)** | **No** — can execute code | Legacy checkpoints | Any (stored as tensors) | Avoid for third-party downloads; convert to Safetensors |
| **Safetensors** | Yes (no code execution; offset validation) | Hugging Face distribution, GPU serving (vLLM, SGLang, TGI) | FP8, GPTQ, AWQ, compressed-tensors stored in Safetensors | Memory-mapped, lazy partial loading |
| **GGUF** | Generally data-only, but parsers have had memory-safety bugs — keep runtimes patched | llama.cpp, Ollama, CPU/edge/Apple Silicon | Q2_K … Q8_0, K-quants, IQ-quants | Single file with tokenizer + metadata |
| **TensorRT-LLM engine** | Engine is built for specific GPU/TRT version | NVIDIA-optimized deployment | FP8, INT8, INT4 AWQ | Not portable across GPU architectures/versions |

### 6.2 Numeric formats

| Format | Bytes | Dynamic range | Precision | Hardware acceleration |
|---|---:|---|---|---|
| FP32 | 4 | Very wide | High | All GPUs (baseline) |
| FP16 | 2 | Narrower (overflow risk) | Good | Tensor Cores (Volta+) |
| BF16 | 2 | Same as FP32 | Moderate | Tensor Cores (Ampere+) |
| FP8 E4M3 | 1 | Moderate, needs scaling | Low–moderate | Ada, Hopper, Blackwell |
| INT8 | 1 | Set by scale | Low–moderate | Tensor Cores (Turing+) |
| INT4 | 0.5 | Set by scale/group | Low | Weight-only kernels (Marlin etc.), some native support |

### 6.3 Quantization methods

| Method | Weights / activations | Calibration needed | Strengths | Limitations |
|---|---|---|---|---|
| **GPTQ** | Weight-only (W4A16, W3A16) | Yes (small set) | Good 4-bit accuracy; widely supported | Calibration-set dependent; slower to quantize |
| **AWQ** | Weight-only (W4A16) | Yes (activation stats) | Protects salient channels; fast kernels | Still 4-bit noise on small models |
| **FP8 (W8A8)** | Weights + activations | Optional (static) or dynamic scales | Native Tensor Core speed on Hopper+; minimal quality loss | Needs FP8-capable GPU for full benefit |
| **SmoothQuant / INT8 W8A8** | Weights + activations | Yes | Handles activation outliers | More tuning |
| **bitsandbytes NF4** | Weight-only 4-bit | No | Easy QLoRA fine-tuning base | Serving throughput lower than AWQ/GPTQ kernels |
| **GGUF K-quants** | Weight-only mixed | Optional imatrix | CPU/edge friendly; many size/quality points | GPU throughput usually below vLLM FP8/AWQ |

---

## 7. Decision Guide & Trade-Offs

### When to choose each option
- **BF16 Safetensors** — quality baseline, evaluation/judge models, when VRAM is plentiful.
- **FP8** — default production choice on Hopper/Ada/Blackwell when you want ~2x memory savings with minimal quality loss and Tensor Core speedups.
- **AWQ / GPTQ INT4** — when VRAM is the constraint (e.g., 70B on one 48–80 GB GPU, or 8B on small GPUs) and evals show acceptable quality loss.
- **GGUF Q4_K_M / Q5_K_M** — laptops, CPUs, Apple Silicon, offline or air-gapped tools using llama.cpp/Ollama.
- **Q6_K / Q8_0** — when you want near-BF16 quality on CPU/edge and can afford the size.
- **Avoid ≤3-bit** for reasoning, code, tool-calling, or safety-critical judges unless task evals prove otherwise.

### Key trade-offs
- **Memory vs quality:** fewer bits → smaller memory → more quantization noise; small models degrade more than large ones at the same bit width.
- **Speed:** weight-only INT4 speeds up **decode** (bandwidth-bound) but can slow **prefill** (compute-bound) because of dequantization overhead, unless optimized kernels are used.
- **Calibration dependence:** GPTQ/AWQ quality depends on calibration data; calibration that doesn't match production traffic (language, domain) can hurt.
- **KV cache is not quantized by weight quantization:** weight-only INT4 does not shrink the KV cache (see [INFRA-004](INFRA-004.md)).

### DevOps analogy—and where it breaks down
- **Analogy:** Quantization is like **lossy image compression** (JPEG quality levels): smaller files, some artifacts, and a quality setting you choose per use case. Safetensors vs pickle is like **loading a data file vs running an installer**.
- **Where it breaks down:** Image artifacts are visible; quantization damage can be **invisible on average perplexity** yet show up on specific tasks (math, tool calls, rare languages) or on **safety refusals**. Always measure task-level and safety evals.

---

## 8. Troubleshooting, Security & Production Operations

### Troubleshooting scenarios
1. **Symptom:** Quantized model loads but outputs gibberish.
   - **Likely causes:** Wrong quantization config for the engine (e.g., GPTQ vs AWQ kernel mismatch), missing `quantization_config`, group size/desc_act mismatch, or corrupted/partial download.
   - **Fix:** Check the model card's quantization method, match engine flags, verify file hashes against the pinned revision.
2. **Symptom:** INT4 model uses more VRAM than expected.
   - **Likely causes:** Scales/zero-points, FP16 embeddings/lm_head, engine dequantization buffers, or the engine up-converting weights.
   - **Fix:** Inspect per-tensor dtypes; compare with [Calculator 1](../calculators/model-weight-memory.html).
3. **Symptom:** Tool-calling JSON becomes invalid more often after 4-bit quantization.
   - **Likely cause:** Quantization noise affecting structured-output reliability.
   - **Fix:** Run schema-validity evals; try FP8 or Q5_K_M/Q6_K; keep output head in higher precision.
4. **Symptom:** FP8 model slower than BF16 on an older GPU.
   - **Likely cause:** GPU lacks native FP8 Tensor Cores (e.g., A100), so FP8 is emulated or up-converted.

### Security considerations
- **Supply chain:** Prefer **Safetensors**; never load untrusted pickle files. **Pin model revisions** by commit hash, verify SHA-256 checksums, and scan artifacts (e.g., ModelScan) before promotion.
- **Third-party quantized models:** Community quantizations on public hubs may come from unknown quantizers or be tampered with. Prefer quantizing in-house from a verified base, or use trusted publishers; record provenance.
- **Parser safety:** GGUF/other parsers are native code; keep llama.cpp/Ollama versions patched against memory-safety advisories and run conversion in sandboxed CI.
- **Licensing:** Quantized derivatives inherit the base model's license terms; record license acceptance in the model registry.
- **Safety drift:** Quantization can change refusal and jailbreak behavior. **Re-run safety/red-team evals** on every quantized variant before production.
- **Calibration data privacy:** Calibration sets must not contain confidential or personal data that could be memorized or leaked via artifacts.

### Production operational considerations
- Store artifacts in an internal registry/bucket with immutable digests; promote through environments by digest, not tag.
- Record for each deployment: base model revision, quantization method, group size, calibration dataset ID, eval results.
- Keep a BF16 "golden" deployment or eval reference to detect regressions.

---

## 9. Hands-On Exercise (CPU-Runnable, Python stdlib)

Simulate symmetric group-wise quantization and measure error vs metadata overhead. No GPU or third-party packages required.

```python
import random, math

random.seed(7)
weights = [random.gauss(0, 0.02) for _ in range(4096)]
weights[100] = 0.25   # an outlier weight

def quantize_symmetric(ws, bits, group):
    qmax = 2 ** (bits - 1) - 1
    deq, scale_count = [], 0
    for i in range(0, len(ws), group):
        g = ws[i:i + group]
        scale = max(abs(x) for x in g) / qmax or 1.0
        scale_count += 1
        for x in g:
            q = max(-qmax - 1, min(qmax, round(x / scale)))
            deq.append(q * scale)
    return deq, scale_count

def rmse(a, b):
    return math.sqrt(sum((x - y) ** 2 for x, y in zip(a, b)) / len(a))

print(f"{'bits':>4} {'group':>6} {'bits/wt':>8} {'RMSE':>10}")
for bits in (8, 4):
    for group in (len(weights), 128, 32):
        deq, n_scales = quantize_symmetric(weights, bits, group)
        bpw = bits + n_scales * 16 / len(weights)   # FP16 scale per group
        print(f"{bits:>4} {group:>6} {bpw:>8.3f} {rmse(weights, deq):>10.6f}")
```

**Expected observations (theoretical simulation):**
- 8-bit error is far smaller than 4-bit error.
- Smaller groups reduce RMSE (the outlier only pollutes its own group) but increase bits/weight because of extra FP16 scales.
- Group 32 at 4-bit costs 4.5 bits/weight vs 4.125 at group 128.

### Measurable Acceptance Criteria
- [ ] Compute theoretical sizes for an 8B model in FP32, BF16, FP8, INT8, and INT4 (with and without group scales).
- [ ] Explain the difference between FP16 and BF16 bit layouts and why BF16 is preferred for training.
- [ ] Explain how GPTQ and AWQ differ (error compensation vs activation-aware channel scaling).
- [ ] Run the exercise and show that smaller groups lower RMSE but raise bits/weight.
- [ ] List at least three security checks for a third-party quantized model.
- [ ] Distinguish file-format safety (Safetensors vs pickle) from numeric precision.

---

## 10. Recall Quiz & Architecture Review Questions

### Recall Quiz
1. **Why is Safetensors safer than pickle-based checkpoints?**
   - *Answer:* It stores only a JSON header plus raw tensor bytes and never executes code on load; pickle can execute arbitrary code embedded in the file.
2. **How many mantissa bits do FP16 and BF16 have?**
   - *Answer:* FP16 has 10; BF16 has 7, but BF16 keeps FP32's 8-bit exponent (same dynamic range).
3. **What does AWQ use to identify salient weights?**
   - *Answer:* Activation magnitudes — channels with large activations are scaled to protect them during quantization.
4. **Why does INT4 with group size 128 cost more than 4 bits per weight?**
   - *Answer:* Each group stores a scale (e.g., FP16 = 16 bits / 128 = 0.125 bits/weight), plus possibly a zero-point.
5. **Does weight-only INT4 quantization reduce KV cache memory?**
   - *Answer:* No. KV cache precision is configured separately (e.g., FP16/FP8 KV cache).

### Principal / Architecture Review Questions
1. *A team wants to serve a 70B model on a single 80 GB GPU and proposes a community INT4 GPTQ checkpoint from a public hub. What do you evaluate before approving (quality, security, memory, licensing)?*
2. *Your safety judge model was validated in BF16. After moving to FP8 to save cost, how do you prove safety behavior has not regressed, and what rollback criteria do you set?*
3. *When would you choose FP8 over INT4 AWQ even though INT4 uses less memory?*

---

## 11. Official Technical References

- [Safetensors documentation & format (Hugging Face)](https://huggingface.co/docs/safetensors/index)
- [Hugging Face Transformers Quantization Overview](https://huggingface.co/docs/transformers/main/en/quantization/overview)
- [llama.cpp — GGUF specification](https://github.com/ggml-org/ggml/blob/master/docs/gguf.md)
- [llama.cpp — Quantize README (bits/weight table for Llama-3.1-8B)](https://github.com/ggml-org/llama.cpp/blob/master/tools/quantize/README.md)
- [GPTQ paper: Accurate Post-Training Quantization for Generative Pre-trained Transformers](https://arxiv.org/abs/2210.17323)
- [AWQ paper: Activation-aware Weight Quantization](https://arxiv.org/abs/2306.00978)
- [FP8 Formats for Deep Learning (E4M3 / E5M2)](https://arxiv.org/abs/2209.05433)
- [ModelScan — model artifact scanner](https://github.com/protectai/modelscan)

*Bits-per-weight values for K-quants are taken from the llama.cpp quantize README table for Llama-3.1-8B (checked Dec 24, 2026); they vary slightly by model.*

---

## 12. Memorable Principle

> **"Format decides whether a model is safe to load; precision decides how many bytes each weight costs and how much quality you trade—verify both, and re-evaluate safety after every quantization."**

---

[← Previous: INFRA-002 GPU Software Stack](INFRA-002.md) · [Visual HTML Version](html/INFRA-003.html) · [Next: INFRA-004 GPU Memory Management →](INFRA-004.md)
