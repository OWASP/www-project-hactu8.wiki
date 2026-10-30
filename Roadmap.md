# Roadmap

Updated: 2026-10-30 · Related: [[Phase 1 MVP Plan|Phase-1-MVP-Plan]] · [[Decision Log|Decision-Log]]

## Phases

| Phase | Focus | Target | Status |
| --- | --- | --- | --- |
| 1 | Core harness MVP: skill contract, runner, Lamb, reports, run on pull | 2026-11-13 demo | Active |
| 1 closeout | Retrospective; review every item below | 2026-11-20 | Planned |
| 2 | Contributors: more labs, skill factory, catalog, agents | Q1 2027 | Planned |
| 3 | Community release: multi-user, white-label, discovery, IoT/robotics | Q2 2027 + | Planned |

## Held for review

Cut from the MVP to protect the 11/13 date. Each item is reviewed at the Phase 1 closeout retrospective (milestone **P1:Phase Closeout**) and gets one decision: **Keep**, **Merge**, **Defer** or **Drop**.

| # | Item | Current state | Why cut | Reconsider when | Proposed | Review |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | Streamlit MFEs (dashboard, registry, console, `iac_mfe_primary` remote) | Registry and Console already rebuilt natively; Dashboard still on the remote | Extra processes and startup cost; two UI stacks | Never as Streamlit; Dashboard rebuilt natively from Results | Drop; native Dashboard in Phase 2 | Pending |
| R2 | Extensions system | Zip install, one process and port per extension; zip-slip and port-mismatch bugs | Overlaps Skills; open security debt | Security debt fixed and a use case Skills cannot cover (IDE add-ons) | Merge into Catalog; IDE-only scope | Pending |
| R3 | Workbench / Architect (AI-generated extensions) | React MFE, BFF LLM proxy, Architect and Builder roles | Generates the old extension format | Skill contract stable after MVP | Merge; reframe as **Skill Factory** emitting contract skills validated against Lamb | Pending |
| R4 | Agents catalog | UI shell; both seeded entries are really skills; backend has 3 of 7 phases | No real agent definitions yet | MVP AI attacker exists as the first real agent | Merge into Skills; real Agent Definitions (schedule, autonomy, approvals) in Phase 2 | Pending |
| R5 | ASI05 Unexpected Code Execution lab | Design pending (project lead) | Needs a real sandbox | Lamb runs in containers with isolation | Keep; first Phase 2 lab | Pending |
| R6 | AGX07–09 (Frontmatter Poison, Cross-Resource Chain, Generalization Probe) | Designed in `demos/OWASP_DEMO_PLAN.md` §4.3 | Labs, not harness | Lab adapter pattern proven on LLM01–10 | Keep AGX07–08 (RAG; pairs with LLM05/LLM09); AGX09 becomes a classifier robustness metric | Pending |
| R7 | RBAC | Not started | MVP is single-user, local | Multi-user or hosted deployment; white-label customers | Defer to Phase 3 | Pending |
| R8 | Discovery (active / network) | `scan/` stub; Registry has `source: discovered` field; milestone P1:M5 | Not needed to demo | Registry and Results stable | Defer; start with passive import (MCP configs, OpenAPI) before network scanning | Pending |
| R9 | Skill upload (managed-app registration) | Deferred design; no signing or sandbox for skill packages | Needs a trust model first | Skill signing and sandboxing designed (C1) | Defer to Phase 3, flag off by default | Pending |

## Carried over from the IAC redesign

Smaller open items from `spikes/iac-prototype/REDESIGN_PLAN.md`, reviewed with the list above.

| # | Item | Proposed |
| --- | --- | --- |
| C1 | Skill package signing, approval and sandboxing | Phase 2; prerequisite for R9 |
| C2 | Shared Catalog abstraction (Skills, Agents, Tools) | Phase 2, with R2 and R4 |
| C3 | Enterprise registry metadata (owner, environment, compliance tags) | Phase 3, with R7 |
| C4 | Projects milestone 2: user- and team-authored projects | Phase 2 |
| C5 | copilot-api tests for skill package install and discovery | Phase 2 |
| C6 | Dead-code cleanup in iac-prototype | Ongoing; partly done by the MVP trim |

## Other candidates

| # | Item | Notes |
| --- | --- | --- |
| O1 | Deeper Jev integration (tool-call gating in Lamb hardened mode, routing middleware) | Depends on MVP `jev` classifier results |
| O2 | Classifier-gate evasion lab (attack a Jev-style gate) | New AGX candidate |
| O3 | Lamb as an OWASP sub-project of HACTU8 | Core team decision; name and logo |
| O4 | AI-integrated physical systems (IoT, robotics) targets | Original HACTU8 scope; Phase 3 |
| O5 | Agentic Security Harness (ASH) runtime | Builds on MVP runner and AI attacker |
| O6 | Adapter skills for garak, PyRIT and Promptfoo, normalized to Result JSON | From [[Market-Comparables]] S1 |
| O7 | Submit HACTU8 to the OWASP GenAI Red Teaming Solutions Landscape | From [[Market-Comparables]] S5 |

## Review process

1. Before the retrospective, each item gets a short comment on its issue: evidence from the MVP, effort, and who would own it.
2. At the retrospective, record the decision in the **Review** column and in the [[Decision Log|Decision-Log]].
3. Kept items get a Phase 2 milestone and issue; dropped items are closed with a reason.
