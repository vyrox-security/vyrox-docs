# Roadmap

This roadmap is organised by capability, not by quarter. It tells a
reader what we are working on, what is committed, and what is on the
list but not started. It does not contain revenue targets, customer
counts, or aspirational SLA percentages. Those live in negotiated
contracts and internal planning, not in OSS docs.

The roadmap reflects the state of the codebase. Items move from
"planned" to "in flight" when a branch exists. They move from "in
flight" to "shipped" when the code is in `main` with tests. They
move from "shipped" to "stable" when they survive a quarter without
being reverted.

## Recently shipped

The two audits in May 2026 (private; the fixes are public) drove
sixteen blocker items that all shipped between 2026-05-21 and
2026-05-23. The list:

**P0 (audit 1, 2026-05-21):**

- Per-tenant webhook secrets for CrowdStrike and SentinelOne.
- Removal of the default-tenant fallback. Missing identifier now
  returns HTTP 400, no silent shared bucket.
- HTTP 503 on Redis enqueue failure with `Retry-After: 5`. The
  silent-drop bug is gone.
- Distinct `QueueUnavailable` exception on dequeue so the worker can
  apply exponential backoff instead of spinning on a dead connection.
- Token budget enforced before every LLM call. Exhausted tenants
  return MEDIUM/0.5 with `budget_exhausted` in the audit log.
- Redis-backed retry queue for failed Discord notifications. Tenant
  scoped dead-letter with two-week TTL. Backup notification path
  triggers at five dead-letter entries per hour.
- Deterministic JSON in the proxy client. Python and Rust now sign
  byte-identical payloads with `separators=(",", ":")` and
  `sort_keys=True`.
- Idempotency on Discord approval clicks. Alert status flips through
  `executing` so a concurrent click loses the race.
- Four new regression tests: cross-tenant isolation, HMAC round-trip,
  no-autonomous-containment static guard, replay-window enforcement.

**P0.5 (audit 2, 2026-05-23):**

- Discord Ed25519 verification on the bot `/interactions` endpoint.
  Anyone with the URL can no longer forge an Approve click.
- HMAC verification on the bot `/webhook` endpoint. The phishing
  pretext via fake embeds is closed.
- HMAC verification on the proxy `/audit/export` endpoint. Tenant
  data leak via query string is closed.
- SHA-256 hash chain on the Rust proxy audit log. The Python and
  Rust chains now agree on format. See `AUDIT_CHAIN.md`.
- Python audit chain survives process restart. Previously
  `__init__` reset to genesis; now it reads the last hash from
  today's log.
- Real `/onboard` Discord wizard. Generates a per-tenant webhook
  secret with `secrets.token_hex(32)`, persists `TenantCredential`,
  fires a signed synthetic alert through ingestion, refuses to mark
  the tenant active until the round-trip succeeds.
- `.env.example` rewritten with logical sections and every new
  variable documented.
- `Settings.effective_redis_url()` resolves the canonical `REDIS_URL`
  first and falls back to the legacy REST-style Redis variables. The
  worker refuses to start with no Redis URL.

## Shipped in v0.1.0 (2026-12-25)

v0.1.0 is the first release on the version line every Vyrox repo now
shares. It is a single coherent milestone: Vyrox closes the loop and
proves it. What shipped, in the order it was built:

- **Per-client evidence packs.** A generator over the existing SHA-256
  hash-chained audit log: for any tenant and date range, a report of every
  alert, verdict, approver, action, and result, with the hash links that
  prove the record was not altered. Secret redaction runs before any pack
  output. Quiet periods render as positive proof ("0 incidents, N alerts
  auto-closed benign, chain verified"), not empty tables. Packs carry a
  `format_version` and a signature over the chain head (public key at
  `vyrox.dev/.well-known/`).
- **Bundled offline verifier.** Each pack ships with a single-file
  open-source script that re-hashes the chain and checks the signature
  with no Vyrox dependencies. A pip-installable standalone package with a
  published schema follows once the pack format stabilises. (This
  supersedes the earlier "Rust binary verifier" item; the Python
  reference in `AUDIT_CHAIN.md` remains the spec.)
- **Real rollback.** Inverse actions on the proxy (un-isolate host,
  restore network) on the same HMAC + audit + rate-limit path as
  `/execute`. A failed rollback pages a human; it is never silent.
- **Postgres + org/tenant model + RBAC.** With a chain continuity check:
  the SQLite-era audit chain must verify end-to-end after migration.
- **Autonomy policy layer, default human approval.** A per-tenant,
  per-action-type policy that maps verdict, confidence, and action risk
  to auto-close, human-approval, or (gated off by default) auto-execute.
  The invariant, enforced by a truth-table test: at the default level, no
  input ever executes without a human.
- **Operational console.** A web interface: cross-tenant work queue,
  decision view with the explainable rationale, per-tenant autonomy
  controls, evidence export, audit search. With the admin app, it is
  the only product surface: every containment approval happens here.
- **Discord removed.** The Discord bot and the Discord notifier are
  gone from the code. Slack and email stay as notification-only
  channels that link back to the console.
- **Glass redesign.** The console, the admin app, and the landing page
  at vyrox.dev were rebuilt in a new glass visual design for this
  release.

Items from the old in-flight list that touch public contracts, and
where they landed:

- **Postgres migration.** Shipped. Postgres is the only runtime
  database; SQLite write contention is no longer the constraint.
- **Per-tenant secret encryption at rest.** Shipped. Tenant
  credentials are sealed with AES-256-GCM and the module fails closed.
- **Concurrent per-tenant triage.** Shipped. The worker processes
  tenants in parallel with bounded concurrency, so a slow triage on
  one tenant no longer blocks the rest.
- **Retry runner wired into worker startup.** Shipped. The notification
  retry queue drains in the background.
- **Streaming `/audit/export`.** Partly done. The proxy now streams the
  log from disk and keeps only the requesting tenant's entries, but the
  response is still one JSON array. Pagination or per-tenant shards
  come as pack volume grows.

## Next: v0.1.1, Endpoint Protection

The next release is v0.1.1, and it is the Endpoint Protection
milestone: Vyrox starts working on the endpoint itself, for clients
that do not run an EDR. It is also where the product moves from the
web console to a desktop app, which becomes where operators work.
Committed scope:

- **Wazuh support.** Endpoint telemetry and response through the
  unmodified Wazuh agent. Every response action still goes through
  human approval and the Rust proxy, with an inverse for rollback.
- **Device registry.** One record per enrolled device, per tenant.
- **Devices pages** in the console.
- **Desktop app.** Everything an operator does in the web console
  today moves here.
- **Vyrox agent.**

v0.1.1 gets its own plan. Items move into "Shipped" here when the code
is in `main` with tests.

## Planned, not started

Public-facing items only. The internal product roadmap covers more.

- **Programmatic API.** A REST API for tenants to fetch verdicts,
  audit entries, and statistics outside the operational console. OAuth2
  client credentials per tenant. Prerequisite for MSP integrations.
- **Standalone verifier package.** The bundled per-pack verify script
  (shipped in v0.1.0, above) extracted into a pip-installable package with a
  published pack schema and an explicit compatibility policy. A static
  binary build may follow.
- **EU data region.** Per-tenant `data_region` flag. Ingestion
  endpoint shard. No cross-region data flow. Required for any EU
  customer with a GDPR review.
- **Generic-vendor adapter at the route level.** Today the generic
  adapter's field map lives in `tenant_credentials.edr_api_key_encrypted`
  as a JSON string. That column should be split into a dedicated
  `field_map_json` column with a real schema.
- **Public OpenAPI spec.** The four ingestion routes and the two
  proxy routes documented in `API_REFERENCE.md`. Auto-generated
  from FastAPI on the public side; hand-written for the Rust proxy.
- **Monthly per-client proof report.** A recurring, brandable version
  of the evidence pack an MSSP can hand each client. Specified; build
  is triggered by the first design partner that wants it.

## Adapter coverage

| Vendor | Status | Notes |
|---|---|---|
| CrowdStrike Falcon | shipped | Detection events via HMAC-signed webhook. |
| SentinelOne | shipped | Streaming API via bearer token. |
| Microsoft Defender for Endpoint | shipped | Graph Security API `alertV2` via bearer (`clientState`). |
| Generic JSON webhook | shipped | Customer-mapped field map per tenant. |
| Sophos | planned | Native adapter, on demand. |
| Quick Heal / Seqrite | planned | Native adapter, on demand. |
| Trellix | planned | Native adapter, on demand. |
| Syslog (CEF / LEEF) | planned | Separate service that converts to the ingestion contract. |

The "on demand" adapters land when a real customer commits to a
pilot conditional on the vendor. We do not build speculatively. The
contract a new adapter must follow is in [`ADAPTERS.md`](ADAPTERS.md).

## Compliance and certification

- SOC 2 Type I evidence collection: in flight. Audit log format
  (hash-chained JSONL) is the substrate. Vendor selection for the
  audit firm is internal.
- SOC 2 Type II: planned after Type I closes.
- ISO 27001 prep: planned after SOC 2 Type II.
- Public bug bounty: not active during alpha. See
  [`SECURITY.md`](SECURITY.md) for the disclosure-only model in
  effect today.

## Versioning and release cadence

Every Vyrox repo, public and private, shares one semver line. The
line restarted at `0.1.0` on 2026-12-25, and the next release is
`0.1.1`. Older tags from before the restart (the `1.x` tags and the
May 2026 `0.1.0` in the proxy and simulator) were retired; each
repo's `CHANGELOG.md` keeps that history under "Pre-0.1.0 history".
The evidence pack already carries its `format_version`; the audit log
line format gets its explicit `schema_version` field before anything
bumps to `0.2.x`. The HMAC signing format and the public webhook URL
shape will not change between `0.x` releases without a deprecation
notice in the relevant repo's `CHANGELOG.md` at least thirty days
ahead.

Patch releases happen as needed. Minor releases happen when a
meaningful feature lands. Major releases are reserved for breaking
changes to a contract published in this repo.

## What is intentionally not on the roadmap

A short list, kept honest, of capabilities we do not plan to build.

- A SIEM. Vyrox is not a log lake. We ingest alerts the EDR already
  decided are worth surfacing. Customers who want a SIEM have a
  SIEM.
- A managed SOC service with humans. We are a software platform. We
  point customers at MSSPs for the human SOC layer.
- A SOAR playbook builder. The autonomy policy layer (v0.1.0) is a
  small, testable decision function with a per-tenant dial, not a
  general workflow engine. Customers who want arbitrary playbooks
  have SOAR products.
- A free public ingestion endpoint. The ingestion service is operated
  per tenant. Anyone running their own can use the open path
  documented in [`QUICKSTART.md`](QUICKSTART.md).

## Cross-references

- [`README.md`](README.md) for the project overview.
- [`ARCHITECTURE.md`](ARCHITECTURE.md) for the pipeline and the six
  critical rules.
- [`API_REFERENCE.md`](API_REFERENCE.md) for the contracts the
  roadmap references.
- [`SECURITY.md`](SECURITY.md) for the disclosure model during
  alpha.
