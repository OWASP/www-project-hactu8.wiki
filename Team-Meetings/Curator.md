## Skills Curator — Concept Fit

This aligns well with HACTU8's core differentiator: **repeatability without requiring deep dev skills** from contributors.

---

### The Mental Model

Instead of: *"Write a Python extension to scan for CVE-X"*
You get: *"Define a Skill that instructs a model to probe firmware endpoints for CVE-X patterns"*

Skills become **declarative security intent** — the model does the execution synthesis.

---

### Skill Structure (rough)

```yaml
skill:
  id: recon-mdns-sweep
  category: recon         # recon | attack | defend
  target_type: iot_device
  trigger: "Discover mDNS-advertised services on local subnet"
  context_vars:
    - subnet_cidr
    - exclude_hosts
  model_instructions: |
    You are a network recon agent. Given {subnet_cidr}, enumerate
    mDNS services using available tools. Flag anomalous service types.
    Output structured JSON per host.
  output_schema: host_service_map
  tags: [mdns, iot, discovery]
```

---

### IAC Integration Points

| Component | Role |
| --- | --- |
| **Skills Curator UI** | Browse, author, validate skills |
| **Skills Registry** | YAML store, versioned, OWASP-hostable |
| **Execution Engine** | Instantiates skill → model → tool calls |
| **Report Hook** | Skill output feeds existing report pipeline |

---

### Key Design Decision

Skills need a **sandboxed execution context** — the model shouldn't have raw shell access. Define an allowed tool palette per skill category (nmap wrapper, curl, passive listeners, etc.).
