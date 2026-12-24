# Publishing Progress Tracker

> **Note:** Publication progress is tracked here independently of personal study progress (`progress.json` and the original 29-week study dates remain untouched).

- **Publishing window:** Dec 22, 2026 – Jan 6, 2027 (15 calendar days)
- **Last updated:** 2026-12-24 (IST)
- **Remaining time until deadline:** 13 calendar days (Dec 25, 2026 – Jan 6, 2027)
- **Schedule status:** **Far ahead of schedule** — Days 1–100, all 15 INFRA modules, all 11 calculators, the Interactive Dashboard, and the full 3-path landing page are complete and verified! Only **Days 101–203 (103 original lessons)** remain.

---

## Current Status Summary

| Deliverable | Completed | Target | Status |
|---|---:|---:|---|
| Original Markdown lessons (`lessons/day-NNN.md`) | 100 | 203 | In progress (103 remaining: Days 101–203) |
| Original HTML lessons (`html/day-NNN.html`) | 100 | 203 | In progress (103 remaining: Days 101–203) |
| Supplemental Markdown lessons (`supplements/INFRA-001..015.md`) | 15 | 15 | **Complete** (`INFRA-001`–`INFRA-015` live) |
| Supplemental HTML lessons (`supplements/html/INFRA-001..015.html`) | 15 | 15 | **Complete** (`INFRA-001`–`INFRA-015` live) |
| Personalized 8-week accelerated track (`tracks/personalized-ai-platform-architect.md`) | 1 | 1 | **Complete & cross-linked** (Days 1–100, all 15 INFRA, all 11 Calculators, Dashboard) |
| Advanced AI Infrastructure track index (`tracks/advanced-ai-infrastructure.md`) | 1 | 1 | **Complete** (all 15 INFRA modules & 11 calculators linked) |
| Interactive learning dashboard (`tracks/personalized-learning-dashboard.html`) | 1 | 1 | **Complete & verified** (localStorage, JSON export/import, confirmed reset, streak, time, notes, quiz scores) |
| Interactive educational calculators (`calculators/`) | 11 | 11 | **Complete & verified** (Calculators 1–11 + `calculators/index.html`) |
| 3-path landing page & navigation (`README.md`, `index.html`) | 1 | 1 | **Complete** (all 3 learning paths + plain-English selector guide) |

---

## Latest Completed Sprint & Next Resume Point

- **Latest completed sprint (Dec 24, 2026):**
  - Published **Original Lessons Days 84–100** (17 lessons, MD + HTML): Week 12 ship, full Week 13 Retrieval & RAG Patterns + lab + security lens, full Week 14 Stateful Agents & LangGraph + Lethal Trifecta + lab, Week 15 Agent Memory Concepts I, and Day 100 Architecture Track on API Design (REST, gRPC, Async, SSE, Versioning).
  - Published **INFRA-005 through INFRA-015** (11 modules, MD + HTML), completing all **15 Advanced AI Infrastructure modules**.
  - Published **Calculators 4–11** + updated **Calculator Hub** (`calculators/index.html`), completing all **11 interactive calculators** with inline empty/clamp validation feedback.
  - Published **Interactive Learning Dashboard** (`tracks/personalized-learning-dashboard.html`).
  - Upgraded **3-Path Landing Page** (`index.html` and `README.md`) and cross-links across tracks and supplements (0 broken links).
- **Next scheduled batch (Resume cleanly from Day 101):**
  - **Days 101–110** (10 original lessons, MD + HTML) — continuing ~10 lessons/day across the remaining 11–12 days to finish Day 203 comfortably before Jan 6, 2027.
  - *Note for future `json_to_md.py --publish` runs:* Re-apply or preserve the 3-path top navigation block in `index.html` and `README.md` after regenerating lesson lists.

---

## Remaining Original Lessons Schedule (Days 101–203)

| Planned Batch | Target Date | Original Lessons | Status |
|---|---|---|---|
| Completed (Batches 1–3 + Sprint) | 2026-12-22 – 2026-12-24 | Days 53–100 + All 15 INFRA + All 11 Calcs + Dashboard + 3-Path Landing Page | **Completed & verified** |
| Next Batch A | 2026-12-25 | Days 101–110 (10 lessons) | Pending |
| Next Batch B | 2026-12-26 | Days 111–120 (10 lessons) | Pending |
| Next Batch C | 2026-12-27 | Days 121–130 (10 lessons) | Pending |
| Next Batch D | 2026-12-28 | Days 131–140 (10 lessons) | Pending |
| Next Batch E | 2026-12-29 | Days 141–150 (10 lessons) | Pending |
| Next Batch F | 2026-12-30 | Days 151–160 (10 lessons) | Pending |
| Next Batch G | 2026-12-31 | Days 161–170 (10 lessons) | Pending |
| Next Batch H | 2027-01-01 | Days 171–180 (10 lessons) | Pending |
| Next Batch I | 2027-01-02 | Days 181–190 (10 lessons) | Pending |
| Next Batch J | 2027-01-03 | Days 191–203 (13 lessons) + Final End-to-End QA Audit | Pending |

---

## Known Limitations

- All memory, VRAM, throughput, capacity, and FinOps calculator outputs and worked numerical examples are explicitly labeled as **theoretical estimates**, not measured hardware benchmarks.
- References in tracks to unpublished Days 101–203 remain inline code (not hyperlinks) so broken-link count stays strictly at **0**; they will upgrade to live relative links as Days 101–203 publish.
- Calculators 1–3 (published in Batch 3) silently reset/clamp empty or out-of-range inputs; Calculators 4–11 display explicit inline feedback notices when a field is cleared or clamped.
