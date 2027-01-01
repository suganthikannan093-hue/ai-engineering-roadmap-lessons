# Publishing Progress Tracker

> **Note:** Publication progress is tracked here independently of personal study progress (`progress.json` and the original 29-week study dates remain untouched).

- **Publishing window:** Dec 22, 2026 – Jan 6, 2027 (15 calendar days)
- **Last updated:** 2027-01-01 (IST)
- **Remaining time until deadline:** 5 calendar days (Jan 2 – Jan 6, 2027)
- **Schedule status:** **On track, ahead of the deadline** — Days 1–180, all 15 INFRA modules, all 11 calculators, the Interactive Dashboard, and the full 3-path landing page are complete and verified. Only **Days 181–203 (23 original lessons)** remain (4.6 lessons/day over the remaining 5 days; planned to finish Jan 3, 2027 — 3 days early).

---

## Current Status Summary

| Deliverable | Completed | Target | Status |
|---|---:|---:|---|
| Original Markdown lessons (`lessons/day-NNN.md`) | 180 | 203 | In progress (23 remaining: Days 181–203) |
| Original HTML lessons (`html/day-NNN.html`) | 180 | 203 | In progress (23 remaining: Days 181–203) |
| Supplemental Markdown lessons (`supplements/INFRA-001..015.md`) | 15 | 15 | **Complete** (`INFRA-001`–`INFRA-015` live) |
| Supplemental HTML lessons (`supplements/html/INFRA-001..015.html`) | 15 | 15 | **Complete** (`INFRA-001`–`INFRA-015` live) |
| Personalized 8-week accelerated track (`tracks/personalized-ai-platform-architect.md`) | 1 | 1 | **Complete & cross-linked** (Days 1–180, all 15 INFRA, all 11 Calculators, Dashboard) |
| Advanced AI Infrastructure track index (`tracks/advanced-ai-infrastructure.md`) | 1 | 1 | **Complete** (all 15 INFRA modules & 11 calculators linked) |
| Interactive learning dashboard (`tracks/personalized-learning-dashboard.html`) | 1 | 1 | **Complete & verified** (localStorage, JSON export/import, confirmed reset, streak, time, notes, quiz scores) |
| Interactive educational calculators (`calculators/`) | 11 | 11 | **Complete & verified** (Calculators 1–11 + `calculators/index.html`) |
| 3-path landing page & navigation (`README.md`, `index.html`) | 1 | 1 | **Complete** (all 3 learning paths + Days 1–180 index) |

---

## Latest Completed Batch & Next Resume Point

- **Latest completed batch — Next Batch H (2027-01-01):**
  - Published **Original Lessons Days 171–180** (10 lessons, MD + HTML), bringing the total to **180/203**:
    - **Week 25 (Days 171–175):** Error budgets, FinOps and cost attribution; Milestone M7 preparation, software supply-chain security, implementation, release verification, ADR-009 and ADR-010.
    - **Week 26 (Days 176–180):** Model selection and routing; executive communication; total cost of ownership, durable decision records and reference architectures; design-document preparation and third-party security review.
  - Commits: `b686675` (Days 171–175), `320a0aa` (Days 176–180), `24ada1e` (indexes and track links).
  - Updated `index.html` and `README.md` while preserving the full **3-path landing page & navigation**.
  - Upgraded 2 lines of inline-code references to Days 171–175 in `tracks/personalized-ai-platform-architect.md` to live relative links. The track contains no additional inline-code references to Days 176–180. Any references to unpublished Days 181–203 remain inline code.
  - **Validation results (Jan 1, 2027):**
    - Lesson completeness: **180/180** MD and **180/180** HTML lessons present and non-empty; **Days 1–170 100% untouched**, including byte-identical Days 1–52 (`git diff` verified); original roadmap and `progress.json` untouched.
    - Runnable code verification: **10/10** Python reference scripts inside Days 171–180 executed with exit code `0`; HTML copies match the Markdown code.
    - Privacy scan (`privacy.py`): **0 violations** across **410** repository files.
    - Internal relative link check: **0 broken links** across **2,403** internal relative links in Markdown and HTML files.
    - HTML structural & Playwright render check (`validate_repo.py --render-days 171..180`): **10/10 PASS** across desktop light (1280×900) and mobile dark (390×844) with **0 errors**; additional checks confirmed working checklists and flip cards in all 20 views.
    - GitHub Pages: Days 171 and 180 HTML pages returned HTTP 200, and their content matched the published files.
- **Next resume point:** **Next Batch I (2027-01-02): Days 181–190** (10 lessons, MD + HTML).
- **Blockers / recovery actions:** None. If a later batch is interrupted, resume from the first unpublished day recorded here and rerun validation before pushing. If a push fails, fetch and inspect `origin/main`, integrate remote changes without rewriting history, rerun validation and push normally. If GitHub Pages deployment is delayed, recheck the affected pages after deployment.

## Remaining Original Lessons Schedule (Days 181–203)

| Planned Batch | Target Date | Original Lessons | Status |
|---|---|---|---|
| Completed (Batches 1–3 + Sprint) | 2026-12-22 – 2026-12-24 | Days 53–100 + All 15 INFRA + All 11 Calcs + Dashboard + 3-Path Landing Page | **Completed & verified** |
| Next Batch A | 2026-12-25 | Days 101–110 (10 lessons) | **Completed & verified** |
| Next Batch B | 2026-12-26 | Days 111–120 (10 lessons) | **Completed & verified** |
| Next Batch C | 2026-12-27 | Days 121–130 (10 lessons) | **Completed & verified** |
| Next Batch D | 2026-12-28 | Days 131–140 (10 lessons) | **Completed & verified** |
| Next Batch E | 2026-12-29 | Days 141–150 (10 lessons) | **Completed & verified** |
| Next Batch F | 2026-12-30 | Days 151–160 (10 lessons) | **Completed & verified** |
| Next Batch G | 2026-12-31 | Days 161–170 (10 lessons) | **Completed & verified** |
| Next Batch H | 2027-01-01 | Days 171–180 (10 lessons) | **Completed & verified** |
| Next Batch I | 2027-01-02 | Days 181–190 (10 lessons) | Pending |
| Next Batch J | 2027-01-03 | Days 191–203 (13 lessons) + Final End-to-End QA Audit | Pending |

---

## Known Limitations

- All memory, VRAM, throughput, capacity, FinOps, eval cost, and blast-radius numerical examples are explicitly labeled as **theoretical calculations/estimates** or **synthetic simulations**, not measured hardware benchmarks.
- Local Python harnesses for gVisor/Firecracker sandboxing (Day 111) and judge manipulation/calibration (Days 117–118) validate deterministic policy contracts and statistical math locally; actual kernel/microVM isolation requires a Linux host with `runsc` or KVM, and live judge calibration requires running against real model APIs/endpoints.
- Any references in tracks to unpublished Days 181–203 remain inline code (not hyperlinks) so broken-link count stays strictly at **0**; they will upgrade to live relative links as Days 181–203 publish.
- Calculators 1–3 (published in Batch 3) silently reset/clamp empty or out-of-range inputs; Calculators 4–11 display explicit inline feedback notices when a field is cleared or clamped.
- Local Python harnesses for Days 123–126 and 127–130 use synthetic data to verify evaluation, redaction and cost-accounting logic; live Inspect model evaluations and the full OpenTelemetry Collector, Langfuse/Phoenix and Prometheus/Grafana deployment were not run. OpenTelemetry GenAI semantic conventions are still in Development and should be pinned.
- Days 131–140 use offline synthetic Python exercises; the integrated M5 observability deployment and live billing reconciliation remain learner exercises. Day 133 suggests subjects for ADR-006 and ADR-007 because the original milestone specification does not name them.
- Threat-catalog mappings in Days 134–140 are illustrative and use OWASP LLM 2025, OWASP Agentic 2026 and MITRE ATLAS 2026.12; recheck identifiers when updating catalogs.
- Day 130 retains its original plain-text reference to Day 131, consistent with preserving previously published lessons; Day 131 is available through the lesson indexes.
- Fixed on Dec 31, 2026: the personalized track now links directly to the published lessons for Days 84–91.
- Days 141–150 use offline synthetic Python exercises. Live model evaluations, PyRIT, garak, promptfoo and production rollout or incident-response exercises remain learner exercises.
- Days 141–150 retain OWASP LLM 2025 mappings for continuity with the original roadmap and note the OWASP LLM 2026 edition where relevant. Identifier meanings differ between editions.
- Day 140 retains its original plain-text reference to Day 141, consistent with preserving previously published lessons; Day 141 is available through the lesson indexes.
- Days 151–160 use offline synthetic Python exercises. The full M6 integration with PyRIT, garak and promptfoo, and the integrated LiteLLM deployment with hosted and M3 self-hosted models, remain learner exercises.
- LiteLLM, Portkey, Kong and Envoy-based gateway capabilities and licensing vary by version and edition; verify them against pinned versions. Current Envoy AI Gateway documentation uses the name Agent Router.
- Day 150 retains its original plain-text reference to Day 151, consistent with preserving previously published lessons; Day 151 is available through the lesson indexes.
- Days 161–170 use offline synthetic Python exercises. The integrated Temporal, PostgreSQL row-level security, External Secrets Operator and Redis deployment remain learner exercises.
- Day 160 retains its original plain-text reference to Day 161, consistent with preserving previously published lessons; Day 161 is available through the lesson indexes.
- The O'Reilly book pages linked from Days 163 and 170 returned HTTP 403 to the automated external-link check; these links are taken from the original roadmap.
- Days 171–180 use offline synthetic Python exercises. The integrated M7 GitOps deployment, admission controls, cloud monitoring, billing reconciliation and rollback remain learner exercises. Day 175 suggests ADR-009 for delivery and reliability and ADR-010 for cost attribution because the original M7 specification does not name their subjects.
- Day 170 retains its original plain-text reference to Day 171, consistent with preserving previously published lessons; Day 171 is available through the lesson indexes.
- The O'Reilly page for Chip Huyen's *AI Engineering*, linked from Days 176, 178 and 179, returned HTTP 403 to the automated external-link check; this link is taken from the original roadmap.
