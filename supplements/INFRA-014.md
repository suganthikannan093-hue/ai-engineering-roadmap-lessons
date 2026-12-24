# INFRA-014: AI Supply-Chain Security (Model Provenance, Trusted Artifacts, Licensing, Signed Images & Secure Lifecycle)

> **Specialization:** [Advanced AI Infrastructure](../tracks/advanced-ai-infrastructure.md) · **Visual HTML:** [INFRA-014.html](html/INFRA-014.html)
> **Estimated study duration:** 75–90 min · **Prerequisites:** [INFRA-003 (Model Formats)](INFRA-003.md), [INFRA-010 (K8s GPU Infra)](INFRA-010.md)

---

## 1. Learning Objectives

- Explain why downloading a random model checkpoint from the internet is just as dangerous as running an unverified `curl | bash` binary
- Implement a 6-control AI Supply-Chain defense: Safetensors-only policy, immutable SHA-256 digests, Sigstore Cosign signing + SLSA provenance, license compliance, SBOM/AIBOM scanning, and air-gapped internal model registries
- Design a secure end-to-end Model Lifecycle (Ingest -> Scan -> Sign -> Promote -> Serve -> Revoke)

## 2. Concise Summary

Traditional DevSecOps scans container images and npm/PyPI packages — yet many teams let GPU pods download 140 GB model weights straight from public internet hubs at runtime with `:latest` tags and unsafe pickle formats! **AI Supply-Chain Security** brings SLSA provenance, artifact signing, format safety, and license governance to model weights and inference containers.

## 3. Plain-English Intuition & Problem-Driven Explanation

### Start here: plain-English intuition
Imagine a restaurant that inspects every oven and washes every knife (container security), yet lets strangers drop unmarked plastic bags of mystery ingredients through the back door straight into the soup pot (unverified public model weights)! One tampered Python `.bin`/`.pkl` checkpoint can execute **arbitrary malware** the instant PyTorch loads it — stealing every cloud credential on your GPU node! **AI Supply-Chain Security** locks the back door: every ingredient (model weight, tokenizer, LoRA adapter, container image) comes from an approved supplier, arrives in a tamper-evident sealed format (`Safetensors`), passes lab inspection (malware + license + eval scan), gets stamped with a cryptographic signature (**Cosign**), and enters the kitchen ONLY from your locked internal pantry!

### What problem existed before this?
Engineers deployed `vllm/vllm-openai:latest` pointing directly at `huggingface.co/some-user/model-quantized` (using `main` branch + `.bin` pickle files + `trust_remote_code=True`). If the upstream repo was hijacked or silently altered, production GPU nodes executed malicious Python code on the very next pod restart!

### Why were previous approaches insufficient?
Standard container vulnerability scanners (Trivy/Grype) only inspect OS/Python packages inside the Docker image — they are completely blind to model weights downloaded dynamically at pod startup, malicious `trust_remote_code=True` Python hooks, and restrictive model licenses.

### So you use AI Supply-Chain Security
Build a **Zero-Direct-Internet Model Promotion Pipeline**: mirror approved models into a private internal registry (GCS/S3/OCI), enforce **Safetensors/GGUF only** (block pickle `.pt`/`.bin` and `trust_remote_code=True`), verify **SHA-256 hashes + Sigstore Cosign signatures** via Kubernetes Admission Control (Kyverno/OPA), generate an **AI-BOM** (model card + license + dataset provenance), and deny public internet egress from GPU serving namespaces!

### How it works internally
- **Format Safety (No Pickle!):** Python `pickle` (`.pkl`, `.pt`, `.bin`) can run arbitrary OS commands via `__reduce__` during `torch.load()`. Enforce **Safetensors** (pure data tensor format, zero code execution) or verified **GGUF**; scan with `ModelScan` / `Picklescan`.
- **Disable `trust_remote_code=True`:** That flag literally downloads and runs arbitrary Python scripts from the model repo inside your GPU pod! Never allow it in production unless the exact commit SHA was security-reviewed and vendored.
- **Immutable Pinning & Signing:** Pin container images by `@sha256:...` digest and model checkpoints by exact commit SHA + per-file SHA-256 manifest; sign both with **Sigstore Cosign** and attest with **SLSA** build provenance.
- **Model Licensing Governance:** Open-weight != open-source! Apache-2.0 / MIT allow unrestricted commercial use; Llama Community License has MAU/naming clauses; CC-BY-NC forbids commercial use; research-only weights cannot enter paid products. Enforce an explicit license allowlist before promotion.
- **Kubernetes Admission Gate + Egress Deny:** Kyverno/OPA Gatekeeper rejects any GPU pod using `:latest`, unsigned images, or unapproved model buckets; a Kubernetes `NetworkPolicy` blocks GPU serving pods from reaching the public internet entirely.

### DevOps / Kubernetes analogy (and where it breaks down)
- **Analogy:** AI Supply-Chain Security is standard **SLSA + Cosign + Harbor/Artifact Registry + SBOM** extended from container images to model weights, tokenizers, LoRA adapters, and evaluation datasets.
- **Where the analogy breaks down:** You can inspect source code of an open-source Go binary line-by-line to prove there is no backdoor. You **cannot read 70 billion floating-point weights** by eye to prove there is no hidden sleeper-agent backdoor trigger — so **upstream provenance (who trained/quantized it) + behavioral red-team evaluation** are mandatory alongside cryptographic integrity!

> **Memorable principle:** A model checkpoint is executable supply-chain risk: pin exact SHAs, enforce Safetensors, sign everything, and never let production GPU pods pull from the public internet.

## 4. Visual Architecture & Request / Data Flow

```text
Public Hub (Untrusted) -> [Isolated Quarantine Pipeline]
                            1. Format check (Safetensors only, NO pickle)
                            2. Malware scan (ModelScan) + License check
                            3. Red-team / Golden Eval Gate
                            4. SHA-256 + Cosign Sign + AI-BOM
                                      |
                                      v
                          [Private Internal Model Registry]
                                      | (Admission Verified + No Internet Egress!)
                                      v
                          [Production K8s GPU Serving Pods]
```

*Secure AI model lifecycle: production GPU pods only load signed, scanned, SHA-verified artifacts from your private registry.*

## 5. Worked Numerical Examples (Theoretical Estimates)

> *Note: All calculations below are **theoretical estimates** derived from published hardware/model formulas, not measured hardware benchmarks.*

### Example: Blast Radius of One Unverified Model Download

Suppose a developer runs `vllm serve community/cool-70b-int4 --trust-remote-code` in a Kubernetes namespace with a broad Cloud IAM Workload Identity role. The repo's `modeling_custom.py` runs `os.system(...)` on startup, reads the GCP metadata token (`169.254.169.254`), and exfiltrates your private vector DB bucket in 2 seconds! Blocking `trust_remote_code`, enforcing Safetensors, denying pod internet egress, and giving serving pods **read-only IAM to only the model bucket** reduces blast radius to near zero.

## 6. Technology & Pattern Comparison

| Artifact Risk | Weak Practice | Production Security Control |
| --- | --- | --- |
| Model Weight Format | Raw PyTorch `.bin` / `.pt` (pickle) | Allowlist **Safetensors** (or verified GGUF); run `ModelScan` |
| Custom Model Code | `--trust-remote-code` from internet | Forbidden in prod; vendor & security-review exact commit |
| Version Pinning | `main` branch / `:latest` tag | Pin exact commit SHA + SHA-256 file manifest + `@sha256:` image |
| License Compliance | Assume 'on Hugging Face = free' | Automated license allowlist gate (Apache-2.0, MIT, approved custom) |
| Runtime Network | GPU pods pull directly from internet | Private GCS/S3/OCI mirror + default-deny egress NetworkPolicy |

## 7. Decision Guide & Trade-Offs

### When to choose what
- Enforce **Safetensors-only + no `trust_remote_code` + private registry mirror** from Day 1 — it takes 1 day to set up and eliminates the #1 model-loading RCE vector.
- Require **Cosign signature verification** in Kubernetes admission control (Kyverno/Gatekeeper) for all production inference containers and OCI modelcars.

### Key trade-offs & limitations
- Quarantining and scanning every new model adds 30–60 minutes before developers can test a newly released open-weight model in production — solve this by providing an isolated, zero-secrets sandbox cluster for rapid exploration while keeping production strictly gated.

## 8. Practical Code Example (stdlib Python)

### AI Model Supply-Chain Promotion Gate (stdlib Python)

A zero-dependency CI gate that validates model format, blocks `trust_remote_code`, checks license allowlist, and verifies SHA-256 integrity before promoting a model to production.

```python
import hashlib

ALLOWED_EXTS = (".safetensors", ".json", ".txt", ".model")
ALLOWED_LICENSES = {"apache-2.0", "mit", "llama3.1-approved"}

def verify_model_artifact(manifest: dict, raw_bytes: bytes) -> list[str]:
    """Enforce AI supply-chain policy before promoting weights to prod registry."""
    errors = []
    if manifest.get("trust_remote_code", False):
        errors.append("BLOCK: trust_remote_code=True is forbidden in production")
    if manifest.get("license", "").lower() not in ALLOWED_LICENSES:
        errors.append(f"BLOCK: unapproved license {manifest.get('license')!r}")
    for fname in manifest.get("files", []):
        if fname.endswith((".bin", ".pt", ".pkl", ".ckpt")):
            errors.append(f"BLOCK: unsafe pickle format detected: {fname}")
        elif not fname.endswith(ALLOWED_EXTS):
            errors.append(f"BLOCK: unexpected file extension: {fname}")
    actual_sha = hashlib.sha256(raw_bytes).hexdigest()
    if actual_sha != manifest.get("expected_sha256"):
        errors.append("BLOCK: SHA-256 integrity mismatch (possible tampering!)")
    return errors

if __name__ == "__main__":
    sample_weights = b"fake-safetensors-header-and-weights"
    good_sha = hashlib.sha256(sample_weights).hexdigest()
    bad_manifest = {"license": "cc-by-nc-4.0", "trust_remote_code": True,
                    "files": ["model.bin", "config.json"], "expected_sha256": "0000"}
    print("Bad artifact:", verify_model_artifact(bad_manifest, sample_weights))
    good_manifest = {"license": "apache-2.0", "trust_remote_code": False,
                     "files": ["model.safetensors", "config.json"], "expected_sha256": good_sha}
    print("Good artifact:", verify_model_artifact(good_manifest, sample_weights) or "APPROVED FOR PROD")
```

**Why this matters:** Running this policy gate in CI ensures no pickle file, unapproved license, `trust_remote_code` flag, or tampered weight file can ever reach your production model bucket.

## 9. Hands-On Exercises

1. Extend `verify_model_artifact` to also verify that the model passed your golden red-team/quality evaluation (`eval_passed: True`) and has a valid `signed_by` Cosign identity.
2. Write a 1-page Model Promotion SOP for Project Bastion covering how a new open-weight model moves from public release to production GKE.

## 10. Troubleshooting Scenarios

| Symptom | Likely Root Cause | Concrete Fix |
| --- | --- | --- |
| Legitimate new model architecture fails because it needs custom Python modeling code | Not yet merged into upstream `transformers`/`vLLM` | Wait for official upstream `vLLM` release OR have Security review the exact commit SHA, vendor it into a signed internal image, and keep `trust_remote_code=False` in runtime config |

## 11. Security & Multi-Tenancy Considerations

- Treat **LoRA adapters, embedding models, rerankers, and tokenizer configs** with the exact same supply-chain rigor as base 70B LLMs — a poisoned tokenizer chat template can silently inject system prompts!

## 12. Production Operational Considerations

- Maintain an **AI-BOM** (Model Name, Revision SHA, Quantization Method, License, Eval Score, Owner, Expiry Date) so you can revoke and roll back a compromised model across all clusters in < 10 minutes via ArgoCD.

## 13. Measurable Acceptance Criteria

- [ ] Can explain why `.bin`/`.pt` pickle files and `trust_remote_code=True` are Remote Code Execution (RCE) risks.
- [ ] Can design an air-gapped model promotion pipeline with SHA-256 verification, Cosign signing, license checks, and Kubernetes admission gates.

## 14. Recall Quiz (with Answers)

**Q1. Why are PyTorch `.bin` / `.pt` checkpoints dangerous compared to `.safetensors`?**

<details><summary>Show answer</summary>

`.bin`/`.pt` files use Python `pickle`, which can execute arbitrary malicious OS commands during deserialization (`torch.load`); `.safetensors` stores only raw tensor data and headers with zero code execution.

</details>

**Q2. Why is cryptographic signing (Cosign/SHA-256) necessary but NOT sufficient to prove a model is safe?**

<details><summary>Show answer</summary>

Signing proves the file wasn't tampered with in transit, but cannot detect a behavioral backdoor baked into the weights during upstream training — so you must pair provenance/signing with behavioral red-team and golden evaluations.

</details>

## 15. Principal Engineer Interview & Architecture-Review Questions

**1. Your company wants to self-host a brand-new open-weight 70B model released yesterday. Design the security review and promotion pipeline before it serves customer traffic.**
- *Strong Principal-level answer:* 1) Verify license compatibility with Legal; 2) pull exact commit SHA into an isolated quarantine runner; 3) enforce Safetensors-only + `ModelScan` + no `trust_remote_code`; 4) run automated quality + safety/red-team evals; 5) generate SHA-256 manifest + AI-BOM + Cosign signature; 6) mirror to private regional GCS/OCI registry; 7) deploy via GitOps/ArgoCD with Kyverno signature gate and default-deny internet egress.

## 16. References & Further Reading

- [OWASP LLM03: Supply Chain Vulnerabilities](https://genai.owasp.org/llmrisk/llm03-supply-chain/) — Taxonomy of AI model, dataset, and plugin supply-chain risks.
- [Hugging Face Safetensors Documentation](https://huggingface.co/docs/safetensors/index) — Zero-copy, code-execution-free tensor storage format.
- [Sigstore Cosign & SLSA Framework](https://slsa.dev/) — Cryptographic signing and supply-chain provenance levels.

---

## Navigation

[← INFRA-013](INFRA-013.md) · [Specialization Index](../tracks/advanced-ai-infrastructure.md) · [Calculator Hub](../calculators/index.html) · [Visual HTML](html/INFRA-014.html) · [INFRA-015 →](INFRA-015.md)
