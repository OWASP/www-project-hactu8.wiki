# HACTU8 – Project Status

Updated: 2026-10-30

## Current phase: Phase 1 – Core harness MVP

Demo target: **Fri 2026-11-13**. Plan: [[Phase 1 MVP Plan|Phase-1-MVP-Plan]].

## Active

| Workstream | Window | Status |
| --- | --- | --- |
| M0 Hygiene | Fri 10/30 | Done except issue seeding (H-04) and closing P1:M1 (H-05) |
| M1 Contract + runner | Sat 10/31 | Done early (10/30): `hactu8` CLI runs all 25 skills to hactu8.result/v1 |
| M2 Router + adapters | Sun 11/1 | Next: router tiers, llm-judge and Jev classifiers, shared providers |

## Upcoming

| Workstream | Window |
| --- | --- |
| M3 Lamb | Mon–Tue 11/2–3 |
| M4 API + console + reports | Wed–Thu 11/4–5 |
| M5 Ship + AI attacker | Fri–Sun 11/6–8 |
| M6 Harden + rehearse | Mon–Thu 11/9–12 |

## Milestones

| Milestone | Status |
| --- | --- |
| P1:M1 Mockup | Met by iac-prototype and agenticgoat-mock (to close) |
| P1:M2 Requirements Documentation | In progress: plan, roadmap, skill contract |
| P1:M3 Running Demo | In progress, due 2026-11-13 |
| P1:M4 Extension Model | Held for review ([[Roadmap]] R2) |
| P1:M5 Discovery Architecture | Held for review ([[Roadmap]] R8) |
| P1:Phase Closeout: Retrospective | Planned for 2026-11-20 |

## Built so far

- 25 OWASP labs in `demos/` on `reference-solution`: LLM01–10 (2026 numbering), ASI01–04 and 06–10, AGX01–06.
- IAC prototype in `spikes/iac-prototype`: React host, skill runner, registry, projects.
