
# HACTU8 IAC Workbench — Concept Demo Script

Team-Meetings/HACTU8_Workbench_Mockup.html

---

## Setup (30s)
>
> "HACTU8 is an OWASP project that turns one-off security research into repeatable, standardized assurance tests. The Workbench is how we build them."

Open the mockup. Default lands on **Architect mode**.

---

### Act 1 — Architect (2 min)

**"Before anyone can build an extension, an Architect defines the rules."**

1. **Template Identity** — show name, category dropdown (`test/tool/attack`), version
2. **Metadata Field Rules** — point out the toggles: *required* vs *infer from prompt*. "The LLM can pull the name and OWASP reference directly out of a natural language prompt — the Architect decides what's inferred vs what must be confirmed."
3. **System Prompt** — show the `{variable}` tokens. "This is injected as the LLM's system context. The Architect controls what the generator knows and how it responds."
4. **Output Contract** — "The template defines what files must exist. If the LLM doesn't produce them, it fails."
5. **Scaffold Stub** — show `main.py`. "Starter code gives the LLM a typed interface to fill in, not a blank page."

> "Publish. Now any Builder can use this template."

---

### Act 2 — Builder (3 min)

Switch to **Builder mode**.

**"Now I'm a red team engineer. I don't need to know the schema — I just describe what I want."**

1. **Template Selection** — pick OWASP LLM Test Suite. "Templates are categorized. I pick the one that matches my goal."
2. **Prompt & Metadata** — type (or show pre-filled): *"Create a test suite extension for LLM04:2025 Data and Model Poisoning"*. Point out the `inferred` tags on name and owasp_ref. "The LLM read the prompt and filled these in. I confirm or override."
3. **Generating** — show the token stream, iteration tracker, artifact status dots. "Real-time output. If schema validation fails, it retries automatically — up to 3 times."
4. **Click to Validation Failure** — show inline YAML errors, squiggles on lines 6 and 14, correction context block. "The error payload goes back to the LLM with exact fix instructions."
5. **Preview & Publish** — show 6/6 validation pass, YAML, file tree. "Export as zip or publish directly to the registry. Anyone on the team can now run this test."

---

### Close (30s)
>
> "The Architect sets the standard. The Builder ships to it. The output is a versioned, schema-valid, repeatable security test — not a one-time script."

**Expected questions to be ready for:**

- *How does the LLM connect?* → API proxy, key never in the browser
- *Can I bring my own model?* → Yes, provider-agnostic config
- *Where do extensions run?* → HACTU8 engine, via the Extension Panel
