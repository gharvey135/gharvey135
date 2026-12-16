# Georgia Harvey

Solutions architect, FDE, solutions engineer, enterprise integrations. Eight years embedding myself in the workflow, end to end: discovery, architecture, build, launch, and the handoff that makes them stick. I also co-operated two venues, which is why several repos here reconcile reservations, POS checks, and HR paperwork instead of todo lists.

Portfolio: [georgia-sa-portfolio.vercel.app](https://georgia-sa-portfolio.vercel.app)  ·  [LinkedIn](https://www.linkedin.com/in/georgia-harvey/)  ·  Email: gharvey135@gmail.com

## Start here

| Repo | What it is | Stack | Proof |
| --- | --- | --- | --- |
| [venue-integration](https://github.com/gharvey135/venue-integration) | Reservations-to-POS reconciliation for a nightclub group: TableList reservations matched to Union and Toast checks with an explainable scoring engine; table minimums, no-shows, revenue by section, deposit reconciliation. In use at my venues. | TypeScript, Node 22, SQLite, zero runtime deps | 117 offline tests, `npm run demo` runs the whole pipeline on a recorded night |
| [venue-spend-demo](https://github.com/gharvey135/venue-table-spend-demo) | Which bottle-service tables hit their minimum on a business date, and what they ordered. Walks Toast orders to checks to selections and groups by table, because the POS Shift Review screen cannot answer the question; every money identity verified against the API. Public version of a nightly tool I run at my venues. [Live demo](https://gharvey135.github.io/venue-table-spend-demo/), [case study](https://github.com/gharvey135/venue-table-spend-demo/blob/main/docs/case-study.md). | Python, one dependency | 41 tests, synthetic Toast-shaped fixture, `python -m table_spend.table_spend 20260904` runs with zero setup |
| [integration-patterns](https://github.com/gharvey135/integration-patterns) | Seven primitives every enterprise integration needs, written once with the edge cases as tests: webhook verification, idempotency keys, retry with backoff, token-bucket rate limiting, pagination, circuit breaker, transactional outbox. | TypeScript, zero runtime deps | 75 tests, each module documents the production incident it prevents |
| [api-contract-diff](https://github.com/gharvey135/api-contract-diff) | CLI that diffs two OpenAPI specs and classifies every change as breaking, warning, or info. Exits non-zero on breaking changes so it can gate a release. Built because unannounced breaking changes were my top escalation source as a TAM. | Python, one dependency | 17 breaking rules, 50 tests |
| [data-underwriting-example](https://github.com/gharvey135/data-underwriting-example) | Five-stage address intelligence pipeline for insurance underwriting: verification, geocoding, persistent location IDs, location risk enrichment, LLM risk narratives, and a VP-facing impact summary. Demo exercise for a fictional carrier, run against a live commercial location-data API. | Python | 466 of 500 dirty addresses confirmed with zero manual review, 53 tests |
| [hr-compliance-automation](https://github.com/gharvey135/hr-compliance-automation) | Weekly HR/TABC compliance tracker: scanned documents in Dropbox become a one-row-per-employee snapshot in Google Sheets plus expiry alerts. Production for about 70 employees and 20 contractors across two venues; this is the de-identified version. [Live demo](https://gharvey135.github.io/hr-compliance-automation/), [case study](https://github.com/gharvey135/hr-compliance-automation/blob/main/docs/case-study.md). | Python, Google Apps Script, scheduled Claude task | 53 tests, sample roster is synthetic |
| [solutions-playbooks](https://github.com/gharvey135/solutions-playbooks) | The documents I actually use across an engagement: discovery question bank with red-flag answers, scoping worksheet, ADRs, design doc, runbook, UAT plan, handoff checklist, escalation playbook, EBR outline, LLM workflow scoping, a case-study framework, and the standard I hold portfolio builds to. | Markdown | 13 docs, one consistent worked example end to end |

## AI deployment builds

Each one opens with the problem, ships a results table that includes the cases that fail, and has a security note and a limitations section.

| Repo | What it is | Stack | Proof |
| --- | --- | --- | --- |
| [engagement-mcp](https://github.com/gharvey135/engagement-mcp) | MCP server that builds one engagement brief from GitHub, Notion and Postgres, and keeps answering when a source is rate-limited or down. Role-based access, also packaged as an agent skill. [Decision record](https://github.com/gharvey135/engagement-mcp/blob/main/docs/adr-001-partial-results-when-a-source-fails.md). | Python, MCP SDK | 97 tests, fault matrix for every source and failure mode |
| [venue-ops-mcp](https://github.com/gharvey135/venue-ops-mcp) | MCP server over venue-integration's reconciled data, so an owner can ask "which tables missed their minimum Friday?" in plain English. Read-only, bounded outputs. | TypeScript, MCP SDK, SQLite | 79 tests, 21/23 eval answers correct, both misses explained |
| [guest-inbox-routing-evals](https://github.com/gharvey135/guest-inbox-routing-evals) | Eval set for routing a venue group's guest inbox with Claude: written definition of correct, 50 labelled cases including safety, chargeback and injection cases. Three prompt versions, each run three times. | Python, Claude API | Urgent recall 87% to 100%, one self-inflicted regression found and fixed, 68 tests |
| [ci-fix-agent](https://github.com/gharvey135/ci-fix-agent) | Coding agent that turns a failing CI run into a verified fix or a written diagnosis. Guardrails block test edits, CI tampering and secrets reaching the model. | Python, Claude API | 101 tests, 12-case benchmark with and without guardrails |
| [agent-tool-gateway](https://github.com/gharvey135/agent-tool-gateway) | Policy gateway between AI agents and business APIs: scoped tools, human approvals, PII redaction, idempotency, hash-chained audit log. | Python, FastAPI | 102 tests, 41/44 attack scenarios handled, 3 gaps named |
| [llm-gateway](https://github.com/gharvey135/llm-gateway) | One internal endpoint in front of every LLM call: virtual keys, routing, fallback, caching, per-team budgets. | Python, FastAPI | 89 tests, 92% availability vs 69% direct under injected outages |
| [rag-grounded-citations](https://github.com/gharvey135/rag-grounded-citations) | Policy Q&A where every sentence cites its exact source span or is dropped; refuses when unsupported, ignores superseded versions. | Python, Claude API | 48 tests, verifier caught 274/274 planted bad answers |
| [exec-assistant-mcp](https://github.com/gharvey135/exec-assistant-mcp) | MCP server over Gmail, Calendar and Slack for an exec's chief of staff: morning brief, scheduling, triage. Writes are drafts until confirmed. | Python, MCP SDK | 64 tests, 5/5 injection attempts blocked |
| [api-gateway-middleware](https://github.com/gharvey135/api-gateway-middleware) | Multi-tenant quotas and API versioning with deprecation headers, so one tenant can't degrade the rest and v1 callers are found before sunset. | TypeScript, Express, Redis | 65 tests, well-behaved tenants 25.6% to 100% success under a flood |

## Go-to's: 

Most common in my workflow: Python, TypeScript, REST and webhooks, Postgres and SQLite, APIs, Vercel, Solution Design Architecture.
