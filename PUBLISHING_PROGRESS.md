# Publishing Progress Tracker

> **Note:** Publication progress is tracked here independently of personal study progress (`progress.json` and the original 29-week study dates remain untouched).

- **Publishing window:** Dec 22, 2026 – Jan 6, 2027 (15 calendar days)
- **Last updated:** 2026-12-28 (IST)
- **Remaining time until deadline:** 9 calendar days (Dec 29, 2026 – Jan 6, 2027)
- **Schedule status:** **Far ahead of schedule** — Days 1–140, all 15 INFRA modules, all 11 calculators, the Interactive Dashboard, and the full 3-path landing page are complete and verified! Only **Days 141–203 (63 original lessons)** remain (~7.0 lessons/day needed; planned at 10/day to finish Jan 3, 2027 — 3 days early).

---

## Current Status Summary

| Deliverable | Completed | Target | Status |
|---|---:|---:|---|
| Original Markdown lessons (`lessons/day-NNN.md`) | 140 | 203 | In progress (63 remaining: Days 141–203) |
| Original HTML lessons (`html/day-NNN.html`) | 140 | 203 | In progress (63 remaining: Days 141–203) |
| Supplemental Markdown lessons (`supplements/INFRA-001..015.md`) | 15 | 15 | **Complete** (`INFRA-001`–`INFRA-015` live) |
| Supplemental HTML lessons (`supplements/html/INFRA-001..015.html`) | 15 | 15 | **Complete** (`INFRA-001`–`INFRA-015` live) |
| Personalized 8-week accelerated track (`tracks/personalized-ai-platform-architect.md`) | 1 | 1 | **Complete & cross-linked** (Days 1–140, all 15 INFRA, all 11 Calculators, Dashboard) |
| Advanced AI Infrastructure track index (`tracks/advanced-ai-infrastructure.md`) | 1 | 1 | **Complete** (all 15 INFRA modules & 11 calculators linked) |
| Interactive learning dashboard (`tracks/personalized-learning-dashboard.html`) | 1 | 1 | **Complete & verified** (localStorage, JSON export/import, confirmed reset, streak, time, notes, quiz scores) |
| Interactive educational calculators (`calculators/`) | 11 | 11 | **Complete & verified** (Calculators 1–11 + `calculators/index.html`) |
| 3-path landing page & navigation (`README.md`, `index.html`) | 1 | 1 | **Complete** (all 3 learning paths + Days 1–140 index) |

---

## Latest Completed Batch & Next Resume Point

- **Latest completed batch — Next Batch D (Dec 28, 2026):**
  - Published **Original Lessons Days 131–140** (10 lessons, MD + HTML), bringing the total to **140/203**:
    - **Week 19 observability security review, Milestone M5 build & ship (Days 131–133):** Telemetry privacy, retention and tenant access; end-to-end evaluation, tracing and cost pipeline; M5 acceptance evidence, cost reconciliation and ADR-006/ADR-007.
    - **Week 20 threat landscape and gateway design (Days 134–136):** OWASP LLM Top 10 2025, OWASP Agentic Top 10 2026, MITRE ATLAS, LLM gateway design kata, NIST AI 100-2e2025 and data-flow threat modelling.
    - **Week 20 review, lab & ship (Days 137–140):** Threat-model scaffolding, comparison of risk reports, end-to-end Bastion threat model and ongoing review process.
  - Updated `index.html` and `README.md` while preserving the full **3-path landing page & navigation**.
  - Upgraded the remaining Week 7 references (Days 131–133) in `tracks/personalized-ai-platform-architect.md` to live relative links. Week 7 (Days 113–133) is now fully linked; references to unpublished Days 141–203 remain inline code. No other track referenced Days 131–140.
  - **Validation results (Dec 28, 2026):**
    - Lesson completeness: **140/140** MD and **140/140** HTML lessons present and non-empty; **Days 1–130 100% untouched**, including byte-identical Days 1–52 (`git diff` verified); `progress.json` untouched.
    - Runnable code verification: **10/10** Python reference scripts inside Days 131–140 executed with exit code `0`; HTML copies match the Markdown code.
    - Privacy scan (`privacy.py`): **0 violations** across the entire repository.
    - Internal relative link check: **0 broken links** across **1,645** internal relative links in Markdown and HTML files.
    - HTML structural & Playwright render check (`validate_repo.py --render-days 131..140`): **10/10 PASS** across desktop light (1280×900) and mobile dark (390×844) with **0 errors**; additional checks confirmed working checklists and flip cards in all 20 views.
- **Next resume point:** **Next Batch E (2026-12-29): Days 141–150** (10 lessons, MD + HTML: Week 21 jailbreaks, prompt injection, guardrails, lab & ship; Week 22 red-team tooling and harness kickoff).
- **Blockers / recovery actions:** None. If a later batch is interrupted, resume from the first unpublished day recorded here and rerun validation before pushing.

---

## Remaining Original Lessons Schedule (Days 141–203)

| Planned Batch | Target Date | Original Lessons | Status |
|---|---|---|---|
| Completed (Batches 1–3 + Sprint) | 2026-12-22 – 2026-12-24 | Days 53–100 + All 15 INFRA + All 11 Calcs + Dashboard + 3-Path Landing Page | **Completed & verified** |
| Next Batch A | 2026-12-25 | Days 101–110 (10 lessons) | **Completed & verified** |
| Next Batch B | 2026-12-26 | Days 111–120 (10 lessons) | **Completed & verified** |
| Next Batch C | 2026-12-27 | Days 121–130 (10 lessons) | **Completed & verified** |
| Next Batch D | 2026-12-28 | Days 131–140 (10 lessons) | **Completed & verified** |
| Next Batch E | 2026-12-29 | Days 141–150 (10 lessons) | Pending |
| Next Batch F | 2026-12-30 | Days 151–160 (10 lessons) | Pending |
| Next Batch G | 2026-12-31 | Days 161–170 (10 lessons) | Pending |
| Next Batch H | 2027-01-01 | Days 171–180 (10 lessons) | Pending |
| Next Batch I | 2027-01-02 | Days 181–190 (10 lessons) | Pending |
| Next Batch J | 2027-01-03 | Days 191–203 (13 lessons) + Final End-to-End QA Audit | Pending |

---

## Known Limitations

- All memory, VRAM, throughput, capacity, FinOps, eval cost, and blast-radius numerical examples are explicitly labeled as **theoretical calculations/estimates** or **synthetic simulations**, not measured hardware benchmarks.
- Local Python harnesses for gVisor/Firecracker sandboxing (Day 111) and judge manipulation/calibration (Days 117–118) validate deterministic policy contracts and statistical math locally; actual kernel/microVM isolation requires a Linux host with `runsc` or KVM, and live judge calibration requires running against real model APIs/endpoints.
- References in tracks to unpublished Days 141–203 remain inline code (not hyperlinks) so broken-link count stays strictly at **0**; they will upgrade to live relative links as Days 141–203 publish.
- Calculators 1–3 (published in Batch 3) silently reset/clamp empty or out-of-range inputs; Calculators 4–11 display explicit inline feedback notices when a field is cleared or clamped.
- Local Python harnesses for Days 123–126 and 127–130 use synthetic data to verify evaluation, redaction and cost-accounting logic; live Inspect model evaluations and the full OpenTelemetry Collector, Langfuse/Phoenix and Prometheus/Grafana deployment were not run. OpenTelemetry GenAI semantic conventions are still in Development and should be pinned.
- Days 131–140 use offline synthetic Python exercises; the integrated M5 observability deployment and live billing reconciliation remain learner exercises. Day 133 suggests subjects for ADR-006 and ADR-007 because the original milestone specification does not name them.
- Threat-catalog mappings in Days 134–140 are illustrative and use OWASP LLM 2025, OWASP Agentic 2026 and MITRE ATLAS 2026.12; recheck identifiers when updating catalogs.
- Day 130 retains its original plain-text reference to Day 131, consistent with preserving previously published lessons; Day 131 is available through the lesson indexes.
- The personalized track still contains older inline-code references to some already published lessons (Days 84–91); these were left unchanged in Batch D and can be upgraded separately.
