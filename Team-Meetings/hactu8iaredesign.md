# HACTU8 Platform — IA Redesign

**Status as of 2026-08-21.** This summarizes the redesign direction for the IAC/HACTU8 assurance platform and what's shipped so far.

## Vision

Reorganize the platform around five usage phases instead of a flat feature list:

1. **Observation** — see what exists and what's happening
2. **Testing** — run red/blue/purple team work
3. **Catalog** — build and manage the reusable building blocks (agents, skills, tools, extensions)
4. **Reporting** — see results
5. **Admin / User** — unchanged

## 1. Observation

- **Registry** (redefined): an inventory of known components — deployed agents, model integrations, MCP hosts, and reference/example targets (e.g. "AgenticGoat," an intentionally-vulnerable target for training). Metadata only — registering something does not deploy it.
- Dashboard, Monitoring (Logs/Events) — unchanged.

## 2. Testing

- Red/Blue/Purple Team **Projects** become the unit of work.
- The 10 existing point-solution testers (Prompt Injection Tester, Training Leak Detector, etc.) get repackaged as **canned starter Projects** rather than rebuilt from scratch.
- Custom Projects compose: scripts + a Registry target + Catalog selections (Agents/Skills/Tools).

## 3. Catalog *(was "Tools")*

- Umbrella for **Agents**, **Skills**, **Tools (MCP)**, and a trimmed-down **Extensions** (IDE-enhancement only — non-IDE extensions retired).
- All four share one create/install/manage pattern, modeled on the existing Skills system.
- **Tools isn't a blank slate.** The backend already runs a second, disconnected "skills" system — Python functions the agent calls as tools during a test run. Rather than build Tools from scratch, we fold that in: authors define tool-skills declaratively (YAML/instructions) through the same Explorer/Creator UI, instead of writing Python.
- Testing tools move away from heavy Streamlit subprocesses toward lightweight **schema-driven skills** — a skill produces structured result data, and the host renders it with trusted components. No skill-authored code executes in the host.
- **Protected/verified skills**: if tampered post-install, the run halts rather than executes.

## 4. Reporting

- Unchanged for now — Assurance Results, Reports.
- Long-term, consolidates onto one results pipeline fed by the schema-driven skills above.

## 5. Admin / User

- Unchanged.

## Key cross-cutting decision

- **Registry is the source of truth** that other areas reference by ID — Testing projects pick a target from it, Monitoring scopes to registered components — rather than each area re-describing the same things independently.
- MVP path: manual registration now. **Active/network discovery** and **enterprise metadata** (ownership, environment, compliance tags) come later, additively — the data model already has a `source: manual | discovered` field so this doesn't require a rework.

---

## Status

**Approach: evolve, not rewrite.** The Skills system, Sidebar/feature-flags, results pipeline, and Agents backend are solid and worth building on. The legacy weight is concentrated, not spread everywhere — mainly the `iac_mfe_primary` Streamlit remote (item 6 below) and the per-extension Streamlit runtime (item 7) — both already on the roadmap.

### Shipped this pass — Registry redefinition

- New data model, local persistence, add/edit/delete UI, seeded with 3 AgenticGoat example entries.
- Old page was a dead stub loading a broken remote module; fully replaced.
- Verified working end-to-end in-browser; no regressions to other pages.

### Roadmap — not yet built

| # | Item | Note |
|---|------|------|
| 1 | Testing → canned Projects | UX pass on the existing 10 testers |
| 2 | Shared Catalog abstraction | Generalizes the Skills pattern to Agents/Tools/Extensions |
| 3 | Tools (MCP) sub-catalog | **Refined 2026-08-21:** the backend already has a second, disconnected "skills" system — Python functions (`iac-copilot-api/skills/registry.py`) registered as agent-callable tools, categorized `recon`/`attack`/`defend`, with an unenforced approval-required flag. Rather than build "Tools" from scratch, unify it with the frontend Skills Catalog: author tool-skills declaratively (YAML/instructions, not hand-written Python) through the existing Explorer/Creator UI, reconcile the two category taxonomies, and enforce the `allowedTools` sandboxing field that's already defined but unused |
| 4 | Agents sub-catalog | For the orchestrators themselves (distinct from item 3's callable tools). Backend currently implements only 3 of 7 engagement phases; tool-approval gating is an explicit unfinished stub — needs real backend work, not just UI |
| 5 | Schema-driven skill results + protected-skill integrity check | Retires the Streamlit/postMessage results bridge; shares its approval-gate hook point with item 3 |
| 6 | Retire the `iac_mfe_primary` Streamlit remote | **Added 2026-08-21.** Backs Dashboard + Console today (points at a dev server that isn't even running). Not a one-size-fits-all fix: **Dashboard** fits the schema-driven skill pattern (periodic skill → summary schema → stat tiles/sparklines); **Console** needs a native interactive rebuild instead, since a console is live/bidirectional, not a one-shot result payload; **Registry** is already done and stays host-owned, not skill-authored; **Copilot** is already native React and isn't on this remote at all |
| 7 | Extensions trim-down | IDE-enhancement use cases only |
| 8 | Cross-referencing | Wire Testing/Monitoring to Registry entries |
| 9 | Enterprise metadata + active discovery | Ownership/environment/compliance tags; network-based discovery |
