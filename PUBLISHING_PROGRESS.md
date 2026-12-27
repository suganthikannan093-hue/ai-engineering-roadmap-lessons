# Publishing Progress Tracker

> **Note:** Publication progress is tracked here independently of personal study progress (`progress.json` and the original 29-week study dates remain untouched).

- **Publishing window:** Dec 22, 2026 – Jan 6, 2027 (15 calendar days)
- **Last updated:** 2026-12-27 (IST)
- **Remaining time until deadline:** 10 calendar days (Dec 28, 2026 – Jan 6, 2027)
- **Schedule status:** **Far ahead of schedule** — Days 1–130, all 15 INFRA modules, all 11 calculators, the Interactive Dashboard, and the full 3-path landing page are complete and verified! Only **Days 131–203 (73 original lessons)** remain (~7.3 lessons/day needed; planned at 10/day to finish Jan 3, 2027 — 3 days early).

---

## Current Status Summary

| Deliverable | Completed | Target | Status |
|---|---:|---:|---|
| Original Markdown lessons (`lessons/day-NNN.md`) | 130 | 203 | In progress (73 remaining: Days 131–203) |
| Original HTML lessons (`html/day-NNN.html`) | 130 | 203 | In progress (73 remaining: Days 131–203) |
| Supplemental Markdown lessons (`supplements/INFRA-001..015.md`) | 15 | 15 | **Complete** (`INFRA-001`–`INFRA-015` live) |
| Supplemental HTML lessons (`supplements/html/INFRA-001..015.html`) | 15 | 15 | **Complete** (`INFRA-001`–`INFRA-015` live) |
| Personalized 8-week accelerated track (`tracks/personalized-ai-platform-architect.md`) | 1 | 1 | **Complete & cross-linked** (Days 1–130, all 15 INFRA, all 11 Calculators, Dashboard) |
| Advanced AI Infrastructure track index (`tracks/advanced-ai-infrastructure.md`) | 1 | 1 | **Complete** (all 15 INFRA modules & 11 calculators linked) |
| Interactive learning dashboard (`tracks/personalized-learning-dashboard.html`) | 1 | 1 | **Complete & verified** (localStorage, JSON export/import, confirmed reset, streak, time, notes, quiz scores) |
| Interactive educational calculators (`calculators/`) | 11 | 11 | **Complete & verified** (Calculators 1–11 + `calculators/index.html`) |
| 3-path landing page & navigation (`README.md`, `index.html`) | 1 | 1 | **Complete** (all 3 learning paths + Days 1–130 index) |

---

## Latest Completed Batch & Next Resume Point

- **Latest completed batch — Next Batch C (Dec 27, 2026):**
  - Published **Original Lessons Days 121–130** (10 lessons, MD + HTML), bringing the total to **130/203**:
    - **Week 18 Architecture Track (Day 121):** C4 Context, Container, Component and Code views, trust boundaries, and the twelve-section arc42 documentation structure.
    - **Week 18 Adversarial Evals II, lab & ship (Days 122–126):** AgentDojo-style utility and security metrics, contamination, multi-turn evaluation, Inspect lab scaffolding and budgets, private held-out attack-set controls, capability and injection evaluation lab, and a fail-closed CI release gate.
    - **Week 19 OpenTelemetry observability kickoff (Days 127–130):** GenAI semantic conventions, default-off prompt/response capture, AWS/Google Cloud/Azure Well-Architected review and Checkpoint A2, per-tenant latency/token/error/cost dashboards, linking traces to evaluation scores, and Milestone M5 Collector and redaction lab preparation.
  - Updated `index.html` and `README.md` while preserving the full **3-path landing page & navigation**.
  - Upgraded Week 7 (Days 121–130) references in `tracks/personalized-ai-platform-architect.md` to live relative links (keeping unpublished Days 131–133 as inline code).
  - **Validation results (Dec 27, 2026):**
    - Lesson completeness: **130/130** MD and **130/130** HTML lessons present and non-empty; **Days 1–120 100% untouched**, including byte-identical Days 1–52 (`git diff` verified); `progress.json` untouched.
    - Runnable code verification: **10/10** Python reference scripts inside Days 121–130 executed with exit code `0`; HTML copies match the Markdown code.
    - Privacy scan (`privacy.py`): **0 violations** across the entire repository.
    - Internal relative link check: **0 broken links** across all Markdown and HTML files.
    - HTML structural & Playwright render check (`validate_repo.py --render-days 121..130`): **10/10 PASS** across desktop light (1280×900) and mobile dark (390×844) with **0 errors**; additional checks confirmed working checklists and flip cards in all 20 views.
- **Next resume point:** **Next Batch D (2026-12-28): Days 131–140** (10 lessons, MD + HTML: Week 19 observability security review, Milestone M5 build & ship; Week 20 threat landscape, threat modelling, LLM gateway design kata, lab & ship).
- **Blockers / recovery actions:** None.

---
## Remaining Original Lessons Schedule (Days 131–203)

| Planned Batch | Target Date | Original Lessons | Status |
|---|---|---|---|
| Completed (Batches 1–3 + Sprint) | 2026-12-22 – 2026-12-24 | Days 53–100 + All 15 INFRA + All 11 Calcs + Dashboard + 3-Path Landing Page | **Completed & verified** |
| Next Batch A | 2026-12-25 | Days 101–110 (10 lessons) | **Completed & verified** |
| Next Batch B | 2026-12-26 | Days 111–120 (10 lessons) | **Completed & verified** |
| Next Batch C | 2026-12-27 | Days 121–130 (10 lessons) | **Completed & verified** |
| Next Batch D | 2026-12-28 | Days 131–140 (10 lessons) | Pending |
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
- References in tracks to unpublished Days 131–203 remain inline code (not hyperlinks) so broken-link count stays strictly at **0**; they will upgrade to live relative links as Days 131–203 publish.
- Calculators 1–3 (published in Batch 3) silently reset/clamp empty or out-of-range inputs; Calculators 4–11 display explicit inline feedback notices when a field is cleared or clamped.
- Local Python harnesses for Days 123–126 and 127–130 use synthetic data to verify evaluation, redaction and cost-accounting logic; live Inspect model evaluations and the full OpenTelemetry Collector, Langfuse/Phoenix and Prometheus/Grafana deployment were not run. OpenTelemetry GenAI semantic conventions are still in Development and should be pinned.
