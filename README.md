# Georgia Harvey

Solutions architect, FDE, solutions engineer, enterprise integrations. Eight years embedding myself in the workflow, end to end: discovery, architecture, build, launch, and the handoff that makes them stick. I also co-operated two venues, which is why several repos here reconcile reservations, POS checks, and HR paperwork instead of todo lists.

My client work is either private or under NDA. What's public here is a glimpse into what I could share from professional projects to personal to builds for the two Austin venues I co-manage.

Ask me anything!

Portfolio: [georgia-sa-portfolio.vercel.app](https://georgia-sa-portfolio.vercel.app)  ·  [LinkedIn](https://www.linkedin.com/in/georgia-harvey/)  ·  Email: gharvey135@gmail.com


## Integrations and production systems

| Repo | What it is | Stack | Proof |
| --- | --- | --- | --- |
| [venue-integration](https://github.com/gharvey135/venue-integration) | Reservations-to-POS reconciliation for a hospitality group: TableList reservations matched to Union and Toast checks with an explainable scoring engine; table minimums, no-shows, revenue by section, deposit reconciliation. In use at my venues. | TypeScript, Node 22, SQLite, zero runtime deps | `npm run demo` runs the whole pipeline on a recorded night |
| [lobby-booking](https://github.com/gharvey135/lobby-booking) and [lobby-closeout-notifier](https://github.com/gharvey135/lobby-closeout-notifier) | Notifications for internal staff on table updates.
| [Live waitlist](https://lobby-booking.plain-wood-cd17.workers.dev/waitlist) waitlist for sold-out nights where clients can input prompted information to join the waitlist, the staff link enables staff to access in real time how long the client has been waiting (by the minute) and subsequent details. (sample), [write-up](https://github.com/gharvey135/venue-integration#running-in-production-at-the-lobby). | JavaScript, Cloudflare Workers, D1, TableList and Toast APIs | In use at the venue; fail-safe mock mode |
| [venue-table-spend-demo](https://github.com/gharvey135/venue-table-spend-demo) | Sales and bottle-service table minimums in live time reporting.  Public version of a nightly tool I run at my venues. [Live demo](https://gharvey135.github.io/venue-table-spend-demo/), [case study](https://github.com/gharvey135/venue-table-spend-demo/blob/main/docs/case-study.md). | Python, one dependency |
| [integration-patterns](https://github.com/gharvey135/integration-patterns) | Seven primitives every enterprise integration needs, written once with the edge cases as tests: webhook verification, idempotency keys, retry with backoff, token-bucket rate limiting, pagination, circuit breaker, transactional outbox. | TypeScript, zero runtime deps | Each module documents the production incident it prevents |
| [api-contract-diff](https://github.com/gharvey135/api-contract-diff) | CLI that diffs two OpenAPI specs and classifies every change as breaking, warning, or info. Exits non-zero on breaking changes so it can gate a release. Built because unannounced breaking changes were my top escalation source as a TAM. | Python, one dependency |
| [data-underwriting-example](https://github.com/gharvey135/data-underwriting-example) | Five-stage address intelligence pipeline for insurance underwriting: verification, geocoding, persistent location IDs, location risk enrichment, LLM risk narratives, and a VP-facing impact summary. Demo exercise for a fictional carrier, run against a live commercial location-data API. | Python |
| [hr-compliance-automation](https://github.com/gharvey135/hr-compliance-automation) | Weekly HR/TABC compliance tracker: scanned documents in Dropbox become a one-row-per-employee snapshot in Google Sheets plus expiry alerts. This is the de-identified version. [Live demo](https://gharvey135.github.io/hr-compliance-automation/), [case study](https://github.com/gharvey135/hr-compliance-automation/blob/main/docs/case-study.md). | Python, Google Apps Script, scheduled task |
| [solutions-playbooks](https://github.com/gharvey135/solutions-playbooks) | The documents I actually use across an engagement: discovery question bank with red-flag answers, scoping worksheet, ADRs, design doc, runbook, UAT plan, handoff checklist, escalation playbook, EBR outline, LLM workflow scoping, a case-study framework, and the standard I hold portfolio builds to. | Markdown |


## AI deployment builds

| Repo | What it is | Stack | Proof |
| --- | --- | --- | --- |
| [engagement-mcp](https://github.com/gharvey135/engagement-mcp) | MCP server that builds one engagement brief from GitHub, Notion and Postgres, and keeps answering when a source is rate-limited or down. Role-based access, also packaged as an agent skill. [Decision record](https://github.com/gharvey135/engagement-mcp/blob/main/docs/adr-001-partial-results-when-a-source-fails.md). | Python, MCP SDK | Fault matrix for every source and failure mode |
| [venue-ops-mcp](https://github.com/gharvey135/venue-ops-mcp) | MCP server over venue-integration's reconciled data, so an owner can ask "which tables had highest sales Friday?"| TypeScript, MCP SDK, SQLite |
| [guest-inbox-routing-evals](https://github.com/gharvey135/guest-inbox-routing-evals) | Eval set for routing a venue group's guest inbox: written definition of correct, 50 labelled cases including safety, chargeback and injection cases. Three prompt versions, each run three times. | Python, Claude API | Urgent recall 87% to 100%, one self-inflicted regression found and fixed |
| [model-eval-dashboard](https://github.com/gharvey135/model-eval-dashboard) | Which Claude model should run the guest-inbox router in production?| Python, Claude API | 
| [enterprise-sso-rbac](https://github.com/gharvey135/enterprise-sso-rbac) | OIDC and SAML sign-in for an internal app, IdP groups mapped to roles, deny-by-default authorization, hash-chained audit log. | Python, FastAPI |
| [sla-escalation-engine](https://github.com/gharvey135/sla-escalation-engine) | Spots support tickets about to breach SLA and escalates exactly once: business-hours clocks that pause on the customer, idempotent delivery across workers. | Python, FastAPI, SQLite |
| [ci-fix-agent](https://github.com/gharvey135/ci-fix-agent) | Coding agent that turns a failing CI run into a verified fix or a written diagnosis. Guardrails block test edits, CI tampering and secrets reaching the model. | Python, Claude API |
| [agent-tool-gateway](https://github.com/gharvey135/agent-tool-gateway) | Policy gateway between AI agents and business APIs: scoped tools, human approvals, PII redaction, idempotency, hash-chained audit log. | Python, FastAPI |
| [llm-gateway](https://github.com/gharvey135/llm-gateway) | One internal endpoint in front of every LLM call: virtual keys, routing, fallback, caching, per-team budgets. | Python, FastAPI |
| [rag-grounded-citations](https://github.com/gharvey135/rag-grounded-citations) | Policy Q&A where every sentence cites its exact source span or is dropped; refuses when unsupported, ignores superseded versions. | Python, Claude API |
| [exec-assistant-mcp](https://github.com/gharvey135/exec-assistant-mcp) | MCP server over Gmail, Calendar and Slack for an exec's chief of staff: morning brief, scheduling, triage. Drafts until confirmed. | Python, MCP SDK | 

## Go-to's

- **Languages:** Python, TypeScript
- **Integrations:** REST, webhooks, OpenAPI, OIDC/SAML
- **Data:** Postgres, SQLite, Redis
- **AI:** Claude API, MCP, evals
- **Deploy:** Cloudflare Workers + D1, Vercel
