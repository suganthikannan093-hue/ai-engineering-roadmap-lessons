# Publishing Progress Tracker

> **Note:** Publication progress is tracked here independently of personal study progress (`progress.json` and the original 29-week study dates remain untouched).

- **Publishing window:** Dec 22, 2026 – Jan 6, 2027 (15 calendar days)
- **Last updated:** 2026-12-29 (IST)
- **Remaining time until deadline:** 8 calendar days (Dec 30, 2026 – Jan 6, 2027)
- **Schedule status:** **Far ahead of schedule** — Days 1–150, all 15 INFRA modules, all 11 calculators, the Interactive Dashboard, and the full 3-path landing page are complete and verified! Only **Days 151–203 (53 original lessons)** remain (~6.6 lessons/day needed; planned at 10/day to finish Jan 3, 2027 — 3 days early).

---

## Current Status Summary

| Deliverable | Completed | Target | Status |
|---|---:|---:|---|
| Original Markdown lessons (`lessons/day-NNN.md`) | 150 | 203 | In progress (53 remaining: Days 151–203) |
| Original HTML lessons (`html/day-NNN.html`) | 150 | 203 | In progress (53 remaining: Days 151–203) |
| Supplemental Markdown lessons (`supplements/INFRA-001..015.md`) | 15 | 15 | **Complete** (`INFRA-001`–`INFRA-015` live) |
| Supplemental HTML lessons (`supplements/html/INFRA-001..015.html`) | 15 | 15 | **Complete** (`INFRA-001`–`INFRA-015` live) |
| Personalized 8-week accelerated track (`tracks/personalized-ai-platform-architect.md`) | 1 | 1 | **Complete & cross-linked** (Days 1–150, all 15 INFRA, all 11 Calculators, Dashboard) |
| Advanced AI Infrastructure track index (`tracks/advanced-ai-infrastructure.md`) | 1 | 1 | **Complete** (all 15 INFRA modules & 11 calculators linked) |
| Interactive learning dashboard (`tracks/personalized-learning-dashboard.html`) | 1 | 1 | **Complete & verified** (localStorage, JSON export/import, confirmed reset, streak, time, notes, quiz scores) |
| Interactive educational calculators (`calculators/`) | 11 | 11 | **Complete & verified** (Calculators 1–11 + `calculators/index.html`) |
| 3-path landing page & navigation (`README.md`, `index.html`) | 1 | 1 | **Complete** (all 3 learning paths + Days 1–150 index) |

---

## Latest Completed Batch & Next Resume Point

- **Latest completed batch — Next Batch E (2026-12-29):**
  - Published **Original Lessons Days 141–150** (10 lessons, MD + HTML), bringing the total to **150/203**:
    - **Week 21 jailbreaks, prompt injection and guardrails (Days 141–145):** Attack taxonomy and exfiltration, red-team campaign scheduler design, system prompt leakage, guardrails, lab preparation and bypass notebook.
    - **Week 21 lab & ship (Days 146–147):** Five-family defensive comparison, before/after ASR, release review and rollback.
    - **Week 22 red-team tooling and architecture (Days 148–150):** PyRIT, garak and promptfoo, CI reports, design reviews and RFCs, integration of Phase 5 evaluations and AI incident response.
  - Updated `index.html` and `README.md` while preserving the full **3-path landing page & navigation**.
  - No track contained inline-code references to Days 141–150, so `tracks/*.md` required no changes. References to unpublished Days 151–203 remain inline code.
  - **Validation results (Dec 29, 2026):**
    - Lesson completeness: **150/150** MD and **150/150** HTML lessons present and non-empty; **Days 1–140 100% untouched**, including byte-identical Days 1–52 (`git diff` verified); `progress.json` untouched.
    - Runnable code verification: **10/10** Python reference scripts inside Days 141–150 executed with exit code `0`; HTML copies match the Markdown code.
    - Privacy scan (`privacy.py`): **0 violations** across the entire repository.
    - Internal relative link check: **0 broken links** across **1,821** internal relative links in Markdown and HTML files.
    - HTML structural & Playwright render check (`validate_repo.py --render-days 141..150`): **10/10 PASS** across desktop light (1280×900) and mobile dark (390×844) with **0 errors**; additional checks confirmed working checklists and flip cards in all 20 views.
    - GitHub Pages: Days 141 and 150 HTML pages returned HTTP 200.
- **Next resume point:** **Next Batch F (2026-12-30): Days 151–160** (10 lessons, MD + HTML: Week 22 M6 harness lab, build & ship; Week 23 LLM gateways, stakeholder influence and lab).
- **Blockers / recovery actions:** None. If a later batch is interrupted, resume from the first unpublished day recorded here and rerun validation before pushing.

---

## Remaining Original Lessons Schedule (Days 151–203)

| Planned Batch | Target Date | Original Lessons | Status |
|---|---|---|---|
| Completed (Batches 1–3 + Sprint) | 2026-12-22 – 2026-12-24 | Days 53–100 + All 15 INFRA + All 11 Calcs + Dashboard + 3-Path Landing Page | **Completed & verified** |
| Next Batch A | 2026-12-25 | Days 101–110 (10 lessons) | **Completed & verified** |
| Next Batch B | 2026-12-26 | Days 111–120 (10 lessons) | **Completed & verified** |
| Next Batch C | 2026-12-27 | Days 121–130 (10 lessons) | **Completed & verified** |
| Next Batch D | 2026-12-28 | Days 131–140 (10 lessons) | **Completed & verified** |
| Next Batch E | 2026-12-29 | Days 141–150 (10 lessons) | **Completed & verified** |
| Next Batch F | 2026-12-30 | Days 151–160 (10 lessons) | Pending |
| Next Batch G | 2026-12-31 | Days 161–170 (10 lessons) | Pending |
| Next Batch H | 2027-01-01 | Days 171–180 (10 lessons) | Pending |
| Next Batch I | 2027-01-02 | Days 181–190 (10 lessons) | Pending |
| Next Batch J | 2027-01-03 | Days 191–203 (13 lessons) + Final End-to-End QA Audit | Pending |

---

## Known Limitations

- All memory, VRAM, throughput, capacity, FinOps, eval cost, and blast-radius numerical examples are explicitly labeled as **theoretical calculations/estimates** or **synthetic simulations**, not measured hardware benchmarks.
- Local Python harnesses for gVisor/Firecracker sandboxing (Day 111) and judge manipulation/calibration (Days 117–118) validate deterministic policy contracts and statistical math locally; actual kernel/microVM isolation requires a Linux host with `runsc` or KVM, and live judge calibration requires running against real model APIs/endpoints.
- References in tracks to unpublished Days 151–203 remain inline code (not hyperlinks) so broken-link count stays strictly at **0**; they will upgrade to live relative links as Days 151–203 publish.
- Calculators 1–3 (published in Batch 3) silently reset/clamp empty or out-of-range inputs; Calculators 4–11 display explicit inline feedback notices when a field is cleared or clamped.
- Local Python harnesses for Days 123–126 and 127–130 use synthetic data to verify evaluation, redaction and cost-accounting logic; live Inspect model evaluations and the full OpenTelemetry Collector, Langfuse/Phoenix and Prometheus/Grafana deployment were not run. OpenTelemetry GenAI semantic conventions are still in Development and should be pinned.
- Days 131–140 use offline synthetic Python exercises; the integrated M5 observability deployment and live billing reconciliation remain learner exercises. Day 133 suggests subjects for ADR-006 and ADR-007 because the original milestone specification does not name them.
- Threat-catalog mappings in Days 134–140 are illustrative and use OWASP LLM 2025, OWASP Agentic 2026 and MITRE ATLAS 2026.12; recheck identifiers when updating catalogs.
- Day 130 retains its original plain-text reference to Day 131, consistent with preserving previously published lessons; Day 131 is available through the lesson indexes.
- The personalized track still contains older inline-code references to some already published lessons (Days 84–91); these were left unchanged in Batch D and can be upgraded separately.
- Days 141–150 use offline synthetic Python exercises. Live model evaluations, PyRIT, garak, promptfoo and production rollout or incident-response exercises remain learner exercises.
- Days 141–150 retain OWASP LLM 2025 mappings for continuity with the original roadmap and note the OWASP LLM 2026 edition where relevant. Identifier meanings differ between editions.
- Day 140 retains its original plain-text reference to Day 141, consistent with preserving previously published lessons; Day 141 is available through the lesson indexes.
