# Eric Bagnes

I build AI-powered business systems with Claude Code, Codex, Python, JavaScript and APIs. I turn operating problems into workflows with clear permissions, reliable state, failure handling and evidence that the output is correct.

Founder of [DigiPrime](https://digiprime.ai), focused on AI automation and Cybersecurity. Based in the Philippines and working remotely.

## Explore the builds

**[AI systems portfolio — start here](https://github.com/ericbagnes/ai-systems-portfolio)**

A plain-English guide to what I built, what it does, what I verified and its current limits. Includes runnable source and tests for an offline security assessment engine, retention analytics, reliable workflow state, request controls and secret publication safeguards.

| Project | What it does | Evidence |
|---|---|---|
| [Agentic Operations OS](https://github.com/ericbagnes/agentic-ops-os) | Routes incoming messages through classification, retrieval, drafted responses, deterministic approval rules and tracked outcomes. | Runnable synthetic pipeline, evaluation harness, audit trail and dashboard. Mock evaluations are not live-model benchmarks. |
| [Security assessment engine](https://github.com/ericbagnes/ai-systems-portfolio/tree/main/apps/digiprime-security-assessor) | Converts scoped offline evidence into prioritized findings and coverage-aware retests. | Python CLI, fictional fixtures, negative-case tests and HTML/JSON reports. No active scanning. |
| [Retention analytics](https://github.com/ericbagnes/ai-systems-portfolio/blob/main/docs/retention.md) | Finds email journeys needing investigation while keeping currencies and periods separate. | Deterministic metrics and planted-signal tests on synthetic records. No claimed customer revenue lift. |
| [Workflow reliability](https://github.com/ericbagnes/ai-systems-portfolio/blob/main/docs/reliability.md) | Preserves concurrent updates and blocks automatic retries after uncertain sends. | Atomic file writes, process locks, SQLite receipts and failure tests. |
| [Website request security](https://github.com/ericbagnes/ai-systems-portfolio/blob/main/docs/web-security.md) | Rejects hostile origins, malformed bodies and excessive requests before integrations. | Stream-limit and fail-closed rate-limiter tests. |
| [DigiPrime website](https://digiprime.ai) | Public service pages, engineering case studies and business inquiry flows. | [Earlier source snapshot](https://github.com/ericbagnes/digiprime-landing); current production has evolved beyond that snapshot. |

## What I can take ownership of

- Translate an ambiguous business process into scoped requirements and an implementation.
- Build integrations, deterministic data processing, workflow state and reporting.
- Coordinate work with Claude Code and Codex, then review and test the result.
- Add human approval, least-privilege boundaries, retries, diagnostics and recovery behavior.
- Explain what a system can do, what evidence supports it and what remains unverified.

## More engineering examples

[Automation monitoring and independent watchdog](https://digiprime.ai/case-studies/self-healing-monitoring/) · [KPI reporting](https://digiprime.ai/case-studies/kpi-reporting/) · [Lead intake](https://digiprime.ai/case-studies/n8n-lead-intake/) · [Claude Code and Codex collaboration](https://digiprime.ai/case-studies/claude-codex-collaboration/)

These include internal engineering work and clearly labeled demonstrations. Private client data, credentials, operating state and private repository history stay private. Public test results describe the published code and fixtures, not a blanket guarantee about production systems.

## How I build

**Workflows, Agents, Tools (WAT):** workflows define the task and completion criteria; agents coordinate bounded judgment; deterministic tools perform API calls, calculations and state changes. I verify outputs and adverse cases, rather than treating a successful exit code as proof that the business task is complete.

[Visit DigiPrime](https://digiprime.ai) · [Review the portfolio](https://github.com/ericbagnes/ai-systems-portfolio)
