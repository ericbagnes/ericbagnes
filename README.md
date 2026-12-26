# Eric Bagnes

I build and operate AI-powered business systems with Python, JavaScript, APIs, Claude Code and Codex. My shipped work includes an SEO-optimized website and publishing pipeline, website-to-CRM intake, cloud email acknowledgments, booking integration, approved email workflows, campaign reporting and automation monitoring.

Founder of [DigiPrime](https://digiprime.ai), focused on AI automation and Cybersecurity. Based in the Philippines and working remotely.

**[Review my systems portfolio](https://github.com/ericbagnes/ai-systems-portfolio)** · **[Read the engineering case studies](https://digiprime.ai/case-studies/)**

## Systems I have shipped and operated

These systems support my own business and personal operations, processing real records and performing real actions. The descriptions summarize implemented work and recorded operating evidence, rather than a fresh health check of every integration. Synthetic demonstrations are identified separately below.

| System | What I built and operated |
|---|---|
| **SEO-optimized website** | Cloudflare-hosted service pages, case studies and inquiry forms with page-specific metadata, canonical URLs, structured data, internal links, crawl directives and sitemap management. [Live website](https://digiprime.ai) · [Earlier source and SEO notes](https://github.com/ericbagnes/digiprime-landing). |
| **Scheduled SEO content publishing** | Reviewed article queue, source checks, scheduled releases, SEO/link validation, deployment, live verification, sitemap updates and Google Search Console submission/status checks. [Published Insights](https://digiprime.ai/insights/). Releases reviewed drafts from a finite queue; indexing and ranking are separate outcomes. |
| **Website lead intake and CRM handoff** | Validated forms, HubSpot contact creation/update, preserved progress, source attribution and owner notifications. Saved inquiries survive notification failures. [Lead intake case study](https://digiprime.ai/case-studies/n8n-lead-intake/). Current intake runs in Cloudflare Workers. |
| **Cloud email acknowledgments** | Persistent Durable Object delivery queues and Brevo integration, recovery checks, bounded failure handling and provider receipts saved before CRM updates. Recorded inbox verification; independent of the local Mac. [Lead intake context](https://digiprime.ai/case-studies/n8n-lead-intake/). |
| **Segment-specific inquiry workflows** | Dental inquiries create CRM tasks and tailored acknowledgments; post-quantum security inquiries receive relevant preparation information. Both include a discovery-call booking link, with recorded inbox verification. [Dental business inquiry page](https://digiprime.ai/dental/); no patient intake. |
| **Discovery-call booking integration** | Calendly links in emails and outreach, plus OAuth-based retrieval of events/invitees matched by email to contacts in a journey dashboard. [Booking page](https://calendly.com/eric-bagnes/30min). Integrates Calendly; automatic booking-to-HubSpot timeline sync is not implemented. |
| **Human-approved email replies** | AI-assisted drafting, Telegram approve/edit/skip queue, deterministic send authorization and threaded Gmail replies. [Email case study](https://digiprime.ai/case-studies/email-automation/) includes live-testing bugs and fixes. Model drafting depends on provider availability. |
| **Outbound email and campaign reporting** | Prospect research/enrichment, reviewed copy, real Brevo sends, receipts, engagement checks, reply/opt-out handling and Sheet-based A/B reporting. Approval and tracking capabilities vary by campaign. Earlier promotional nurture follow-ups are currently disabled; inquiry acknowledgments are separate. |
| **Job-search operations** | Email-alert parsing, Telegram digests, confirmed-application logging and reply approval queues. [Email workflow and tracker case study](https://digiprime.ai/case-studies/email-automation/). Presents job links rather than automatically submitting applications. |
| **Automation monitoring and recovery** | Checks schedules, processes and output freshness; performs bounded repairs and escalates failures. Includes an independently scheduled watchdog. [Monitoring case study](https://digiprime.ai/case-studies/self-healing-monitoring/). Local schedules depend on the Mac and user session. |
| **Security verification and publication safeguards** | Scheduled credential/dependency checks, sanitized errors/alerts and fail-closed secret scanning before commits/pushes. [Publication safeguards](SECURITY.md) · [Engineering controls](https://github.com/ericbagnes/ai-systems-portfolio/blob/main/docs/engineering-controls.md). |
| **Owner operations console** | Owner-only automation, security, backup and lead summaries from sanitized snapshots, with stale-data indicators. Private operational data and the console are not exposed as a public demo. |

**Separate business: Digitize Services.** I also built and operated deterministic daily/weekly KPI reporting from the agency's client Sheet to Slack, explicitly marking missing metrics. [KPI reporting case study](https://digiprime.ai/case-studies/kpi-reporting/). Agency records stay separate from DigiPrime records; this is not a claim of automation-caused revenue growth.

## Deployed application and runnable engineering builds

**[AI systems portfolio — start here](https://github.com/ericbagnes/ai-systems-portfolio)**

A plain-English guide to what I built, what it does, what I verified and its current limits. Includes runnable source and tests for an offline security assessment engine, retention analytics, reliable workflow state, request controls and secret publication safeguards.

| Project | What it does | Evidence |
|---|---|---|
| [DigiPrime Command Center](https://app.digiprime.ai/) | Cloud-hosted member workspaces, email/CRM workflow foundation, approvals, usage controls and a fictional dental CRM. | [Application source and tests](https://github.com/ericbagnes/ai-systems-portfolio/tree/main/apps/digiprime-command-center). Provider adapters are implemented; real Google authorization, merchant configuration and human sign-in acceptance remain outstanding in the published record. |
| [Agentic Operations OS](https://github.com/ericbagnes/agentic-ops-os) | Routes incoming messages through classification, retrieval, drafted responses, deterministic approval rules and tracked outcomes. | Runnable synthetic pipeline, evaluation harness, audit trail and dashboard. Mock evaluations are not live-model benchmarks. |
| [Security assessment engine](https://github.com/ericbagnes/ai-systems-portfolio/tree/main/apps/digiprime-security-assessor) | Converts scoped offline evidence into prioritized findings and coverage-aware retests. | Python CLI, fictional fixtures, negative-case tests and HTML/JSON reports. No active scanning. |
| [Retention analytics](https://github.com/ericbagnes/ai-systems-portfolio/blob/main/docs/retention.md) | Finds email journeys needing investigation while keeping currencies and periods separate. | Deterministic metrics and planted-signal tests on synthetic records. No claimed customer revenue lift. |
| [Workflow reliability](https://github.com/ericbagnes/ai-systems-portfolio/blob/main/docs/reliability.md) | Preserves concurrent updates and blocks automatic retries after uncertain sends. | Atomic file writes, process locks, SQLite receipts and failure tests. |
| [Website request security](https://github.com/ericbagnes/ai-systems-portfolio/blob/main/docs/web-security.md) | Rejects hostile origins, malformed bodies and excessive requests before integrations. | Stream-limit and fail-closed rate-limiter tests. |
| [The Hustle Plan](https://github.com/ericbagnes/ai-systems-portfolio/blob/main/docs/hustle-plan.md) | Expo/React Native and Supabase app with a quiz, recommendations and a roadmap. | Published implementation excerpts and tests. Mobile app unreleased; the curated export alone is not a complete build. |

## What I can take ownership of

- Translate an ambiguous business process into scoped requirements and an implementation.
- Build SEO-optimized websites, publishing workflows, CRM intake, email integrations and booking handoffs.
- Build integrations, deterministic data processing, workflow state and reporting.
- Coordinate work with Claude Code and Codex, then review and test the result.
- Add human approval, least-privilege boundaries, retries, diagnostics and recovery behavior.
- Explain what a system can do, what evidence supports it and what remains unverified.

## More engineering examples

[Automation monitoring and independent watchdog](https://digiprime.ai/case-studies/self-healing-monitoring/) · [KPI reporting](https://digiprime.ai/case-studies/kpi-reporting/) · [Lead intake](https://digiprime.ai/case-studies/n8n-lead-intake/) · [Claude Code and Codex collaboration](https://digiprime.ai/case-studies/claude-codex-collaboration/)

These include internal engineering work and clearly labeled demonstrations. Private client data, credentials, operating state and private repository history stay private. Public test results describe the published code and fixtures, not a blanket guarantee about production systems.

## How I build

I work in small, reviewable changes: define acceptance criteria, inspect the implementation, build, test success and failure cases, review the diff and verify actual output. Deployment, provider acceptance and the completed user outcome are separate checks.

**Workflows, Agents, Tools (WAT)** is my local execution structure: workflows define the task and completion criteria; agents coordinate bounded judgment; deterministic tools perform API calls, calculations and state changes. It supports the development lifecycle rather than replacing design, testing or security review.

[Visit DigiPrime](https://digiprime.ai) · [Review the portfolio](https://github.com/ericbagnes/ai-systems-portfolio)
