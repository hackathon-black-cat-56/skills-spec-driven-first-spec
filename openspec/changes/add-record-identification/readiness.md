# Readiness record

> Copy this file into your change folder as `readiness.md`, next to `proposal.md`. Synthetic data only.
> Write `unconfirmed` where evidence is missing: an AI draft is not confirmation. If you simulate a
> confirmation for this exercise, label it `simulated`.

## Capability confirmation

Which capabilities does your spec assume exist (a field, an index, a lookup, an API, a queue)? Who can confirm
each one, and how?

| Capability we assume exists | Who can confirm it (role) | Evidence or status |
| --- | --- | --- |
| Okta client credentials and scopes (bcbsa.token.submit, bcbsa.token.analytics, bcbsa.token.consumption) | Enterprise Desk / Okta admin | unconfirmed — Okta scopes must be provisioned and tested before broker deployment |
| BCBSA API endpoints and token issuance | BCBSA operations | unconfirmed — BCBSA endpoint stability, response format, certificate requirements must be validated |
| Azure Managed Redis (private-only, TLS/Entra auth, access keys disabled, HA in ACPT/PROD) | Provider Management Team / Azure infrastructure | unconfirmed — Redis instance must be provisioned in ACPT/PROD with HA enabled, TTL policy configured |
| Azure Key Vault (broker-owned, resource-scoped access) | Provider Management Team / Azure infrastructure | unconfirmed — Key Vault must be provisioned with credential/certificate storage for each token type |
| Managed identity for broker service | Provider Management Team / Azure infrastructure | unconfirmed — Managed identity must be provisioned with scoped access to Key Vault and Redis |
| APIM (API Management) private endpoint and DNS routing | Provider Management Team / APIM platform | unconfirmed — APIM must route token requests through private endpoint to broker |
| Incident creation system (for rejection/BCBSA failure escalation) | Provider Management / SRE | unconfirmed — Incident system must be reachable and have defined routing for token broker alerts |
| Application Insights and Azure Monitor for BCBSA broker | Provider Management Team / Monitoring platform | unconfirmed — Dashboards, alerts, and log retention (90 days) must be configured before go-live |
| Dynatrace integration (for broker monitoring) | Provider Management / SRE / Dynatrace team | unconfirmed — Dynatrace must be configured for broker service; alert routing and support ownership agreed |
| PDT application and its Okta registration | Provider Management / PDT team | unconfirmed — PDT must be pre-registered in Okta with client credentials and bcbsa.token.submit/analytics/consumption scopes |

## Dependencies

Which upstream and downstream systems or teams does this change depend on? What happens if one is not ready?

| System or team | Owner (role) | Behavior if it is not ready |
| --- | --- | --- |
| Okta (identity and scopes) | Enterprise Desk / Okta admin | Broker cannot authenticate callers; all token requests return 401. Broker deployment blocked until scopes are provisioned and tested. |
| BCBSA API (token source) | BCBSA operations | Broker cannot issue tokens; all requests return 503 Service Unavailable after 20 retries. Incidents created for all requests. Broker deployment can proceed (Dev/Test return 403); ACPT/PROD cutover blocked. |
| Azure infrastructure (Redis, Key Vault, managed identity) | Provider Management Team / Azure infrastructure | Broker cannot store/retrieve credentials or cache tokens; deployment blocked. All infrastructure must be provisioned and tested in ACPT/PROD before build work starts. |
| APIM and private networking | Provider Management Team / APIM platform | Broker cannot be called by PDT or other applications; routing must be tested end-to-end before ACPT validation. |
| Incident system (for escalation) | Provider Management / SRE | Rejection retries and BCBSA failures are logged locally; incidents not created. Broker deployment can proceed (logging is fail-safe); alert routing must be established before PROD cutover. |
| Monitoring (Application Insights, Azure Monitor, Dynatrace) | Provider Management Team / Monitoring platform | Broker cannot emit metrics/logs; dashboards/alerts unavailable. Broker deployment can proceed (logging is optional); but 99.9% availability SLA cannot be verified without monitoring. PROD cutover blocked if monitoring is not ready. |
| PDT team and application readiness | Provider Management / PDT team | PDT cannot call broker; must continue legacy token acquisition. PDT readiness must be confirmed (can call broker endpoint, handle 403/503 responses) before PDT onboarding work starts. |

## Edge cases

List at least three non-happy-path inputs, one per bullet, using fictional examples only.

- PDT requests Analytics token but Okta scope is bcbsa.token.submit only; broker returns 403 Forbidden (scope mismatch).
- Broker attempts to refresh a cached Submission token at 29 minutes; BCBSA is unreachable for all 20 retries; broker returns 503 Service Unavailable and creates incident.
- Two PDT instances (PDT-A and PDT-B) request Submit token simultaneously at the 29-minute refresh boundary; only one refresh call to BCBSA is made (single-flight lock); both callers receive the same new token (HTTP 200).

## Synthetic data per scenario

| Scenario | Synthetic input and expected result | Data source, owner and availability |
| --- | --- | --- |
| Happy path: authenticated caller retrieves cached token | Input: PDT calls GET /api/v1/bcbsa/tokens/Submit with valid Okta JWT (scope: bcbsa.token.submit). Redis cache has valid token expiring at 2026-12-01T23:00:00Z. Expected: Broker returns HTTP 200 with token value, UTC expiry, opaque tokenVersion. No BCBSA call. | Data source: Synthetic Okta JWT, synthetic Redis cache entry. Owner: Provider Management (broker team). Available: simulated (can generate JWT, mock Redis state) |
| Proactive refresh at 29 minutes | Input: Cached Submit token created at 2026-12-01T22:00:00Z (30-min lifetime, expiry 2026-12-01T22:30:00Z). Redis check at 2026-12-01T22:29:00Z. Expected: Broker acquires new token from BCBSA, caches it, returns HTTP 200. Next caller gets refreshed token without expiry risk. | Data source: Synthetic time-based cache state. Owner: Provider Management (broker team). Available: simulated (inject time progression in test) |
| Simultaneous refresh (single-flight protection) | Input: Two PDT instances (PDT-A, PDT-B) request GET /api/v1/bcbsa/tokens/Analytics at 2026-12-01T22:29:00Z (refresh boundary). Expected: One distributed lock acquired; only one BCBSA call made; both callers receive HTTP 200 with identical token. No double-issuance. | Data source: Synthetic concurrent request simulation. Owner: Provider Management (broker team). Available: simulated (concurrent test harness) |
| Caller lacks required scope | Input: PDT calls GET /api/v1/bcbsa/tokens/Consumption with valid Okta JWT but scope is bcbsa.token.submit only (missing bcbsa.token.consumption). Expected: Broker validates scope, returns HTTP 403 Forbidden. No token returned. | Data source: Synthetic Okta JWT with restricted scope. Owner: Provider Management (broker team). Available: simulated (generate JWT with specific scopes) |
| Request without JWT | Input: HTTP request to GET /api/v1/bcbsa/tokens/Submit without Authorization header. Expected: Broker returns HTTP 401 Unauthorized. No token returned. | Data source: Unauthenticated HTTP request. Owner: Provider Management (broker team). Available: simulated (omit auth header in test) |
| Stale token rejection | Input: PDT reports POST /api/v1/bcbsa/tokens/Submit/rejections with tokenVersion ABC123. Current cached token has tokenVersion XYZ789. Expected: Broker returns HTTP 200 with current token (no refresh, no incident). Treats stale report as benign. | Data source: Synthetic token versioning scenario. Owner: Provider Management (broker team). Available: simulated (track token versions in mock cache) |
| Valid token rejection with retry | Input: PDT reports POST /api/v1/bcbsa/tokens/Submit/rejections with tokenVersion XYZ789 (current). Expected: Broker retries up to 20 times to acquire a valid replacement. If 20 attempts fail, returns HTTP 403 and creates incident. | Data source: Synthetic BCBSA failure simulation. Owner: Provider Management (broker team). Available: simulated (inject BCBSA timeouts/failures) |
| BCBSA unreachable on new token request | Input: PDT requests GET /api/v1/bcbsa/tokens/Analytics. BCBSA is offline (network down, service degraded). Expected: Broker retries 20 times over ~1 minute, then returns HTTP 503 Service Unavailable, creates incident. No stale token fallback. | Data source: Simulated network failure. Owner: Provider Management (broker team). Available: simulated (inject network fault) |
| BCBSA intermittently flaky—retries succeed | Input: PDT requests GET /api/v1/bcbsa/tokens/Consumption. BCBSA times out 3 times, succeeds on attempt 4. Expected: Broker retries and succeeds, caches token, returns HTTP 200. Caller never sees the intermediate failures. | Data source: Simulated transient BCBSA failure. Owner: Provider Management (broker team). Available: simulated (inject intermittent failures, test retry backoff) |
| Rate limit exceeded | Input: PDT has made 60 token requests for Submit in the current minute. 61st request arrives. Expected: Broker returns HTTP 429 Too Many Requests. Request is rejected. | Data source: Synthetic request counting per minute. Owner: Provider Management (broker team). Available: simulated (simulate 60 prior requests, then inject 61st) |
| Rejection rate limit is independent | Input: PDT has made 5 rejection reports for Analytics in the current minute. 6th rejection report arrives. Expected: Broker returns HTTP 429 Too Many Requests. Rejection limit is enforced separately from token request limit. | Data source: Synthetic rejection counting. Owner: Provider Management (broker team). Available: simulated (simulate 5 rejections, then inject 6th) |
| Dev environment blocks all tokens | Input: Broker is running in Dev environment. PDT calls GET /api/v1/bcbsa/tokens/Submit with valid JWT. Expected: Broker returns HTTP 403 Forbidden without calling BCBSA and without any cached tokens. Dev/Test never issue tokens. | Data source: Environment configuration (Dev). Owner: Provider Management (broker team). Available: simulated (deploy broker in Dev environment, inject request) |
| Dev environment health check succeeds | Input: Broker is running in Dev environment with no BCBSA credentials. Health check calls GET /health (or similar). Expected: Broker returns HTTP 200 OK if the service is healthy. Health check is separate from token endpoints. | Data source: Environment configuration (Dev), health check endpoint. Owner: Provider Management (broker team). Available: simulated (define health endpoint, test in Dev) |

## Decision

> **Ready to build** means: the intent is clear and the scope is bounded; material questions are answered by
> named people; assumed capabilities are confirmed with evidence; dependency owners and not-ready behavior are
> agreed; edge cases are covered; and every scenario has synthetic data with a source and owner.
> Any unconfirmed material assumption blocks the gate. Write `ready` or `not ready` after the Decision label.
> A clear `not ready` with named blockers, owners and next actions is a respectable, useful answer.

**Decision:** not ready

**Reasons:**

- Capability confirmation: 10 capabilities assumed but all marked `unconfirmed`. Critical infrastructure (Redis, Key Vault, managed identity, APIM routing) must be provisioned and tested in ACPT before broker implementation can begin.
- Okta scope provisioning: Scopes bcbsa.token.submit, bcbsa.token.analytics, bcbsa.token.consumption must be created in Okta and tested with PDT client credentials before broker JWT validation can be tested.
- BCBSA API validation: BCBSA endpoint stability, certificate requirements, response format, and error handling must be confirmed in a pre-deployment integration test.
- Incident system integration: Incident creation is specified for rejection/BCBSA failures, but no confirmation that the incident system is reachable or has defined routing/alerting for broker alerts.
- Monitoring readiness: 99.9% availability SLA requires Application Insights, Azure Monitor, and Dynatrace to be configured and tested before PROD cutover. Dashboards and alert thresholds must be agreed.
- PDT application readiness: PDT must be pre-registered in Okta and confirmed to handle 403/503 responses from broker before PDT onboarding work starts.
- Retry and incident policy details: Six open questions remain in proposal.md (Okta unavailability, rate-limit window, scope revocation, incident creation failure, health endpoint in Dev/Test, request tracing). These must be decided before implementation.

**Decided by (roles):**

- Engineering Lead (Provider Management)

**Missing confirmation or data, owner and next action:**

- Azure infrastructure readiness (Redis, Key Vault, managed identity, HA configuration). Owner: Provider Management Team. Next action: Provision in ACPT, confirm HA/TLS/Entra auth configuration, test access patterns by [DATE].
- Okta scopes provisioned and tested. Owner: Enterprise Desk / Okta admin. Next action: Create bcbsa.token.submit, bcbsa.token.analytics, bcbsa.token.consumption scopes; register PDT client credentials; test JWT validation by [DATE].
- BCBSA API integration test (endpoint, certificate, response format, error handling). Owner: BCBSA operations. Next action: Document BCBSA contract; complete integration test with synthetic credentials in Dev/Test by [DATE].
- Incident system integration and routing. Owner: Provider Management / SRE. Next action: Confirm incident system is reachable from broker; define alert routing (on-call, escalation, severity levels) by [DATE].
- Monitoring configuration (Application Insights, Azure Monitor, Dynatrace dashboards and alert thresholds). Owner: Provider Management Team / Monitoring platform. Next action: Configure dashboards for availability, latency, errors, rate-limiting, dependency health; agree alert thresholds by [DATE].
- PDT application readiness (Okta registration, error handling). Owner: Provider Management / PDT team. Next action: Register PDT in Okta with broker scopes; test broker endpoint connectivity and 403/503 error handling by [DATE].
- Six open questions resolved (Okta unavailability, rate-limit window, incident creation failure, health endpoint, request tracing, etc.). Owner: Engineering Lead, Provider Management. Next action: Review proposal.md open questions; decide each one or defer to design/implementation phase with named owners by [DATE].
- Approval of readiness record and decision to proceed with infrastructure provisioning. Owner: Engineering Lead (Provider Management). Next action: Review readiness record; approve infrastructure provisioning work (PRE-1, PRE-2 readiness); confirm gate to delivery PBIs by [DATE].

## Measures

> Choose one or two delivery measures, such as clarification round-trips per work item or days blocked on a
> dependency. Agree what is counted before you measure. Never invent a baseline: if a value is not known yet,
> write `unknown — owner to provide` and treat it as a collection task, not zero. Do not count lines of
> generated code, AI prompts or checked task boxes.

| What is counted | Baseline period | Source | Owner | Available by |
| --- | --- | --- | --- | --- |
| Days blocked waiting for Azure infrastructure readiness (Redis, Key Vault, managed identity) | unknown — owner to provide | Infrastructure provisioning cycle; ACPT environment setup | Provider Management Team | unconfirmed — set target date after capacity planning completed |
| Days blocked waiting for Okta scope provisioning and testing | unknown — owner to provide | Identity team provisioning cycle | Enterprise Desk / Okta admin | unconfirmed — set target date after request submitted |
| Clarification round-trips on BCBSA API contract and error handling | unknown — owner to provide | BCBSA integration requirements refinement | BCBSA operations | unconfirmed — set target after integration test plan is drafted |
