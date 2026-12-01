# Intent brief: BCBSA Token Broker service

**Product owner**: Product owner, Provider Management  |  **Engineering lead**: Engineering lead, Provider Management  |  **Date**: 2026-12-01

## Summary and business value

Provide a centrally hosted Azure service that authenticates application callers through Okta, obtains approved BCBSA token types, and returns a still-valid shared cached token over HTTP. PDT is the first onboarded application. Centralizing acquisition reduces over-generation and keeps BCBSA credentials and the required client certificate in one controlled service. Other approved applications can obtain only their granted token types without handling BCBSA secrets.

## Problem and scope

PDT currently handles token acquisition, Key Vault access, caching, and Bearer-header setup internally. BCBSA issues a new token on every request. Multiple consumers/instances can over-generate tokens.

| Token type | Credential names | PDT use cases |
| --- | --- | --- |
| Submit | BpdSubmitKey / BpdSubmitSecret | Delivery validation, production submit, BCBSA reference retrieval |
| Analytics | BpdAnalyticsKey / BpdAnalyticsSecret | Provider analytics |
| Consumption | BpdConsumptionKey / BpdConsumptionSecret | Terminating Provider (a Consumption use case) |

Terminating Provider requests Consumption; there is no separate token type or alias. Existing retrieval paths remain operational until each consumer migrates.

**Out of scope**: changing BCBSA endpoints/protocols/policy, downstream API redesign, arbitrary proxying/endpoints/credentials, expired tokens, human/interactive access, messaging delivery, and token acquisition in Dev/Test.

## API and authorization

- **GET /api/v1/bcbsa/tokens/{tokenType}**: Submit, Analytics, Consumption; returns token type/value, UTC expiry, and opaque tokenVersion, never credentials/certificate details.
- **POST /api/v1/bcbsa/tokens/{tokenType}/rejections**: accepts tokenVersion only. Refresh only if current; stale reports return the current token. Callers cannot force arbitrary refresh.
- **Okta client credentials and scopes**: bcbsa.token.submit, bcbsa.token.analytics, bcbsa.token.consumption, granted only to approved application identities. Onboarding records owner, justification, types, and approval.
- **APIM and service validation**: APIM and the service independently validate JWT issuer, audience, signature, lifetime, and per-type scope. Missing/invalid JWT returns 401, including direct service calls; missing scope returns 403.
- **Shared cache**: Safe expiry and distributed single-flight refresh. Each type uses only its own BCBSA credentials/client certificate; no cross-type/environment reuse.
- **Unknown types/credentials**: Caller-supplied endpoints or credentials are rejected. Dependency errors return explicit 502/503-style errors, never success with missing/malformed/expired tokens. Never log tokens, secrets, Authorization headers, or credential-bearing bodies.

## Ownership, placement and environments

Provider Management owns the broker. Use a dedicated repo/pipeline (working name PM_BCBSATokenBroker), deploying into each existing PDT resource group without changing resources it does not own. Containerized API with its own compute; existing APIM calls it through the approved private endpoint/network/DNS pattern.

**Broker-owned infrastructure**: Key Vault, Azure Managed Redis, and managed identity with resource-scoped access. Redis is private-only with TLS/Entra authentication, access keys disabled, HA in ACPT/PROD, token-lifetime TTL, no early token/lock eviction, and expiring single-flight locks. Release locks safely; recheck cache after acquiring a lock. Avoid retry patterns that multiply issuance.

**Environment isolation**: ACPT/PROD have isolated brokers, caches, credentials/certificates, and Okta configuration. Dev/Test are infrastructure/smoke-only, hold no BCBSA credentials/certificate, return 403 for token requests, and never call BCBSA or another environment for tokens.

## Operational targets and monitoring

- **Availability**: 99.9% in ACPT/PROD. Audit retention: 90 days. Cache holds tokens only for their useful lifetime.
- **Proposed limits**: 60 token requests/minute and 5 rejection reports/minute per caller per token type.
- **Token issuance estimate**: A 30-minute token replaced at 29 minutes yields about 2.07 new tokens/hour and 50/day per type/environment, 149/day per environment, 298/day across ACPT/PROD, plus approved rejection refreshes. Dev/Test issue zero.
- **Monitoring and diagnostics**: Standard Azure Monitor/Application Insights dashboards and alerts cover availability, latency/performance, errors/reliability, capacity/throttling, dependency health, security spikes, certificate/credential expiry, and issuance-budget breaches. APIM/body diagnostics must not capture tokens/secrets.
- **Dynatrace coordination**: Coordinate setup with the Dynatrace team. Document support ownership, alert routing, revocation, rotation, and response guidance.

## Predecessor work (reference only, not child PBIs)

Track these three activities through the normal design/review process. Reference owner, status, and artifact/review links on this Feature. They are not child PBIs, delivery acceptance criteria, or part of the delivery Effort estimate.

| Reference | Predecessor work |
| --- | --- |
| PRE-1 | Define NFRs and high-level test strategy: availability, latency/load, security, monitoring/support, hours of operation, proposed RTO/RPO; test data/stubs and evidence expectations; unresolved requirements with owners. Dev/Test are smoke-only; token integration validation is in ACPT. |
| PRE-2 | Prepare initial physical design (Visio or Mermaid subject to board requirements), trust boundaries, retrieval/refresh/rejection/onboarding flow charts, and threat model (.tm7 with STRIDE summary) for solution review. |
| PRE-3 | Present feature/design to the solution review board (architects, SRE, others), record feedback/outcome, resolve or explicitly disposition findings with owners, and refine scope, estimates, dependencies, capacity needs, ongoing costs, and scheduling constraints for SST. |

PRE-2 uses PRE-1's initial requirements; both may iterate. PRE-3 uses the requirements/design package. These are reference-only predecessor activities, not ADO predecessor or child work-item links. Resolve implementation-affecting review conditions before affected build work starts.

Applicable NFRs and documentation updates remain in implementation acceptance/completion criteria. SOLID, DRY, testability, configuration validation, and safe error handling are engineering considerations, not mandated interfaces/packages/class designs.

**Later obligations**: Delivery Agreement/Environment Design, as-built design review, applicable security accreditation/FSR, release/change evidence, and operational readiness. They need not be completed for initial SST. The solution architect determines Major versus Incremental classification; initial board review does not replace final approvals before production.

## Delivery PBIs

The approved 11 delivery items (51 total provisional Effort) have been created and linked as children; predecessor work above is excluded. Each uses Premera\Provider Management\Provizanto, iteration Premera\2026 without sprint, state New, priority 2, Grow, and unassigned ownership. Estimates remain subject to engineering refinement.

| PBI | Work | Effort |
| --- | --- | --- |
| [2162431](https://dev.azure.com/pbc/Premera/_workitems/edit/2162431) | Okta registration and scopes | 3 |
| [2162440](https://dev.azure.com/pbc/Premera/_workitems/edit/2162440) | Dedicated repo and container infrastructure/IaC | 8 |
| [2162434](https://dev.azure.com/pbc/Premera/_workitems/edit/2162434) | Token retrieval, caching and shared refresh | 8 |
| [2162442](https://dev.azure.com/pbc/Premera/_workitems/edit/2162442) | Rejection reporting | 5 |
| [2162433](https://dev.azure.com/pbc/Premera/_workitems/edit/2162433) | Standard monitoring, audit logging and NFR alerts | 5 |
| [2162441](https://dev.azure.com/pbc/Premera/_workitems/edit/2162441) | Dynatrace coordination | 3 |
| [2162438](https://dev.azure.com/pbc/Premera/_workitems/edit/2162438) | Dev/Test smoke validation | 3 |
| [2162439](https://dev.azure.com/pbc/Premera/_workitems/edit/2162439) | ACPT end-to-end validation | 5 |
| [2162435](https://dev.azure.com/pbc/Premera/_workitems/edit/2162435) | Single PDT onboarding for Submit/Analytics/Consumption | 5 |
| [2162437](https://dev.azure.com/pbc/Premera/_workitems/edit/2162437) | PROD cutover and rollback | 3 |
| [2162436](https://dev.azure.com/pbc/Premera/_workitems/edit/2162436) | Legacy PDT token-path and credential-access retirement | 3 |

## Migration outline

1. **Readiness**: Reference predecessor readiness before affected work.
2. **Registration**: Register PDT and the Okta scopes.
3. **Infrastructure**: Provision independent broker infrastructure.
4. **Implementation**: Implement and test acquisition and rejection behavior.
5. **Validation**: Smoke-test Dev/Test and validate ACPT.
6. **Onboarding**: Onboard PDT while preserving downstream Bearer semantics.
7. **PROD cutover**:
   - Obtain applicable final approvals.
   - Test rollback in ACPT.
   - Cut over PROD with an agreed observation period.
8. **Retirement**: Retire legacy acquisition/cache and direct/inherited credential access after accepted stable cutover.

**Throughout migration**: Preserve unrelated PDT resources and permissions.

**Full specification**: BCBSA-TOKEN-BROKER-FEATURE.md (uncommitted draft in PM_PDT).
