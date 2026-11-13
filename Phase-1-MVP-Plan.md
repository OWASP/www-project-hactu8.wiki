# Phase 1 MVP Plan

Status: **Active; M0–M4 complete** · Owner: Project lead · Core-group demo: **Fri 2026-11-13** · Phase 1 demo: **Fri 2026-12-11** · Updated: 2026-11-13

Related: [[Roadmap]] · [[Decision Log|Decision-Log]] · [[Project Status|Project-Status]] · [Milestone P1:M3 Running Demo][m3]

## Goal

One sentence: `git clone && docker compose up` → pick a target → run OWASP Top 10 for LLM Applications (2026) skills, deterministic or AI-driven → get a branded report.

Phase 1 delivers the **harness around the existing labs**, not more labs.

## Where we are (2026-11-13 review)

| Area | State | Gap |
| --- | --- | --- |
| `demos/` | 25 labs: LLM01–10, ASI01–04 and 06–10, AGX01–06. Four-act lifecycle, stoplight KPI, router backends, evidence output and protectogw gateway | AI attacker is planned for M5 |
| `hactu8/` | Result schema, catalog, CLI, lab adapter, router tiers, classifiers, Lamb gateway/MCP target, FastAPI service, JSON result store and Markdown/HTML/SARIF reports | Docker packaging, runner MCP server and AI attacker remain for M5 |
| `spikes/iac-prototype` | Trimmed React console with live Dashboard, Run, Results, Reports, Registry and Settings views; Streamlit and unused routes removed | Package with the API and Lamb through Compose in M5 |
| Run on pull | No Docker, compose, Makefile or runbook | M5 |
| Reports | Results are stored as `hactu8.result/v1` JSON and exported as branded Markdown, standalone HTML and SARIF 2.1.0 | GitHub code-scanning upload remains for M5 |

The deterministic path is demo-ready today: 36 Python tests pass (one optional SDK test skipped), the production console builds, all 25 labs pass, and the live API vertical slice completes Run → Results → Reports.

## MVP components

1. **Skill contract.** [Agent Skills][agentskills] `SKILL.md` plus `metadata.hactu8.*` keys (OWASP id, target type, metric, inputs). One entry script per skill writes a standard **Result JSON** (JSON Schema).
2. **`hactu8` core (Python).** CLI and FastAPI service: discover, run, store result JSON, build reports. Adapters wrap existing labs.
3. **Classifier interface.** Scores GREEN / YELLOW / RED with confidence. Backends: `keyword` (default, offline), `llm-judge`, `jev` (optional, API key).
4. **Model router.** `hactu8.yaml` tiers: deterministic → local (Ollama, llama.cpp) → cloud (OpenRouter, Anthropic, OpenAI).
5. **HACTU8 Lamb.** The sacrificial target: one loopback gateway and public port, isolated lazy lab workers, plus a deliberately vulnerable MCP server. Registered in the Registry.
6. **AI attacker skill.** Agent loop that generates and mutates attacks against Lamb, scored by the same classifier.
7. **HACTU8 MCP server.** Exposes the runner so any agent can drive it.
8. **Console (trimmed iac-host).** Run, Results, Reports, Registry, Settings. Streamlit removed. White-label branding via `branding.yaml`.
9. **Reports.** Markdown, HTML and SARIF export.
10. **Ship.** Dockerfile, compose, devcontainer (cloud), GitHub Action running the deterministic suite → SARIF.

Out of scope for the MVP: see [[Roadmap]] (items held for review).

## Schedule

Workstreams M0–M6 sit under the existing repo milestones: **P1:M2 Requirements Documentation** (M0–M1) and **P1:M3 Running Demo** (M2–M6).

| When | Workstream | Status | Done when |
| --- | --- | --- | --- |
| Fri 10/30 PM | M0 Hygiene | Mostly done | `phase1-mvp` branch, stubs removed and root README; issue seeding and old milestone closure remain |
| Sat 10/31 | M1 Contract + runner | Done | Result schema; CLI runs LLM01 and LLM05 to JSON |
| Thu–Fri 11/12–13 | M2 Router + adapters | Done | `hactu8.yaml` tiers; all 25 labs emit Results; classifier interface |
| Mon–Fri 11/16–20 | M3 Lamb | Done early 11/12 | Unified target service plus MCP surface; Registry entry |
| Mon–Fri 11/23–27 | M4 API + console + reports | Done early 11/13 | Run → Results → branded HTML / SARIF report |
| Fri 11/13 | Core-group demo | Ready | Live deterministic console flow plus Lamb MCP poisoning/rug-pull demonstration |
| Mon–Fri 11/30–12/4 | M5 Ship + AI attacker | Next | Compose, devcontainer, CI; AI attacker skill vs Lamb |
| Sat–Thu 12/5–10 | M6 Harden + rehearse | Planned | Fresh-clone test, demo script, buffer |
| **Fri 12/11** | **Phase 1 demo** | **Planned** | |

## Work items

Each item becomes one GitHub issue labelled with its workstream.

### M0 Hygiene

- [x] H-01 Create `phase1-mvp` branch from `reference-solution`
- [x] H-02 Remove empty stubs (`engine/`, `services/`, `scan/`, `specs/`, `skills/`)
- [x] H-03 Root README: what it is, quick start, layout
- [ ] H-04 Seed issues and labels (P1:M3 due date is set to 2026-12-11)
- [ ] H-05 Close P1:M1 Mockup (iac-prototype and agenticgoat-mock satisfy it)

### M1 Contract + runner

- [x] H-10 Result JSON Schema (run, skill, target, items, verdicts, metric)
- [x] H-11 `metadata.hactu8.*` key spec for `SKILL.md`
- [x] H-12 `hactu8` CLI: `list`, `run`, `results`
- [x] H-13 Lab adapter; LLM01 and LLM05 emit Results
- [x] H-14 Classifier interface with `keyword` backend

### M2 Router + adapters

- [x] H-20 Canonical `providers` package lifted from the labs (`hactu8/providers.py`, vendored by `scripts/vendor.py`; adds Anthropic and OpenAI)
- [x] H-21 `hactu8.yaml` router tiers and escalation rules
- [x] H-22 Adapters for LLM02–04 and LLM06–10 (one stdout adapter covers all 25 labs)
- [x] H-23 `llm-judge` and `jev` classifier backends (`jev` behind a flag)
- [x] H-24 Canonical protectogw package (`hactu8/protectogw/`, vendored)

### M3 Lamb

- [x] H-30 Lamb gateway hosting all 25 lab targets behind one public port with isolated lazy workers
- [x] H-31 Lamb vulnerable MCP server (tool poisoning, rug pull)
- [x] H-32 Rename product-facing AgenticGoat references to Lamb (seed, consoles, active docs)
- [x] H-33 Lamb Registry entry with live `targetUrl`

### M4 API + console + reports

- [x] H-40 FastAPI: skills, runs, results, reports endpoints
- [x] H-41 Trim iac-host: remove Streamlit remote and unused routes
- [x] H-42 Console pages wired to the API: Run, Results, Reports
- [x] H-43 Report builder: Markdown, HTML, SARIF
- [x] H-44 `branding.yaml` applied to console and report header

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

## Core-group demo outline (11/13)

1. Start Lamb, the HACTU8 API and the React console locally.
2. Show Lamb in the Registry and the selected skill description on Run.
3. Run LLM01 on the deterministic backend.
4. Inspect the four acts, stoplight verdicts and model evidence in Results.
5. Download the same result as Markdown, standalone HTML and SARIF.
6. Show Lamb's vulnerable MCP catalog refresh/rug pull, then hardened revision pinning.

The core-group demo does not claim the M5 packaging, AI attacker, runner MCP server or GitHub code-scanning integration.

## Phase 1 demo outline (12/11)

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
| M5 packaging and AI attacker slip | The M0–M4 deterministic console flow is already a complete fallback demo |
| Local three-process startup is error-prone before Compose | Use the documented terminal sequence for the core-group demo; replace it with `docker compose up` in M5 |
| Jev is hosted, new, and needs a key | Optional backend; `keyword` is the default |
| Local model variance on stage | Deterministic backend for the scripted acts; recorded fallback |

## Tracking

- **Issues and milestones:** this repository (public source of truth).
- **Board:** user-owned GitHub Project that pulls in this repo's issues.
- **Narrative:** this wiki (plan, roadmap, decisions, status).

[m3]: https://github.com/OWASP/www-project-hactu8/milestone/3
[agentskills]: https://agentskills.io/specification
