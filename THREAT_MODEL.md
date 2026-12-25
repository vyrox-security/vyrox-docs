# Threat model

This document is the asset-by-asset, attacker-by-attacker view of the
Vyrox platform. It is the document a regulated workload's security
review will ask for, and it is the document that drives every test in
`tests/test_p0_regressions.py` and `tests/test_p05_blockers.py`.

The format is STRIDE-aligned but pragmatic. We list each asset, the
attackers we consider in scope for that asset, the threats they could
plausibly carry out, the mitigations that defend against those threats,
and the residual risks we have accepted.

## Trust boundaries

```
   public internet                                   private network

   EDR vendors  ──── webhooks ────────▶  ingestion   ────▶  Redis
                                              │
                                              └────────▶  Postgres
                                                              ▲
   Operators ─── HTTPS + Supabase JWT ──▶  console API ───────┘
                                              │
                                              └──── HMAC-signed ──▶  Rust proxy
                                                                          │
                                                                          ▼
                                                                    EDR vendor
                                                                    APIs
```

Boundaries that matter:

1. EDR vendor → ingestion webhook. The vendor is honest, the network
   between them and us is not. Mitigations: HMAC-SHA256 or bearer
   token per route, per-tenant secrets stored in `tenant_credentials`.
2. Operator → console API. The console is the only place a human can
   approve containment. Operators are not all equal. Mitigations: a
   Supabase JWT verified on every request, a role from the operator's
   profile (`super_admin`, `org_admin`, `analyst`), and the
   `assert_tenant_allowed` check on every tenant-scoped route.
3. Console API → Rust proxy. The console API is honest, anyone on the
   same network as the proxy is not. Mitigations: HMAC-SHA256 over a
   deterministic-JSON body, plus a thirty second replay window plus
   per-request-ID nonce dedup.
4. Worker → Slack and email. Outbound only. A notification tells an
   operator a decision is waiting and points back to the console. It
   carries no approve action, so nothing in a message can trigger
   containment.

## Assets

### A1: Customer audit log

The append-only JSONL audit log per tenant. Contains a record of every
alert triaged, every console approval, every proxy execution,
every action result. The log is the authoritative incident-response
artifact and the SOC 2 evidence sample.

| Threat | Mitigation | Residual |
|---|---|---|
| Modify a past entry to hide an executed containment | SHA-256 hash chain over the full payload. Any single-byte change breaks the chain at the modified entry and every entry after it. Operators verify with the standalone script in [`AUDIT_CHAIN.md`](AUDIT_CHAIN.md). | An attacker who controls the host can truncate the log to a prior good entry. We detect truncation only on restart by comparing `last_hash` between processes. Tracked as "tamper detection on truncation" in the roadmap. |
| Read another tenant's audit log | Every audit entry carries `tenant_id`. The Rust proxy `/audit/export` endpoint filters server-side on `tenant_id` and requires an HMAC-signed timestamp header on the request. | An operator with shell access on the proxy host can read everyone's log. Out of scope; treat shell access as a P0 incident. |
| Lose entries on power loss between write and OS flush | `_sync_write` in `shared/audit.py` calls `flush` + `os.fsync`. The Rust side calls `flush` + `sync_data`. Both flush to physical storage before returning. | A disk failure between fsync and the next read can still lose the entry. Mitigate at the filesystem layer (RAID, snapshots). |

### A2: HMAC shared secret (`VYROX_HMAC_SECRET`)

A thirty two byte secret encoded as sixty four hex characters. Signs
every Python-to-Python and Python-to-Rust call.

| Threat | Mitigation | Residual |
|---|---|---|
| Recover the secret from a timing channel during HMAC compare | `hmac.compare_digest` in Python, `subtle::ConstantTimeEq` in Rust. Both run in time proportional to MAC length, not to where the first byte mismatches. Locked by tests in `tests/test_crypto.py` and `vyrox-proxy/src/hmac.rs::tests`. | An attacker who can co-locate on the same CPU might measure cache timing in theory. Not feasible against an HMAC compare in practice. |
| Leak the secret in logs or error responses | Settings module never logs the secret. HMAC failures return a generic 401 with detail "invalid signature". The Rust proxy uses `tracing` with the secret field marked private. | Misconfigured external log aggregator could capture an env dump. Mitigate at the deployment layer. |
| Use the same secret to forge a request after a key rotation | A rotation invalidates all signed requests immediately. The approval service regenerates the request ID on every retry, so any cached old-secret payload becomes useless after the rotation. | Operator must coordinate rotation between the worker, console API, and proxy. Documented in the runbook. |

### A3: Per-tenant webhook secrets

Each onboarded tenant has its own webhook secret in
`tenant_credentials.webhook_secret_encrypted`. The column is named
"encrypted" but stores raw bytes during the pilot. Encryption at rest
ships when the encryption module lands.

| Threat | Mitigation | Residual |
|---|---|---|
| Tenant A spoofs a payload as tenant B | The route resolves the tenant from the payload first, then looks up that tenant's secret. The signature must match the per-tenant secret, not the global one. A wrong-tenant signature fails the HMAC compare. | A misconfigured route that uses the global fallback secret for a tenant who should have their own is detectable in the audit log (the lookup logs at WARN). Tracked as I-8 in the roadmap. |
| Read another tenant's secret from the DB | All DB queries filter by `tenant_id`. There is no read path that returns all `tenant_credentials` rows. The schema preflight at startup refuses to start the service if the table is missing the `tenant_id` column. | A direct SQL session has access to everything. Restrict shell access. |

### A4: Operator console session

Operators sign in through Supabase Auth. The console API verifies the
token on every request and resolves it to a profile with a role and a
tenant allow-list. A stolen session lets an attacker act as that
operator, including approving containment on that operator's tenants.

| Threat | Mitigation | Residual |
|---|---|---|
| Forge or tamper with a session token | Supabase tokens are ES256, verified against the project JWKS with the algorithm pinned. `exp`, `sub` and `aud` are required. Any failure returns a generic 401. An unconfigured deploy returns 503 rather than serving an open console. A valid token whose user has no profile, or an unknown role, gets 403. | A stolen, unexpired token works until it expires or the session is revoked in Supabase. |
| Reach another tenant's alerts (IDOR) | `assert_tenant_allowed` runs before any query on a tenant-scoped route. `super_admin` is platform-wide, `org_admin` is limited to its org's tenants, `analyst` to its allow-list. A tenant that does not exist gets the same 403, so there is no existence leak. | A `super_admin` session reaches every tenant. That role stays with the founders. |

### A5: Containment proxy ability to call EDR vendors

The Rust proxy can call CrowdStrike, SentinelOne, or Defender APIs to
isolate hosts, kill processes, and quarantine network access. The
blast radius of a compromised proxy is the whole tenant fleet.

| Threat | Mitigation | Residual |
|---|---|---|
| Forge an `ActionRequest` without the shared secret | HMAC verification before any parse. Constant-time compare. Replay window of thirty seconds. Nonce dedup on `request_id`. All four together leave the attacker no path. | Compromising the host running the proxy bypasses everything. Treat as a P0 host-level incident. |
| Trick the proxy into calling a wrong host | The proxy treats the `host` field as opaque and passes it through to the EDR API. The EDR vendor checks that the host belongs to the calling tenant. A wrong host either fails the EDR API or affects the same tenant. | An attacker with the right HMAC and the right tenant can isolate a host belonging to that tenant. They have already passed authentication; this is not a privilege escalation. |
| Re-execute a containment via the replay window | Nonce store records every `request_id` for ten minutes. A replayed request with the same ID returns the cached response and never calls the EDR. A replayed request with a different ID fails the thirty second timestamp check. | An attacker who controls the wire could ship a fresh `request_id` within thirty seconds, but they would also need to ship a valid signature. They cannot do that without the secret. |
| Demo and real confused: a demo tenant configured with real vendor credentials, or a real tenant acting on the wrong EDR | There is no global execute switch to forget; the proxy calls whatever EDR the tenant's credentials name. Every action still needs a human approval. Credentials are per tenant, looked up by `tenant_id`, and carried inside the HMAC-signed body, so one tenant's action cannot use another tenant's key. The orchestrator fails closed on a real tenant whose stored credential is empty, corrupt, or names an unsupported vendor, rather than falling back to the proxy's global client. `simulated=true` is set from the tenant's `is_demo` flag and recorded in the hash-chained audit entry, so a reviewer can tell demo actions from real ones. | `simulated` is a label, not a guard: a demo tenant given real vendor credentials makes real EDR calls, still tagged `simulated=true`. A request that reaches the proxy with no usable credential (for example a tenant with no stored credential) falls back to `EDR_PROVIDER`, which defaults to `noop`: nothing is called but the response still says `executed`. Production tenants store a credential during onboarding before going live. |

### A6: LLM provider trust boundary

We send process command lines, hostnames, and user account names to a
third-party LLM router. The router is a trust boundary we do not
control. Some customers will require an opt-out.

| Threat | Mitigation | Residual |
|---|---|---|
| LLM provider logs payloads and is compromised | Tenants can opt out of LLM triage at the contract level. With LLM disabled, the worker returns MEDIUM/0.5 from `worker.llm._conservative_fallback` on the ambiguous middle band. Heuristics still handle the high and low confidence ends. | Cannot prevent the provider from seeing data when LLM is enabled. Documented in the pilot agreement. |
| LLM prompt-injection attack from inside a malicious file path | The prompt is a fixed template; vendor data only appears in the value slots. The response goes through Pydantic validation before any field is used. A response that does not match the schema falls back to MEDIUM/0.5 and writes a `llm_call_parse_error` audit event. | A model that returns a perfectly-formed but wrong verdict still passes validation. Mitigate with heuristics overrides for known false-positive patterns. |

### A7: Console approval action

An Approve in the console is the only thing that sends an
`ActionRequest` to the proxy. It runs through
`shared.approval_service`, which writes the audit entry before any
outbound call.

| Threat | Mitigation | Residual |
|---|---|---|
| Double-submit or replay an Approve | The approval service checks `AlertRecord.status` and ignores approvals on alerts that are already executed, executing, or approved. A repeated click on an alert that already fired is a no-op. The proxy also dedupes on `request_id`. | The cost of a repeat is one audit entry of `approve.duplicate_click_ignored`, not a double execution. |
| Approve on a tenant the operator should not reach | The approve route runs `assert_tenant_allowed` before it resolves the alert or calls the approval service. | Any operator with access to the tenant, analysts included, can approve. That is the contract: a human with access to the tenant decides. |

### A8: Slack and email notifications

The worker can send a Slack message or an email when an alert needs a
decision. Both are notification-only.

| Threat | Mitigation | Residual |
|---|---|---|
| Forge or intercept a notification to trigger containment | A notification carries no approve action. It points the operator back to the console, where the session, role, and tenant checks above apply. | A phishing message that imitates a Vyrox notification can point somewhere else. Operators should open the console at its known address. |

## Out of scope

We do not consider the following in this threat model. They are real
risks; they are out of scope because they live above or below our
control surface.

- A malicious EDR vendor sending fabricated alerts. We trust the EDR
  vendor as the source of truth on what events happened on the
  customer's hosts.
- A malicious tenant with the correct credentials self-isolating their
  own hosts. They authenticated; that is the contract.
- Physical attacks on the deployment host, the customer's endpoints,
  or our developer workstations.
- Side-channels at the silicon level. Spectre-class attacks, rowhammer,
  power analysis. Out of scope for a security tool that runs on top of
  Linux on commodity cloud hardware.
- Slack and email availability. Both are notification-only. Every
  alert waits in the console queue whether or not a notification was
  delivered.

## What changed and when

The threat model is versioned implicitly through the commit history of
this file. Material changes:

- 2026-05-21: First end-to-end audit. Drove the original eight P0
  blockers in `todo.md` (private), all of which shipped.
- 2026-05-23: Second audit. Drove eight P0.5 blockers: Discord Ed25519,
  bot webhook HMAC, proxy audit-export auth, Rust audit chain, Python
  audit chain across boots, real `/onboard` flow, env example sync,
  Redis configuration. All shipped.
- 2026-12-25: v0.1.0 removed Discord from the code. The console is the
  only approval surface, so the Discord token, interaction endpoint,
  and bot webhook assets are gone and the console session and approval
  action replace them. From v0.1.1 operators work in a desktop app.

The audits themselves are private. The fixes are public and the tests
that lock them are documented in [`ARCHITECTURE.md`](ARCHITECTURE.md).
