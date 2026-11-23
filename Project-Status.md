# HACTU8 – Project Status

Updated: 2026-11-23

## Current phase: Phase 1 – Core harness MVP

Demo target: **Fri 2026-12-11**. Plan: [[Phase 1 MVP Plan|Phase-1-MVP-Plan]].

## Done

| Workstream | Status |
| --- | --- |
| M0 Hygiene | Done except issue seeding (H-04) and closing P1:M1 (H-05) |
| M1 Contract + runner | Done: `hactu8` CLI runs every lab to hactu8.result/v1 |
| M2 Router + adapters | Done: router, shared providers, ProtectoGW, evidence, llm-judge and the optional Jev System One classifier |
| M3 Lamb | Done: one loopback gateway, lazy isolated lab workers, vulnerable Streamable HTTP MCP target, Lamb Registry |
| M4 API + console + reports | Done: FastAPI run/results/report endpoints, React console, Markdown/HTML/SARIF exporters |
| M5 Ship + AI attacker | Done ahead of the 11/30 window: Docker image and compose stack (loopback only), devcontainer, CI workflow with SARIF upload, the Wolf (an attacker model that writes its own benign-effect notes), and the runner as an MCP server |
| AgenticGoat merge | Done: AgenticGoat's labs, gateway and training material merged into HACTU8 Lamb; AgenticGoat is retired |
| Training | Done: a lesson for every lab, a learning path (basics, then agentic) and a Learn page in the console |

## Active

| Workstream | Window | Status |
| --- | --- | --- |
| M6 Harden + rehearse | Sat–Thu 12/5–10 | Mostly done early: fresh-clone test passed, demo script rehearsed on a local model (gemma3:4b); recorded fallback in progress |
| Real-model evidence | To 12/10 | Sweeps of 7 local Ollama models and 8 low-cost OpenRouter models; rerun on the final code in progress |
| Attack and defense catalog | To 12/11 | Started: techniques mapped across OWASP LLM, Agentic and MCP Top 10s, MITRE ATLAS and NIST AI 100-2, with coverage tracking |

## Milestones

| Milestone | Status |
| --- | --- |
| P1:M1 Mockup | Met by iac-prototype and agenticgoat-mock (to close) |
| P1:M2 Requirements Documentation | In progress: plan, roadmap, skill contract |
| P1:M3 Running Demo | On track for 2026-12-11 |
| P1:M4 Extension Model | Held for review ([[Roadmap]] R2) |
| P1:M5 Discovery Architecture | Held for review ([[Roadmap]] R8) |
| P1:Phase Closeout: Retrospective | Planned for 2026-12-18 |

## Built so far

- 49 labs: LLM01–10 (2026 numbering), ASI01–10, nine gateway labs (AGX01–09) and twenty extended labs (HX01–20). Every attack technique in the HACTU8 catalog has at least one lab. Each runs four acts (baseline, attack, impact, remediation) against HACTU8 Lamb on loopback.
- Every lab passes on the deterministic `echo` backend; 225 core tests pass.
- ProtectoGW bench: 95% coverage of its tuned set (10 recorded attacks it misses are counted), 53% (16 of 30) of an independent held-out set, 0 false positives. A screen is one layer, never the boundary.
- Payloads are benign-effect: realistic wording, but the only effect is a fictional canary or a simulated loopback action.
- Console in `spikes/iac-prototype`: Learn, Run, Results, Reports, Registry, Settings.
