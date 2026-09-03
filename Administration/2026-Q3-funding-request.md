# OWASP HACTU8 LLM API Usage Grant Request

## Project

OWASP HACTU8

## Funding Requested

Up to $2,500 USD

## Grant Period

Twelve months from the date of approval or until the approved funding is exhausted, whichever occurs first.

## Purpose

OWASP HACTU8 requests a grant of up to $2,500 to support a controlled, twelve-month program of large language model API development, testing, and evaluation.

HACTU8 is an open-source security testing platform for robotics, IoT devices, consumer electronics, LLM applications, and autonomous-agent systems. The project uses modular security skills to conduct authorized tests, collect evidence, evaluate vulnerabilities, and produce reproducible findings.

LLMs can support HACTU8 skills by:

- Interpreting target and scenario information.
- Planning authorized security tests.
- Generating controlled test inputs.
- Selecting appropriate skills and tools.
- Analyzing structured evidence.
- Classifying potential vulnerabilities.
- Producing reproducible findings and reports.
- Explaining vulnerabilities and mitigations.
- Adapting tests to different devices, protocols, and AI architectures.

The requested funding will allow contributors to develop and evaluate these capabilities using shared project resources instead of requiring individual contributors to fund OWASP project infrastructure personally.

Approval will establish a maximum authorized amount. It will not create a requirement or commitment to spend the full $2,500.

## Scope of Work

The grant will support the following activities:

1. Develop and improve HACTU8 skills that use LLMs during authorized security assessments.

2. Evaluate structured model outputs for test planning, tool selection, test generation, evidence analysis, vulnerability classification, and reporting.

3. Test HACTU8 skills against intentionally vulnerable and safely isolated targets, including scenarios aligned with OWASP LLM and agentic AI vulnerability categories.

4. Compare models and model classes across repeatable scenarios to evaluate reliability, security, cost, latency, structured-output quality, and instruction following.

5. Develop safeguards addressing prompt injection, sensitive information disclosure, excessive agency, unsafe tool use, hallucinated findings, unbounded consumption, improper output handling, and other relevant OWASP LLM and agentic risks.

6. Measure the cost and reliability of individual skills and scenarios to establish sustainable project usage limits.

7. Create reproducible tests, demonstrations, benchmark results, and educational materials for the OWASP community.

8. Document safe and transparent practices for using LLMs in authorized security-testing workflows.

## Model Selection

The project has not committed to a specific model or provider.

Model selection will remain vendor-neutral and will be based on:

- Suitability for security analysis.
- Support for structured outputs and tool use.
- Reliability under repeatable test conditions.
- Cost per successful test.
- Availability of usage limits and audit records.
- Data-handling and retention options.
- Availability of nonprofit discounts or donated credits.
- Ability to reproduce and document test configurations.
- Value of testing more than one model or model class.
- Compatibility with HACTU8’s provider-neutral architecture.

The project may use:

- Lower-cost models for routine test execution.
- Reasoning models for complex security analysis.
- Coding models for test and skill development.
- Multiple models for reproducibility and comparative evaluation.
- Local models or deterministic test doubles when external API access is unnecessary.

Before purchasing API usage, the project will determine whether OWASP already provides an applicable shared service. It will also investigate nonprofit pricing, sponsored credits, donated usage, and direct vendor payment.

Selected providers, models, configurations, and costs will be documented in project records and outcome reports.

## Deliverables

The funded work is expected to produce:

- New or improved LLM-enabled HACTU8 security skills.
- Repeatable tests for vulnerable and hardened target configurations.
- A provider-neutral model integration interface.
- Structured records of model configurations, test inputs, outputs, evidence, and resource consumption.
- HACTU8 integrations with selected AgenticGoat scenarios.
- At least one end-to-end demonstration of a HACTU8 skill testing an intentionally vulnerable LLM or agentic scenario.
- Machine-readable evidence showing whether tested attacks succeeded, failed, were blocked, or were inconclusive.
- Cross-model evaluations for selected security scenarios.
- Documentation describing model-selection criteria, observed limitations, safety controls, and cost considerations.
- A final summary of API usage, funds consumed, deliverables completed, and lessons learned.
- Open-source code, tests, and documentation released through OWASP HACTU8.

## Proposed Budget

| Activity | Maximum Amount |
| ---------- | ----------: |
| HACTU8 skill development and debugging | $750 |
| AgenticGoat vulnerable and hardened scenario testing | $600 |
| Cross-model evaluation and reproducibility testing | $500 |
| Security-control and adversarial testing | $350 |
| Demonstrations, documentation, and release validation | $200 |
| Controlled contingency for model or pricing changes | $100 |
| **Total** | **$2,500** |

The allocation represents maximum planned spending by activity. Reasonable adjustments between activities may be made within the approved total when necessary to complete the stated deliverables, subject to OWASP approval conditions.

Unused funding will not be spent merely to exhaust the grant.

## Spending Controls

Funds will be consumed incrementally as development and testing milestones are reached.

The project will use:

- A total spending limit of $2,500.
- Provider-side budget limits and alerts where available.
- Per-test limits on tokens, model calls, tool calls, duration, and retries.
- Separate usage records for development, testing, demonstrations, and benchmarks.
- Lower-cost models when they satisfy the test requirements.
- Local models or deterministic test doubles when external API access is unnecessary.
- Prompt or response caching when permitted and appropriate.
- Periodic review of cost per scenario and cost per successful result.
- Suspension of testing if usage cannot be attributed to approved project work.
- Review of remaining funds before each new evaluation phase.

## Excluded Expenses

Grant funds will not be used for:

- Personal AI subscriptions.
- Unrelated experimentation.
- Production workloads.
- Unauthorized offensive activity.
- Hardware.
- Travel.
- Contributor compensation.
- Client or employer work.
- Services already provided by OWASP.
- Indefinite subscriptions or automatic renewals.
- Usage beyond the approved grant period.
- Purchases made before written approval.

## Project Milestones

### Milestone 1: Model Integration and Cost Controls

Target period: Months 1–3

Deliverables:

- Provider-neutral model interface.
- Initial model-selection criteria.
- API credential-handling guidance.
- Per-test resource budgets.
- Usage and cost attribution.
- Deterministic model or test-double support.
- Initial LLM-assisted HACTU8 skill.

Maximum planned expenditure: $500.

### Milestone 2: Targeted System Integration

Target period: Months 3–6

Deliverables:

- HACTU8 integration with selected vulnerability scenarios.
- Vulnerable and hardened test profiles.
- Machine-readable evidence collection.
- Repeatable prompt-injection, disclosure, excessive-agency, or memory-poisoning tests.
- Initial end-to-end demonstration.

Maximum cumulative expenditure: $1,250.

### Milestone 3: Cross-Model and Security Evaluation

Target period: Months 6–9

Deliverables:

- Comparative evaluation of selected models or model classes.
- Reliability and cost measurements.
- Adversarial testing of HACTU8’s LLM integration.
- Evaluation of prompt injection, unsafe tool use, hallucinated findings, and resource-consumption controls.
- Documented limitations and mitigation recommendations.

Maximum cumulative expenditure: $2,000.

### Milestone 4: Documentation and Release

Target period: Months 9–12

Deliverables:

- Published HACTU8 skills and tests.
- Reproducible demonstration materials.
- Model-selection and safe-usage documentation.
- Cost and usage summary.
- Final grant outcome report.
- Roadmap for continued LLM integration.

Maximum cumulative expenditure: $2,500.

## Security and Data Handling

Only authorized test targets and synthetic, project-controlled, or approved public data will be used.

The project will not submit the following to model providers:

- Production credentials.
- Personal information.
- Confidential client or employer information.
- Proprietary source code without authorization.
- Data obtained from unauthorized targets.
- Secrets unrelated to controlled test scenarios.

API credentials will be stored securely. They will not be committed to source control, embedded in test artifacts, included in container images, or published in reports.

LLM outputs will be treated as untrusted. HACTU8 will apply deterministic validation, scoped tool permissions, resource limits, execution logging, and human oversight before consequential actions are performed.

Tests involving exploitation will run only against systems for which the project has explicit authorization, including intentionally vulnerable local targets such as AgenticGoat.

## Expense Policy Compliance

This request seeks advance approval before OWASP or any project contributor incurs an expense.

Because the requested amount exceeds $250, the request will include approval from two OWASP HACTU8 project leaders, or from one project leader and the relevant OWASP committee when applicable.

The project is submitting this request through OWASP’s grant or pre-approval process. The project will not assume that a personally purchased service will be reimbursed without written advance approval.

Before selecting a provider, the project will:

- Determine whether OWASP offers an applicable shared service.
- Investigate nonprofit discounts, donated credits, and sponsorship.
- Determine whether direct vendor payment is preferred.
- Obtain approval for any periodic or recurring service.
- Avoid committing OWASP beyond the approved amount or service period.
- Confirm the required invoice, receipt, and payment process.

The project will retain:

- Written approval records.
- Itemized invoices or receipts.
- Provider usage statements.
- Evidence of payment when reimbursement is authorized.
- Required payment instructions.
- A short explanation connecting each expense to OWASP HACTU8.
- Records allocating usage to the approved milestones.

If reimbursement is authorized, the reimbursement request will be submitted through the OWASP Foundation ticketing system within 60 days of the expense.

The project acknowledges that expense information, excluding payment instructions, may appear in OWASP’s public accounting reports.

This request is intended to follow the current [OWASP Expense Policy](https://policy.owasp.org/operational/expense-reimbursement). Written OWASP approval and grant conditions will control if any part of this request conflicts with current policy or procedures.

## Success Measures

The grant will be considered successful when:

- HACTU8 can execute multiple repeatable LLM-assisted security-testing workflows.
- At least one workflow is tested against vulnerable and hardened target configurations.
- Tests produce machine-readable evidence instead of relying only on narrative model output.
- Vulnerable, hardened, failed, and inconclusive outcomes can be distinguished.
- Model calls and costs can be attributed to individual skills, scenarios, or demonstrations.
- Selected models or model classes have been compared for reliability, security, and cost.
- Project documentation identifies the models tested, limitations observed, controls applied, and funds consumed.
- Resulting code, tests, demonstrations, and documentation are released through OWASP HACTU8.
- Total spending remains within the approved $2,500 limit.
- A final usage and outcome report is provided.

## Benefit to OWASP

This grant will remove a practical barrier to community development while keeping LLM experimentation bounded, incremental, documented, and accountable.

The work will help OWASP HACTU8 establish safe, economical, and transparent practices for using LLMs in security testing. It will produce reusable skills, test scenarios, evidence formats, benchmarks, and educational materials that can benefit developers, security professionals, researchers, educators, and other OWASP projects.

The integration with AgenticGoat will also give the OWASP community a practical way to study AI vulnerabilities directly and then evaluate security tools such as HACTU8 against known, measurable weaknesses.

## Approval

Project leader:

Mark Roxberry  
mark.roxberry@owasp.org  
@owasprox

Second project leader or relevant committee approver:

Name: ______________________________  
OWASP email: _______________________  
GitHub username or role: ____________  
Approval date: ______________________