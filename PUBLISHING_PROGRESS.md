# Publishing Progress Tracker

> **Note:** Publication progress is tracked here independently of personal study progress (`progress.json` and the original 29-week study dates remain untouched).

- **Publishing window:** Dec 22, 2026 – Jan 6, 2027 (15 calendar days)
- **Last updated:** 2026-12-22 (IST)
- **Remaining time until deadline:** 14 calendar days (target completion: Jan 6, 2027)
- **Schedule status:** **On track** (Publishing Day 1 / Batch 1 completed and validated)

---

## Current Status Summary

| Deliverable | Completed | Target | Status |
|---|---:|---:|---|
| Original Markdown lessons (`lessons/day-NNN.md`) | 63 | 203 | In progress (140 remaining) |
| Original HTML lessons (`html/day-NNN.html`) | 63 | 203 | In progress (140 remaining) |
| Supplemental Markdown lessons (`supplements/INFRA-001..015.md`) | 0 | 15 | Scheduled (Batches 2–12) |
| Supplemental HTML lessons (`supplements/html/INFRA-001..015.html`) | 0 | 15 | Scheduled (Batches 2–12) |
| Personalized 8-week accelerated track (`tracks/personalized-ai-platform-architect.md`) | 0 | 1 | Scheduled (Batch 2–3) |
| Advanced AI Infrastructure track index (`tracks/advanced-ai-infrastructure.md`) | 0 | 1 | Scheduled (Batch 3) |
| Interactive learning dashboard (`tracks/personalized-learning-dashboard.html`) | 0 | 1 | Scheduled (Batch 4–5) |
| Interactive educational calculators (`calculators/`) | 0 | 11 | Scheduled (Batches 3–13) |
| 3-path landing page & navigation (`README.md`, `index.html`) | Baseline active | 3-path nav | Baseline updated through Day 63; 3-path upgrade scheduled once tracks/supplements land |

---

## Latest Completed Batch & Next Batch

- **Latest completed publishing batch:** **Batch 1 (Publishing Day 1 — Dec 22, 2026)** — Original Lessons **Days 53–63** (Week 8 completion + Week 9 GPUs on Kubernetes, KServe/Ray, autoscaling, modular monolith, and Milestone M3).
- **Next publishing batch:** **Batch 2 (Publishing Day 2 — Dec 23, 2026)** — Original Lessons **Days 64–73** (Week 10 + start of Week 11) + initial `tracks/personalized-ai-platform-architect.md` & `INFRA-001`–`INFRA-002` supplemental modules.

---

## 15-Day Accelerated Publishing Schedule (Dec 22, 2026 – Jan 6, 2027)

| Batch | Target Date | Original Lessons | Parallel Specialization / Track / Tooling Deliverables | Status |
|---:|---|---|---|---|
| 1 | 2026-12-22 | Days 53–63 (11 lessons) | Repo audit, automated validator (`validate_repo.py`), initialize `PUBLISHING_PROGRESS.md` | **Completed & verified** |
| 2 | 2026-12-23 | Days 64–73 (10 lessons) | `tracks/personalized-ai-platform-architect.md` (Weeks 1–8) + `INFRA-001`–`INFRA-002` (MD + HTML) | Pending |
| 3 | 2026-12-24 | Days 74–83 (10 lessons) | `tracks/advanced-ai-infrastructure.md` + `INFRA-003`–`INFRA-004` + Calculators 1–3 (Weight, KV Cache, Total GPU VRAM) | Pending |
| 4 | 2026-12-25 | Days 84–93 (10 lessons) | `INFRA-005`–`INFRA-006` + Interactive Dashboard v1 (`tracks/personalized-learning-dashboard.html`) | Pending |
| 5 | 2026-12-26 | Days 94–103 (10 lessons) | `INFRA-007` + Calculators 4–5 (Quantization comparison, GPU rental cost) + Dashboard localStorage export/import validation | Pending |
| 6 | 2026-12-27 | Days 104–113 (10 lessons) | `INFRA-008`–`INFRA-009` + Calculator 6 (Hosted API vs Self-Hosted cost) | Pending |
| 7 | 2026-12-28 | Days 114–123 (10 lessons) | `INFRA-010` + Calculator 7 (Cost per million tokens) | Pending |
| 8 | 2026-12-29 | Days 124–133 (10 lessons) | `INFRA-011` + Calculator 8 (Inference throughput) | Pending |
| 9 | 2026-12-30 | Days 134–143 (10 lessons) | `INFRA-012` + Calculator 9 (GPU utilization) | Pending |
| 10 | 2026-12-31 | Days 144–153 (10 lessons) | `INFRA-013` + Calculator 10 (Capacity planning) | Pending |
| 11 | 2027-01-01 | Days 154–163 (10 lessons) | `INFRA-014` + Calculator 11 (SLO and error budgets) | Pending |
| 12 | 2027-01-02 | Days 164–173 (10 lessons) | `INFRA-015` (Production AI platform architecture) + 3-path `README.md` & `index.html` navigation | Pending |
| 13 | 2027-01-03 | Days 174–183 (10 lessons) | Cross-link audit across all 3 paths, calculators, and dashboard | Pending |
| 14 | 2027-01-04 | Days 184–193 (10 lessons) | Full Playwright & link sweep across supplements, calculators, and dashboard | Pending |
| 15 | 2027-01-05 – 2027-01-06 | Days 194–203 (10 lessons) | Final end-to-end QA audit (all 203 lessons + 15 INFRA + 11 calculators + dashboard + 3-path Pages), mark complete | Pending |

---

## Validation Status (Post-Batch 1)

- **Completeness & numbering:** PASS — Days 1–63 contiguous in both `lessons/` and `html/` (63 MD, 63 HTML, 0 missing, 0 duplicates).
- **Protected baseline (Days 1–52):** PASS — Zero unintended modifications to Days 1–52 verified via `git diff 790f5a2`.
- **Privacy scan:** PASS — Zero findings across all Markdown and HTML files.
- **Broken links:** **0 broken relative links** across all Markdown and HTML files.
- **HTML & Playwright render verification:** PASS — All 11 new lessons (Days 53–63) verified in headless Chromium on desktop light (1280×900) and mobile dark (390×844) with zero console/page errors and zero mobile horizontal overflow.
- **Python syntax checks:** PASS — All Python stdlib code examples in Days 53, 55, 56, 58, 60, 62, 63 passed AST parsing.

---

## Known Issues, Limitations, Blockers & Recovery Actions

- **Known limitations:**
  - Hardware-dependent GPU benchmarks (vLLM BF16 vs 4-bit AWQ on L4/A10G) and live Kubernetes cluster timings in Days 53–63 are clearly documented as illustrative/theoretical estimates or prerequisites to execute on user hardware; no fabricated benchmark numbers are included.
  - 3-path landing page (`README.md` / `index.html`) currently exposes the Original 29-week roadmap through Day 63; the Personalized 8-week track and Advanced AI Infrastructure specialization paths will be linked as they are published in Batches 2–12.
- **Blockers:** None.
- **Recovery actions taken in Batch 1:**
  - Playwright mobile dark (390px) check initially detected horizontal overflow on Days 60 and 61 caused by long unbroken inline `<code>` tokens. Fixed by adding `overflow-wrap:anywhere;word-break:break-word` for inline `<code>` in the lesson template (applied to newly rendered pages without touching Days 1–52) and re-verified with 0 errors.
