# HACTU8 – Project Status

Updated: 2026-11-13

## Current phase: Phase 1 – Core harness MVP

Demo target: **Fri 2026-12-11**. Plan: [[Phase 1 MVP Plan|Phase-1-MVP-Plan]].

## Active

| Workstream | Window | Status |
| --- | --- | --- |
| M0 Hygiene | Fri 10/30 | Done except issue seeding (H-04) and closing P1:M1 (H-05) |
| M1 Contract + runner | Sat 10/31 | Done: `hactu8` CLI runs all 25 skills to hactu8.result/v1 |
| M2 Router + adapters | Thu 11/12 | Done: router, shared providers, protectogw, evidence, llm-judge and the optional Jev System One classifier; 24/24 core tests and 25/25 deterministic labs pass |
| M3 Lamb | Thu 11/12 | Done: one loopback gateway, 25 lazy isolated lab workers, vulnerable Streamable HTTP MCP target, Lamb Registry seed and legacy seed migration; 29/29 tests and 25/25 deterministic labs pass |
| M4 API + console + reports | Fri 11/13 | Done ahead of the 11/27 target: live FastAPI run/results/report endpoints, trimmed React console, Markdown/HTML/SARIF exporters and configurable branding; 36 tests, production console build and 25/25 deterministic labs pass |

## Upcoming

| Workstream | Window |
| --- | --- |
| M5 Ship + AI attacker | Mon–Fri 11/30–12/4 |
| M6 Harden + rehearse | Sat–Thu 12/5–10 |

## Milestones

| Milestone | Status |
| --- | --- |
| P1:M1 Mockup | Met by iac-prototype and agenticgoat-mock (to close) |
| P1:M2 Requirements Documentation | In progress: plan, roadmap, skill contract |
| P1:M3 Running Demo | In progress, due 2026-12-11 |
| P1:M4 Extension Model | Held for review ([[Roadmap]] R2) |
| P1:M5 Discovery Architecture | Held for review ([[Roadmap]] R8) |
| P1:Phase Closeout: Retrospective | Planned for 2026-12-18 |

## Built so far

- 25 OWASP labs in `demos/` on `reference-solution`: LLM01–10 (2026 numbering), ASI01–04 and 06–10, AGX01–06.
- IAC prototype in `spikes/iac-prototype`: React host, skill runner, registry, projects.
