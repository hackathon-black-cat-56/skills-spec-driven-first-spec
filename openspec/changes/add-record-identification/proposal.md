## Why

PDT currently handles BCBSA token acquisition, Key Vault access, caching, and Bearer-header setup internally. BCBSA issues a new token on every request, causing multiple consumers and instances to over-generate tokens. BCBSA credentials and the required client certificate are scattered across applications, increasing security risk and operational complexity. Centralizing token acquisition into a dedicated broker service reduces token over-generation, keeps credentials in one controlled location, enables credential rotation without touching consumers, and allows other approved applications to obtain tokens safely without handling secrets.

## What Changes

- Provide a centrally hosted Azure service (PM_BCBSATokenBroker) that authenticates application callers through Okta and returns cached BCBSA tokens over HTTP.
- Implement GET /api/v1/bcbsa/tokens/{tokenType} endpoint returning token value, UTC expiry, and opaque tokenVersion (never credentials/certificate details).
- Implement POST /api/v1/bcbsa/tokens/{tokenType}/rejections endpoint to report invalid tokens; broker retries up to 20 times and creates an incident if all retries fail.
- Centralize BCBSA credentials and client certificate in a broker-owned Key Vault; each token type uses only its own credentials.
- Cache tokens in Azure Managed Redis with 29-minute refresh interval (before 30-minute expiry); support distributed single-flight refresh to prevent concurrent issuance.
- Enforce Okta client credentials and per-type scopes (bcbsa.token.submit, bcbsa.token.analytics, bcbsa.token.consumption); APIM and broker independently validate JWT and scope.
- Deploy isolated brokers, caches, credentials, and Okta configuration per environment (ACPT/PROD); Dev/Test return 403 for token requests and hold no BCBSA credentials.
- Migrate PDT to the broker as the first onboarded application, preserving existing retrieval paths until full cutover.
- Establish 99.9% availability target, 60 token requests/minute and 5 rejection reports/minute rate limits per caller per type, 90-day audit retention, and standard Azure Monitor/Application Insights monitoring.

## Non-goals

- Do not change BCBSA endpoints, protocols, policies, or requirements.
- Do not support arbitrary proxying, caller-supplied endpoints, or caller-supplied credentials.
- Do not provide interactive/human/manual access to tokens; broker is application-only.
- Do not automate onboarding approval; approval remains a manual business decision by Provider Management owner.
- Do not support token acquisition in Dev/Test; those environments are infrastructure/smoke-only.
- Do not serve stale/expired tokens as a fallback if BCBSA is unavailable; fail fast with 403 and incident.
- Do not perform downstream API redesign; existing PDT bearer-header semantics are preserved.
