# Publishing Progress Tracker

> **Note:** Publication progress is tracked here independently of personal study progress (`progress.json` and the original 29-week study dates remain untouched).

- **Publishing window:** Dec 22, 2026 – Jan 6, 2027 (15 calendar days)
- **Last updated:** 2027-01-02 (IST)
- **Remaining time until deadline:** 4 calendar days (Jan 3 – Jan 6, 2027)
- **Schedule status:** **On track, ahead of the deadline** — Days 1–190, all 15 INFRA modules, all 11 calculators, the Interactive Dashboard, and the full 3-path landing page are complete and verified. Only **Days 191–203 (13 original lessons)** remain, planned for Next Batch J on Jan 3, 2027 together with the final end-to-end QA audit (3 days before the deadline).

---

## Current Status Summary

| Deliverable | Completed | Target | Status |
|---|---:|---:|---|
| Original Markdown lessons (`lessons/day-NNN.md`) | 190 | 203 | In progress (13 remaining: Days 191–203) |
| Original HTML lessons (`html/day-NNN.html`) | 190 | 203 | In progress (13 remaining: Days 191–203) |
| Supplemental Markdown lessons (`supplements/INFRA-001..015.md`) | 15 | 15 | **Complete** (`INFRA-001`–`INFRA-015` live) |
| Supplemental HTML lessons (`supplements/html/INFRA-001..015.html`) | 15 | 15 | **Complete** (`INFRA-001`–`INFRA-015` live) |
| Personalized 8-week accelerated track (`tracks/personalized-ai-platform-architect.md`) | 1 | 1 | **Complete & cross-linked** (Days 1–180, all 15 INFRA, all 11 Calculators, Dashboard) |
| Advanced AI Infrastructure track index (`tracks/advanced-ai-infrastructure.md`) | 1 | 1 | **Complete** (all 15 INFRA modules & 11 calculators linked) |
| Interactive learning dashboard (`tracks/personalized-learning-dashboard.html`) | 1 | 1 | **Complete & verified** (localStorage, JSON export/import, confirmed reset, streak, time, notes, quiz scores) |
| Interactive educational calculators (`calculators/`) | 11 | 11 | **Complete & verified** (Calculators 1–11 + `calculators/index.html`) |
| 3-path landing page & navigation (`README.md`, `index.html`) | 1 | 1 | **Complete** (all 3 learning paths + Days 1–190 index) |

---

## Latest Completed Batch & Next Resume Point

- **Latest completed batch — Next Batch I (2027-01-02):**
  - Published **Original Lessons Days 181–190** (10 lessons, MD + HTML), bringing the total to **190/203**:
    - **Week 26 (Days 181–182):** Deep-work lab writing the Bastion design document (problem, goals and non-goals, three gateway and three agent-runtime options, twelve-month TCO at two traffic levels, risks, ADR-001..010 reconciliation); ship day with acceptance evidence, structured design review and the third-party contractual-versus-technical controls review.
    - **Week 27 (Days 183–189):** Architecture package and design-kata portfolio (A3): integrating C4, arc42, katas and a self-ATAM; self-ATAM on Bastion with utility tree and six-part scenarios; keeping architecture docs aligned with the running system (drift detection, docs-as-code, G1/G3/G19 review); A3 lab prep; recall and residual-risk security lens; A3 deep-work lab; A3 ship day.
    - **Week 28 (Day 190):** Governance foundations: NIST AI RMF Govern/Map/Measure/Manage, ISO/IEC 42001 and EU AI Act risk tiers with the Digital Omnibus on AI timeline (Regulation (EU) 2026/1744; dates checked 2027-01-02).
  - Every lesson follows the layman format: plain-English "Start here" openings, acronyms defined on first use, everyday and DevOps analogies with where they break down, step-by-step worked calculations labelled theoretical or illustrative, and a per-lesson glossary.
  - Commits: `af910d3` (Days 181–185), `e5cfaa1` (Days 186–190), `f071993` (indexes).
  - Updated `index.html` and `README.md` while preserving the full **3-path landing page & navigation**.
  - Track links: `tracks/` contains **no** inline-code references to Days 181–190 (checked with grep), so no track lines needed upgrading. References to unpublished Days 191–203 remain inline code if added later.
  - **Validation results (Jan 2, 2027):**
    - Lesson completeness: **190/190** MD and **190/190** HTML lessons present and non-empty; `git diff 45a6806` shows **0** changed files among Days 1–180 (Days 1–52 byte-identical; protected-baseline check PASS); original roadmap and `progress.json` untouched (SHA-256 unchanged).
    - Runnable code verification: **10/10** Python reference scripts inside Days 181–190 executed with exit code `0`; HTML copies match the Markdown code.
    - Privacy scan (`privacy.py`): **0 violations** across **430** repository files.
    - Internal relative link check: **0 broken links** across **2,599** internal relative links in Markdown and HTML files.
    - HTML structural & Playwright render check (`validate_repo.py --render-days 181..190`): **all 6 checks PASS, 0 errors**, across desktop light (1280×900) and mobile dark (390×844); additional checks confirmed working checklists and flip cards in all **20** views.
    - External links: 18 URLs checked; the ISO pages for ISO/IEC 42001 (Day 190, from the original roadmap) and ISO/IEC 27001 (Day 182) returned HTTP 403 to the automated checker; all others returned 200.
    - GitHub Pages: Days 181 and 190 HTML pages returned HTTP 200, and their content matched the published files.
- **Next resume point:** **Next Batch J (2027-01-03): Days 191–203** (13 lessons, MD + HTML) **+ final end-to-end QA audit**.
- **Blockers / recovery actions:** None. If Batch J is interrupted, resume from the first unpublished day recorded here and rerun validation before pushing. If a push fails, fetch and inspect `origin/main`, integrate remote changes without rewriting history, rerun validation and push normally. If GitHub Pages deployment is delayed, recheck the affected pages after deployment.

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
| Next Batch I | 2027-01-02 | Days 181–190 (10 lessons) | **Completed & verified** |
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
- Days 181–190 use offline synthetic Python exercises. The Bastion design document, self-ATAM, kata polishing, drift checks against live traces and the governance note remain learner exercises; TCO, latency-budget, failover and training-compute figures are theoretical or illustrative, not measured.
- Day 190's EU AI Act dates reflect the Digital Omnibus on AI (Regulation (EU) 2026/1744, in force 27 July 2026) as checked on 2027-01-02 against published summaries; recheck against EUR-Lex when updating. The lesson is educational, not legal advice.
- Checkpoint A3 names no specific ADR; Days 188–189 suggest recording settled tradeoffs as new ADRs numbered after ADR-010 (or superseding links) so ADR-001..010 referenced by M8 stay intact.
- Day 180 retains its original plain-text reference to Day 181, consistent with preserving previously published lessons; Day 181 is available through the lesson indexes. Day 190 links to Day 191 as plain text until Batch J publishes it.
- The ISO pages for ISO/IEC 42001 (Day 190) and ISO/IEC 27001 (Day 182) returned HTTP 403 to the automated external-link check.
