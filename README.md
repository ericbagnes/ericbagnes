# Eric Bagnes

Founder of [DigiPrime](https://digiprime.ai) — AI automation systems for small businesses — and of Digitize Services, a virtual-assistant staffing agency. I design and build agentic operations systems: the kind that read an inbound message, decide what it actually needs, hand the deterministic parts to code, and only route judgment calls to a model where judgment is genuinely required.

## Featured builds

**[agentic-ops-os](https://github.com/ericbagnes/agentic-ops-os)** — a working, end-to-end agentic operations pipeline, built as a case study rather than a slide deck. Inbound message → classification → knowledge-base retrieval → drafted reply → deterministic risk/approval gate → status tracking → audit log → eval suite → analytics dashboard. Runs against synthetic data with zero API spend (`MOCK_LLM=true`) — the architecture is real, and it runs end to end. CI runs the full pipeline on every push.

**[digiprime-landing](https://github.com/ericbagnes/digiprime-landing)** — source for [digiprime.ai](https://digiprime.ai), the live site: a Cloudflare Worker serving the landing page, case studies, and a HubSpot-integrated contact form.

## How I build

I use a framework I call **WAT** — Workflows, Agents, Tools:

- **Workflows** — plain-language SOPs defining what "done" looks like and how to handle edge cases.
- **Agents** (Claude Code / Codex) — read the workflow, decide what to run and in what order, ask when something's ambiguous.
- **Tools** — deterministic scripts that do the actual API calls, DB writes, and file operations. Anything that can be a script isn't left for a model to improvise at runtime.

The premise: every step a model handles end-to-end compounds its error rate. Scope the model to judgment calls, push everything else into code, and the system gets *more* reliable as it grows — not less.

## What I work with

Agentic systems design · Python · Claude Code / Codex · n8n · Zapier — wired into real integrations: HubSpot, Brevo, Calendly, Telegram, Slack, the LinkedIn API, Cloudflare.

## Get in touch

[digiprime.ai](https://digiprime.ai)
