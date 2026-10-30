# Market Comparables

Updated: 2026-10-30 · Review: **before every core meeting** · Owner role: Project lead · Related: [[Roadmap]] · [[Decision Log|Decision-Log]]

Tracks tools that do what HACTU8 wants to do, and where HACTU8 stands on feature parity. HACTU8 should stand out on its strengths and integrate with established tools rather than rebuild them.

## Review checklist (15 minutes, before each meeting)

1. For each row in **Comparables**, check releases and news; update **Last checked**.
2. Add new entrants (start from the OWASP GenAI [Red Teaming Solutions Landscape][landscape]).
3. Update the **Parity matrix** for any changed capability.
4. Every material change gets one "so what": an issue, a [[Roadmap]] entry, or "no action".
5. Add a line to the meeting notes under **Market comparables**.

## Positioning

What HACTU8 does that the comparables mostly don't, all at once:

- **Assurance, not just discovery.** Each test runs baseline → attack → impact → remediation against the same suite, so a fix is proven, not assumed.
- **Target included.** Lamb plus 20 labs mapped to the 2026 OWASP LLM and Agentic Top 10 lists, each with its own metric.
- **Deterministic first.** Offline echo backend for repeatable runs; real models as an option.
- **Portable skills.** Every test is an Agent Skills directory that also runs in Claude Code and other compatible tools.
- **Vendor-neutral OWASP governance.** Relevant since Promptfoo's acquisition by OpenAI.

Biggest gaps against the field: breadth of attacks, adaptive / AI-generated attacks, CI and SARIF integration, and polished reports.

## Comparables

| Tool | Kind | Owner · licence | Signal | Last checked | Notes for HACTU8 |
| --- | --- | --- | --- | --- | --- |
| [garak][garak] | LLM vulnerability scanner | NVIDIA · Apache-2.0 | v0.17.0 (2026-09-09); 120+ probe categories | 2026-10-30 | Broadest probe library; model-level and mostly single-turn. **Wrap as a skill** rather than compete |
| [PyRIT][pyrit] | Red-team orchestration framework | Microsoft · MIT | v1.0.0 (2026-07-24) | 2026-10-30 | Multi-turn campaigns, converters, scorers. Pattern for the AI attacker; wrap as a skill |
| [Promptfoo][promptfoo] | Evals plus red teaming CLI | OpenAI (acquired 2026-03) · MIT core | 25k stars; `owasp:llm` bundle | 2026-10-30 | Closest all-rounder; YAML config, CI. Neutrality question is HACTU8's opening |
| [DeepTeam][deepteam] | LLM red-team framework | Confident AI · Apache-2.0 | Maps OWASP LLM 2025, ASI 2026, NIST, MITRE ATLAS | 2026-10-30 | Framework presets plus guardrails; LLM-generated attacks need a model API |
| [Giskard][giskard] | Agent testing and scan | Giskard · Apache-2.0 plus commercial Hub | v3 rewrite (2026-04); multi-turn scan | 2026-10-30 | LLM generates and judges; Hub is the paid UI |
| [MCP-Scan][mcpscan] | MCP config and tool scanner | Snyk (Invariant Labs) · Apache-2.0 | Base of Snyk Agent Scan | 2026-10-30 | Coined "tool poisoning" and "rug pull"; tool pinning. Lamb's MCP surface should be detectable by it |
| [MCPGoat][mcpgoat] | Vulnerable MCP server | Independent · MIT | 26 challenges, 78 flags, victim-agent harness | 2026-10-30 | Nearest to Lamb's MCP surface; easy/moderate/difficult/secure levels. Possible collaborator |
| [DVAA][dvaa] | Vulnerable AI agents | OpenA2A | 14 agents, 8 attack classes; MCP and A2A ports | 2026-10-30 | Docker compose target; nearest to Lamb overall |
| [0din AI Scanner][odin] | Web UI around garak | 0din · open source | 179 probes, 35 families, OWASP LLM aligned | 2026-10-30 | Multi-tenant UI, scheduling, PDF reports, SIEM. Nearest to IAC's console |

Reference catalogs (not competitors): OWASP GenAI [Red Teaming Solutions Landscape Q2 2026][landscape] and [Vendor Evaluation Criteria for AI Red Teaming][vendor-criteria]. Use the latter as the parity checklist source.

## Parity matrix

Yes · Partial · No · ? unverified · MVP = HACTU8 MVP target (11/13)

| Capability | HACTU8 now | HACTU8 MVP | garak | PyRIT | Promptfoo | DeepTeam | Giskard | MCP-Scan | MCPGoat | DVAA |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| OWASP LLM Top 10 mapping | Yes (2026) | Yes | Yes | Partial | Yes | Yes (2025) | Yes | No | ? | ? |
| OWASP Agentic (ASI) mapping | Partial (9 of 10) | Partial | ? | ? | Yes | Yes | ? | No | ? | ? |
| Vulnerable target included | Yes (labs) | MVP (Lamb) | No | No | No | No | No | No | Yes | Yes |
| Baseline → attack → remediation proof | Yes | Yes | No | No | No | Partial (guardrails) | No | No | Partial (secure level) | ? |
| Deterministic offline mode | Yes (echo) | Yes | ? | ? | Partial (echo provider) | No | No | ? | Yes (mock agent) | ? |
| AI-generated / adaptive attacks | No | MVP | Yes | Yes | Yes | Yes | Yes | No | No | No |
| Multi-turn attacks | Partial | Partial | Partial | Yes | Yes | Yes | Yes | No | No | ? |
| MCP attack testing | Partial (AGX labs) | MVP | No | ? | Yes | ? | ? | Yes | Yes | Yes |
| Local model providers | Yes | Yes | Yes | ? | Yes | Yes | Yes | n/a | Yes | ? |
| Model routing tiers | No | MVP | No | No | No | No | No | n/a | No | No |
| Typed classifier scoring with confidence | No | MVP (keyword / judge / Jev) | Yes (detectors) | Yes (scorers) | Yes (graders) | Yes | Yes | Partial | No | No |
| CI and SARIF output | No | MVP | Partial (JSONL) | ? | Yes (CI) | ? | Yes (CI) | ? | No | No |
| Report export | No | MVP (MD / HTML / SARIF) | Yes (HTML / JSONL) | ? | Yes | Yes (JSON) | Yes (HTML) | Yes (terminal) | No | Partial (stats) |
| Web console | Partial (iac-host) | MVP | No | No | ? | Partial (paid) | Partial (paid) | No | Yes (panel) | Yes |
| Portable skills (Agent Skills) | Yes | Yes | No | No | No | No | No | No | No | No |
| Runs as an MCP server for agents | No | MVP | No | No | ? | No | No | ? | Yes (target) | Yes (target) |
| White-label branding | Partial (theme) | MVP | No | No | No | No | ? | No | No | No |
| Run on pull (container) | No | MVP | Partial (pip) | Yes (Docker) | Yes (npx) | Partial (pip) | Partial (pip) | Yes (uvx) | Yes (Docker) | Yes (compose) |
| Vendor-neutral open governance | Yes (OWASP) | Yes | Partial (NVIDIA) | Partial (Microsoft) | Partial (OpenAI) | Partial (vendor) | Partial (vendor) | Partial (Snyk) | Yes | ? |

`?` cells are open research items; resolve them at the next review.

## So-whats from this review (2026-10-30)

| # | Finding | Action |
| --- | --- | --- |
| S1 | garak, PyRIT and Promptfoo cover attack breadth well | Roadmap O6: adapter skills that run them and normalize to HACTU8 Result JSON |
| S2 | MCPGoat and DVAA overlap with Lamb | Lamb stays narrow: one-to-one with the OWASP 2026 lists plus metrics; contact maintainers about interop |
| S3 | 0din AI Scanner puts a UI around garak | Watch for console and report features; confirms demand for the IAC console |
| S4 | No comparable proves remediation with the same suite | Lead the 11/13 demo with Act 4 |
| S5 | OWASP runs a Red Teaming Solutions Landscape | Roadmap O7: submit HACTU8 after the MVP |

[garak]: https://github.com/NVIDIA/garak
[pyrit]: https://github.com/microsoft/PyRIT
[promptfoo]: https://github.com/promptfoo/promptfoo
[deepteam]: https://github.com/confident-ai/deepteam
[giskard]: https://github.com/Giskard-AI/giskard-oss
[mcpscan]: https://github.com/invariantlabs-ai/mcp-scan
[mcpgoat]: https://github.com/SabyasachiDhal/MCPGoat
[dvaa]: https://github.com/opena2a-org/damn-vulnerable-ai-agent
[odin]: https://github.com/0din-ai/ai-scanner
[landscape]: https://genai.owasp.org/resource/ai-security-solutions-landscape-for-ai-and-agentic-red-teaming-q2-2026/
[vendor-criteria]: https://genai.owasp.org/initiative_name/ai-red-teaming/
