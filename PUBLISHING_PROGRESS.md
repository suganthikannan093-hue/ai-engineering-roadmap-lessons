# Publishing Progress Tracker

> **Note:** Publication progress is tracked here independently of personal study progress (`progress.json` and the original 29-week study dates remain untouched).

- **Publishing window:** Dec 22, 2026 – Jan 6, 2027 (15 calendar days)
- **Last updated:** 2026-12-23 (IST)
- **Remaining time until deadline:** 14 calendar days (Dec 24, 2026 – Jan 6, 2027; 13 scheduled batches remaining)
- **Schedule status:** **On track** (Publishing Day 2 / Batch 2 completed and verified)

---

## Current Status Summary

| Deliverable | Completed | Target | Status |
|---|---:|---:|---|
| Original Markdown lessons (`lessons/day-NNN.md`) | 73 | 203 | In progress (130 remaining) |
| Original HTML lessons (`html/day-NNN.html`) | 73 | 203 | In progress (130 remaining) |
| Supplemental Markdown lessons (`supplements/INFRA-001..015.md`) | 2 | 15 | In progress (`INFRA-001`–`INFRA-002` published; 13 remaining) |
| Supplemental HTML lessons (`supplements/html/INFRA-001..015.html`) | 2 | 15 | In progress (`INFRA-001`–`INFRA-002` published; 13 remaining) |
| Personalized 8-week accelerated track (`tracks/personalized-ai-platform-architect.md`) | 1 | 1 | **Published (Weeks 1–8)** — upcoming lesson links upgrade automatically as Batches 3–13 land |
| Advanced AI Infrastructure track index (`tracks/advanced-ai-infrastructure.md`) | 0 | 1 | Scheduled (Batch 3) |
| Interactive learning dashboard (`tracks/personalized-learning-dashboard.html`) | 0 | 1 | Scheduled (Batch 4–5) |
| Interactive educational calculators (`calculators/`) | 0 | 11 | Scheduled (Batches 3–11) |
| 3-path landing page & navigation (`README.md`, `index.html`) | Baseline active | 3-path nav | Baseline updated through Day 73; full 3-path nav upgrade scheduled once specialization index & dashboard land |

---

## Latest Completed Batch & Next Batch

- **Latest completed publishing batch:** **Batch 2 (Publishing Day 2 — Dec 23, 2026)** — Original Lessons **Days 64–73** (Week 10 buffer, architect soft skills, Microsoft 100-product red-teaming synthesis, hosted-vs-self-hosted break-even lab, Week 11 holiday rest days, and C4 model overview) + **Personalized 8-Week Accelerated Track** (`tracks/personalized-ai-platform-architect.md`) + **`INFRA-001` (GPU Hardware Architecture)** and **`INFRA-002` (GPU Software Stack)** in both Markdown and visual HTML.
- **Next publishing batch:** **Batch 3 (Publishing Day 3 — Dec 24, 2026)** — Original Lessons **Days 74–83** + `tracks/advanced-ai-infrastructure.md` + `INFRA-003`–`INFRA-004` (MD + HTML) + Calculators 1–3 (Model Weight Memory, KV Cache Memory, Total GPU VRAM Sizing).

---

## 15-Day Accelerated Publishing Schedule (Dec 22, 2026 – Jan 6, 2027)

| Batch | Target Date | Original Lessons | Parallel Specialization / Track / Tooling Deliverables | Status |
|---:|---|---|---|---|
| 1 | 2026-12-22 | Days 53–63 (11 lessons) | Repo audit, automated validator (`validate_repo.py`), initialize `PUBLISHING_PROGRESS.md` | **Completed & verified** |
| 2 | 2026-12-23 | Days 64–73 (10 lessons) | `tracks/personalized-ai-platform-architect.md` (Weeks 1–8) + `INFRA-001`–`INFRA-002` (MD + HTML) | **Completed & verified** |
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

## Validation Status (Post-Batch 2)

- **Completeness & numbering:** PASS — Days 1–73 contiguous in both `lessons/` and `html/` (73 MD, 73 HTML, 0 missing, 0 duplicates); `tracks/personalized-ai-platform-architect.md` complete (Weeks 1–8); `INFRA-001` and `INFRA-002` published in both `supplements/` and `supplements/html/`.
- **Protected baseline (Days 1–52):** PASS — Zero unintended modifications to Days 1–52 verified via `git diff 790f5a2`.
- **Privacy scan:** PASS — Zero findings across all Markdown and HTML files (including new track and supplemental modules).
- **Broken links:** **0 broken relative links** across all Markdown and HTML files.
- **HTML & Playwright render verification:** PASS — All 10 new original lessons (Days 64–73) and both supplemental HTML modules (`INFRA-001.html`, `INFRA-002.html`) verified in headless Chrome on desktop light (1280×900) and mobile dark (390×844) with zero console/page errors and zero mobile horizontal overflow.
- **Python syntax checks:** PASS — All 8 Python stdlib code examples across Days 64–73 and `INFRA-001`–`INFRA-002` passed AST parsing.

---

## Known Issues, Limitations, Blockers & Recovery Actions

- **Known limitations:**
  - Roofline throughput and hosted-vs-self-hosted break-even figures in Day 69 and `INFRA-001` are explicitly labeled as **theoretical estimates** derived from published vendor specs/assumptions, not measured hardware benchmarks.
  - References in `tracks/personalized-ai-platform-architect.md` to not-yet-published lessons (Days 74–203) and upcoming supplements (`INFRA-003`–`INFRA-015`) are formatted as inline code rather than hyperlinks to preserve 0 broken links; they will be upgraded to clickable relative links as Batches 3–13 are published.
  - Top-level 3-path navigation in `README.md` / `index.html` will be upgraded once `tracks/advanced-ai-infrastructure.md` and the interactive dashboard land in Batches 3–4 (and finalized in Batch 12).
- **Blockers:** None.
- **Recovery actions taken in Batch 2:**
  - Initial `validate_repo.py` run flagged rest days (Days 68, 71, 73) for missing the `Recall quiz` HTML section and short Markdown size on Day 73. Added optional light reflection recall cards (preserving 0m mandatory study time and original rest-day study dates) and re-verified with 0 errors.
