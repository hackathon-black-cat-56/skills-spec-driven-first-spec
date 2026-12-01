# BCBSA Token Broker capability

## Purpose
Centralize token acquisition and caching for BCBSA-authenticated API calls, reducing over-generation, keeping credentials in a single controlled location, and enabling approved applications to obtain tokens safely via Okta-validated HTTP endpoints.

## ADDED Requirements

### Requirement: Okta-validated token retrieval
The broker MUST require a valid Okta JWT with the appropriate per-type scope before returning a token.

#### Scenario: Authenticated caller with correct scope retrieves Submit token
- **GIVEN** an application registered in Okta with client credentials and bcbsa.token.submit scope
- **WHEN** the application calls GET /api/v1/bcbsa/tokens/Submit with a valid JWT containing bcbsa.token.submit
- **THEN** the broker returns the current cached token, its UTC expiry, and an opaque tokenVersion (HTTP 200)

#### Scenario: Authenticated caller lacks required scope
- **GIVEN** an application registered in Okta with client credentials but no bcbsa.token.analytics scope
- **WHEN** the application calls GET /api/v1/bcbsa/tokens/Analytics with a valid JWT containing only bcbsa.token.submit
- **THEN** the broker returns HTTP 403 Forbidden and does not return a token

#### Scenario: Request without JWT
- **GIVEN** an application making an HTTP request to GET /api/v1/bcbsa/tokens/Consumption
- **WHEN** the request does not include an Authorization header or JWT is missing/invalid
- **THEN** the broker returns HTTP 401 Unauthorized

---

### Requirement: Cached token refresh and single-flight protection
The broker MUST keep tokens fresh in cache and prevent concurrent issuance when multiple callers request simultaneously.

#### Scenario: Happy path—token is cached and valid
- **GIVEN** a cached Submit token in Redis with expiry at 2026-12-01T23:00:00Z
- **WHEN** an authenticated caller requests GET /api/v1/bcbsa/tokens/Submit at 2026-12-01T22:30:00Z
- **THEN** the broker returns the cached token without calling BCBSA (HTTP 200)

#### Scenario: Proactive refresh at 29 minutes
- **GIVEN** a cached Submit token in Redis created at 2026-12-01T22:00:00Z with 30-minute lifetime (expiry 2026-12-01T22:30:00Z)
- **WHEN** Redis entry is checked at 2026-12-01T22:29:00Z (29 minutes elapsed)
- **THEN** the broker acquires a new token from BCBSA and replaces the cached entry before it expires

#### Scenario: Simultaneous requests trigger single-flight refresh
- **GIVEN** a cached Submit token expiring at 2026-12-01T22:29:30Z and two callers (PDT-instance-A and PDT-instance-B) both request at 2026-12-01T22:29:00Z
- **WHEN** both callers call GET /api/v1/bcbsa/tokens/Submit concurrently
- **THEN** only one refresh call to BCBSA is made; both callers receive the same refreshed token without double-issuance (HTTP 200 to both)

---

### Requirement: Token rejection, retry, and incident escalation
The broker MUST retry rejected tokens and escalate failures to incident tracking.

#### Scenario: Valid rejection—token is current but reported as invalid
- **GIVEN** a cached Submit token with tokenVersion ABC123 and that token is current in BCBSA
- **WHEN** a caller posts POST /api/v1/bcbsa/tokens/Submit/rejections with tokenVersion ABC123
- **THEN** the broker acquires a fresh token from BCBSA, replaces the cache, and returns the new token (HTTP 200) without forcing the caller to retry

#### Scenario: Stale rejection—reported tokenVersion is older than current
- **GIVEN** a cached Submit token with current tokenVersion XYZ789, but a caller reports tokenVersion ABC123 (stale)
- **WHEN** a caller posts POST /api/v1/bcbsa/tokens/Submit/rejections with tokenVersion ABC123
- **THEN** the broker returns the current cached token (XYZ789) without refreshing; no incident is created (HTTP 200)

#### Scenario: Rejection retry exhaustion triggers incident
- **GIVEN** a Submit token is reported as invalid, and the broker attempts to refresh from BCBSA
- **WHEN** all 20 retry attempts to BCBSA fail (timeout, 5xx, connection error)
- **THEN** the broker returns HTTP 403 to the caller, creates an incident for ops/support, and logs the failure (without logging secrets or tokens)

---

### Requirement: BCBSA unavailability returns explicit error, not stale fallback
The broker MUST NOT serve stale or expired tokens if BCBSA is unavailable.

#### Scenario: BCBSA is reachable—normal token acquisition
- **GIVEN** BCBSA is responding normally
- **WHEN** an authenticated caller requests GET /api/v1/bcbsa/tokens/Analytics
- **THEN** the broker acquires a fresh token from BCBSA and returns it (HTTP 200)

#### Scenario: BCBSA is unreachable after retries
- **GIVEN** BCBSA is unavailable (network down, service degraded, no response)
- **WHEN** an authenticated caller requests GET /api/v1/bcbsa/tokens/Consumption
- **THEN** the broker retries up to 20 times, then returns HTTP 503 Service Unavailable, creates an incident, and does not return a cached/stale token

#### Scenario: BCBSA is intermittently flaky—retries succeed
- **GIVEN** BCBSA is intermittently flaky (3 timeouts, then success)
- **WHEN** an authenticated caller requests GET /api/v1/bcbsa/tokens/Submit
- **THEN** the broker retries and succeeds on attempt 4, caches the token, and returns it (HTTP 200)

---

### Requirement: Rate limits enforce per-caller, per-type boundaries
The broker MUST enforce rate limits and reject excess requests.

#### Scenario: Request within rate limit
- **GIVEN** an authenticated caller (PDT) has made 30 token requests in the current minute for Submit token type
- **WHEN** PDT makes the 31st request for Submit in the same minute
- **THEN** the broker processes the request normally and returns the token (HTTP 200; limit is 60/minute)

#### Scenario: Request exceeds rate limit
- **GIVEN** an authenticated caller (PDT) has made 60 token requests in the current minute for Submit token type
- **WHEN** PDT attempts the 61st request for Submit in the same minute
- **THEN** the broker returns HTTP 429 Too Many Requests (or HTTP 403 based on decision); the request is rejected and not retried

#### Scenario: Rejection rate limit is independent
- **GIVEN** an authenticated caller (PDT) has made 5 rejection reports in the current minute for Analytics token type
- **WHEN** PDT attempts the 6th rejection report for Analytics in the same minute
- **THEN** the broker returns HTTP 429 Too Many Requests; rejection reports are rate-limited independently of token requests

---

### Requirement: Environment isolation—Dev/Test never call BCBSA
The broker MUST reject all token requests in Dev/Test environments.

#### Scenario: Dev environment request is rejected
- **GIVEN** the broker is running in the Dev environment
- **WHEN** an authenticated application calls GET /api/v1/bcbsa/tokens/Submit
- **THEN** the broker returns HTTP 403 Forbidden without calling BCBSA and without cached tokens

#### Scenario: Dev smoke test validates service is up without requesting tokens
- **GIVEN** the broker is running in the Dev environment with no BCBSA credentials loaded
- **WHEN** a health/readiness check calls GET /health or similar endpoint
- **THEN** the broker returns HTTP 200 OK if the service is healthy; this is separate from token endpoints and does not require BCBSA
