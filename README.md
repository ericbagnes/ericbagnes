# Eric Bagnes

I design, build and operate software that puts AI to work with tests, human approval and clear security boundaries. Based in the Philippines, working remotely.

| Area | Tools I build with |
|---|---|
| Languages | Python, Go, JavaScript |
| AI engineering | Claude API, Claude Code, Codex, agent workflows, retrieval, evaluation cases |
| Cloud and data | Cloudflare Workers and Durable Objects, SQLite, Docker |
| Delivery and security | GitHub Actions, pull request reviews, secret scanning, dependency gates |
| Integrations | HubSpot, Gmail and Google APIs, Brevo, Telegram |

## Now building: Nexa Interconnect

Lead developer on a Bison Wireless project: self-hosted software, written in Go, that lets a data center connect its sites and offer customers "upload, run an approved task, download" on its own machines.

**Status (January 2027): built and tested in a lab, not yet in production or for sale.**

- **Working in the lab:** sign in with a second step, customer portal, operator console, guided site setup, signed releases and upgrades, email alerts and an audit log.
- **Security work:** my own review plus an AI-assisted review, with reproduced findings fixed and covered by regression tests. This is not an independent audit.

**Why it is waiting**

1. **Real server trial.** Testing so far runs in containers on one laptop. Rented servers at separate sites need a hosting budget.
2. **Resilience.** A second control server still has to be built and tested.
3. **Outside checks.** An independent security review and legal terms come before any paying customer.

**[Read the Nexa Interconnect case study](https://digiprime.ai/case-studies/nexa-interconnect/)**, with screens from the lab build.

The source is private. I am happy to walk through the design and engineering decisions in an interview.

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
| **Scheduled security verification** | Recurring checks of credential exposure, sensitive-file permissions, dependency findings and command-audit records, with findings routed for human review. [Security verification case study](https://digiprime.ai/case-studies/security-verification/). An alert-only audit of the internal automation environment. |
| **Credential-leak and publication prevention** | Checksum-pinned secret scanning of staged content and reachable Git history, forbidden private paths, active commit/push hooks and recurring GitHub checks. Scanner failures block publication. [Published safeguards](SECURITY.md) · [Runnable engineering controls](https://github.com/ericbagnes/ai-systems-portfolio/blob/main/docs/engineering-controls.md). |
| **OAuth validation and safe diagnostics** | Stored-token scope validation and explicit revoked/missing-credential handling for unattended jobs; sanitized Telegram API errors and token-redacted monitoring alerts. [Authentication failure and repair](https://digiprime.ai/case-studies/email-automation/). |
| **Website and API security controls** | Origin/type validation, streaming request-size limits, fail-closed rate limiting, security headers and per-page script hash allowlists. [Request-control source and tests](https://github.com/ericbagnes/ai-systems-portfolio/blob/main/docs/web-security.md) · [Live website](https://digiprime.ai). |
| **Encrypted backup and recovery** | Scheduled restic backups to private Cloudflare R2 storage, integrity checks and fixed-sample restore drills with content comparison and private evidence receipts. Off-device storage and sampled recovery have been exercised; whole-account/device-loss recovery still depends on independent credential custody. |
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
| AI-agent execution-control hardening | Sender restrictions, command checks, lockdown, execution limits and adversarial regression cases for a shell-capable agent. | [Security case study](https://digiprime.ai/case-studies/security-verification/). Implemented and tested controls; the live model-driven shell loop remains unverified, and text command filtering is not OS isolation. |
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

I combine **software engineering, AI engineering and Cybersecurity** throughout design, implementation, release and operation. I scale the process to the consequences: a small reversible change needs a focused check; persistent data, permissions and external actions need explicit failure and recovery behavior.

| Discipline | Practices I apply |
|---|---|
| **Software engineering** | Define requirements and observable acceptance criteria; trace the user journey, API contracts and data ownership; separate responsibilities and reuse existing components. Implement small changes through Git branches and pull requests. Use focused unit, integration and user-journey checks, including invalid input, concurrency, partial failure and recovery. Debug from a reproduced cause and retain regression checks. |
| **AI engineering** | Give models bounded classification, retrieval or drafting tasks; keep permissions, state changes and approval in deterministic code. Validate structured outputs and treat email, retrieved content and model responses as untrusted. Maintain labeled evaluation cases and prompt versions; record model-call metadata where instrumented. Use execution/token/spend limits where implemented, and distinguish synthetic/mock checks from real-model quality evidence. |
| **Cybersecurity engineering** | Map identities, sensitive data and trust boundaries before implementation. Enforce server-side authorization, least privilege and client separation; reject invalid input and fail closed when required security configuration is missing. Keep credentials out of source and logs, review dependencies, test bypass attempts and compromised-model behavior, and plan backup, recovery and escalation. |

**My delivery loop:** scope and acceptance → design and threat boundaries → implementation and review → verification → release and operational follow-up.

- **Design for external failures:** preserve accepted records, bound retries and use durable claims/receipts where needed. Reconcile an uncertain send before another attempt; local deduplication alone cannot guarantee exactly-once delivery by a provider.
- **Make checks meaningful:** use expected outcomes independent of the implementation and inspect failure paths. CI, type checks and dependency gates cover their configured scope; a green check does not establish whole-system correctness.
- **Verify the actual result:** distinguish passing tests, merged code, deployed behavior, provider acceptance and the user's completed outcome. Record remaining gaps and provide diagnostics, monitoring and recovery appropriate to the system.
- **Use AI with engineering ownership:** Claude Code and Codex assist implementation and review. I inspect generated code, question API and dependency assumptions, and verify outputs before relying on them.

My working method draws on [IEEE SWEBOK](https://www.computer.org/education/bodies-of-knowledge/software-engineering), selected [NIST SSDF](https://csrc.nist.gov/pubs/sp/800/218/final) practices and [OWASP ASVS](https://asvs.owasp.org/) guidance. These are references for risk-based engineering, not claims of certification or full standards conformance.

**Workflows, Agents, Tools (WAT)** organizes execution within that lifecycle: workflows define the task and completion criteria; agents coordinate bounded judgment; deterministic tools perform API calls, calculations and state changes.

[Visit DigiPrime](https://digiprime.ai) · [Review the portfolio](https://github.com/ericbagnes/ai-systems-portfolio)
