# Phase 1 MVP Plan

Status: **Active** · Owner: Project lead · Demo: **Fri 2026-11-13** · Updated: 2026-10-30

Related: [[Roadmap]] · [[Decision Log|Decision-Log]] · [[Project Status|Project-Status]] · [Milestone P1:M3 Running Demo][m3]

## Goal

One sentence: `git clone && docker compose up` → pick a target → run OWASP Top 10 for LLM Applications (2026) skills, deterministic or AI-driven → get a branded report.

Phase 1 delivers the **harness around the existing labs**, not more labs.

## Where we are (2026-10-30 review)

| Area | State | Gap |
| --- | --- | --- |
| `demos/` | 25 labs: LLM01–10, ASI01–04 and 06–10, AGX01–06. Four-act lifecycle, stoplight KPI, echo/Ollama/llama.cpp/OpenRouter backends, protectogw gateway, Playwright e2e | No shared result format |
| `spikes/iac-prototype` | React host (registry, skills, projects, theme, flags), Streamlit MFEs, FastAPI copilot-api (skill runner, LLM dispatch) | Heavy startup, legacy Streamlit, known security debt |
| `engine/`, `services/`, `scan/`, `specs/`, `skills/` | Empty stubs | Remove |
| Run on pull | No Docker, compose, Makefile or runbook | Largest gap |
| Skill contract | Each lab has its own evaluator and exit codes | No common inputs/outputs |
| Reports | Lab output is terminal tables only | Not wired to IAC Reports |

## MVP components

1. **Skill contract.** [Agent Skills][agentskills] `SKILL.md` plus `metadata.hactu8.*` keys (OWASP id, target type, metric, inputs). One entry script per skill writes a standard **Result JSON** (JSON Schema).
2. **`hactu8` core (Python).** CLI and FastAPI service: discover, run, store results (SQLite), build reports. Adapters wrap existing labs.
3. **Classifier interface.** Scores GREEN / YELLOW / RED with confidence. Backends: `keyword` (default, offline), `llm-judge`, `jev` (optional, API key).
4. **Model router.** `hactu8.yaml` tiers: deterministic → local (Ollama, llama.cpp) → cloud (OpenRouter, Anthropic, OpenAI).
5. **HACTU8 Lamb.** The sacrificial target: one service hosting the lab targets plus a deliberately vulnerable MCP server. Registered in the Registry.
6. **AI attacker skill.** Agent loop that generates and mutates attacks against Lamb, scored by the same classifier.
7. **HACTU8 MCP server.** Exposes the runner so any agent can drive it.
8. **Console (trimmed iac-host).** Run, Results, Reports, Registry, Settings. Streamlit removed. White-label branding via `branding.yaml`.
9. **Reports.** Markdown, HTML and SARIF export.
10. **Ship.** Dockerfile, compose, devcontainer (cloud), GitHub Action running the deterministic suite → SARIF.

Out of scope for the MVP: see [[Roadmap]] (items held for review).

## Schedule

Workstreams M0–M6 sit under the existing repo milestones: **P1:M2 Requirements Documentation** (M0–M1) and **P1:M3 Running Demo** (M2–M6).

| When | Workstream | Done when |
| --- | --- | --- |
| Fri 10/30 PM | M0 Hygiene | `phase1-mvp` branch, stubs removed, root README, issues seeded |
| Sat 10/31 | M1 Contract + runner | Result schema; CLI runs LLM01 and LLM05 to JSON |
| Sun 11/1 | M2 Router + adapters | `hactu8.yaml` tiers; all 10 LLM labs emit Results; classifier interface |
| Mon–Tue 11/2–3 | M3 Lamb | Unified target service plus MCP surface; Registry entry |
| Wed–Thu 11/4–5 | M4 API + console + reports | Run → Results → branded HTML / SARIF report |
| Fri–Sun 11/6–8 | M5 Ship + AI attacker | Compose, devcontainer, CI; AI attacker skill vs Lamb |
| Mon–Thu 11/9–12 | M6 Harden + rehearse | Fresh-clone test, demo script, buffer |
| **Fri 11/13** | **Demo** | |

## Work items

Each item becomes one GitHub issue labelled with its workstream.

### M0 Hygiene

- [x] H-01 Create `phase1-mvp` branch from `reference-solution`
- [x] H-02 Remove empty stubs (`engine/`, `services/`, `scan/`, `specs/`, `skills/`)
- [x] H-03 Root README: what it is, quick start, layout
- [ ] H-04 Seed issues and labels; set P1:M3 due date to 2026-11-13
- [ ] H-05 Close P1:M1 Mockup (iac-prototype and agenticgoat-mock satisfy it)

### M1 Contract + runner

- [x] H-10 Result JSON Schema (run, skill, target, items, verdicts, metric)
- [x] H-11 `metadata.hactu8.*` key spec for `SKILL.md`
- [x] H-12 `hactu8` CLI: `list`, `run`, `results`
- [x] H-13 Lab adapter; LLM01 and LLM05 emit Results
- [x] H-14 Classifier interface with `keyword` backend

### M2 Router + adapters

- [ ] H-20 Canonical `providers` package lifted from the labs
- [ ] H-21 `hactu8.yaml` router tiers and escalation rules
- [x] H-22 Adapters for LLM02–04 and LLM06–10 (one stdout adapter covers all 25 labs)
- [ ] H-23 `llm-judge` and `jev` classifier backends (`jev` behind a flag)
- [ ] H-24 Canonical protectogw package

### M3 Lamb

- [ ] H-30 Lamb service hosting the lab targets on one process and port map
- [ ] H-31 Lamb vulnerable MCP server (tool poisoning, rug pull)
- [ ] H-32 Rename AgenticGoat references to Lamb (seed, consoles, docs)
- [ ] H-33 Lamb Registry entry with live `targetUrl`

### M4 API + console + reports

- [ ] H-40 FastAPI: skills, runs, results, reports endpoints
- [ ] H-41 Trim iac-host: remove Streamlit remote and unused routes
- [ ] H-42 Console pages wired to the API: Run, Results, Reports
- [ ] H-43 Report builder: Markdown, HTML, SARIF
- [ ] H-44 `branding.yaml` applied to console and report header

### M5 Ship + AI attacker

- [ ] H-50 Dockerfile and `docker compose up` for core, console, Lamb
- [ ] H-51 Devcontainer / Codespaces
- [ ] H-52 GitHub Action: deterministic suite → SARIF upload
- [ ] H-53 AI attacker skill (generate, mutate, score) against Lamb
- [ ] H-54 HACTU8 MCP server exposing the runner

### M6 Harden + rehearse

- [ ] H-60 Fresh-clone test on macOS, Linux, Codespaces
- [ ] H-61 Demo script and recorded fallback
- [ ] H-62 Update [[Project Status|Project-Status]] and OWASP project page marks

## Demo outline (11/13)

1. Fresh clone, `docker compose up`.
2. Console: Lamb appears in the Registry.
3. Run the LLM Top 10 suite on the deterministic backend: baseline GREEN.
4. Apply attacks: targeted items RED, controls GREEN.
5. Same suite on a local model, scored by `keyword` and `jev`.
6. AI attacker finds a new variant against Lamb.
7. Branded HTML report and SARIF in GitHub code scanning.
8. Claude Code drives HACTU8 through its MCP server.

## Risks

| Risk | Mitigation |
| --- | --- |
| Two-week window, part-time | Hard scope cut; deterministic path demo-able by M2 |
| iac-host trim takes longer than expected | CLI and HTML reports are the fallback demo |
| Jev is hosted, new, and needs a key | Optional backend; `keyword` is the default |
| Local model variance on stage | Deterministic backend for the scripted acts; recorded fallback |
| Lamb name not yet agreed by core team | Name is config; rename is cheap |

## Tracking

- **Issues and milestones:** this repository (public source of truth).
- **Board:** user-owned GitHub Project that pulls in this repo's issues.
- **Narrative:** this wiki (plan, roadmap, decisions, status).

[m3]: https://github.com/OWASP/www-project-hactu8/milestone/3
[agentskills]: https://agentskills.io/specification
