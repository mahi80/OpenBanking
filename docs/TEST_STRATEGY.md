# Test Strategy

## Test layers

1. Unit: domain invariants, consent state machine, policy evaluation, data-quality rules.
2. Component: identity, gateway, consent, resource server, ingestion and AI gateway with controlled dependencies.
3. Contract: OpenAPI schemas, partner contracts, event schemas and adapter compatibility.
4. Integration: token issuance, consent, API access, data ingestion, catalog, BI and retrieval.
5. Security: FAPI profile tests, token mutation, replay, BOLA/IDOR, SSRF, injection, rate limiting and tenant isolation.
6. Data: schema drift, quality thresholds, reconciliation, lineage, freshness, masking and deletion.
7. AI: retrieval relevance, groundedness, answer correctness, prompt injection, PII leakage, cross-tenant retrieval, unsafe tool calls and model regression.
8. Resilience: timeout, retry, circuit breaker, queue saturation, downstream outage, failover and restore.
9. Operational: alert routing, audit integrity, incident runbooks, key rotation and access review.

## Critical acceptance scenarios

- TPP without an active registration cannot obtain protected data.
- Wrong issuer, audience, signature, algorithm, expiry or sender proof is rejected.
- Redirect URI mismatch and authorization code replay are rejected.
- Expired or revoked consent blocks access even if a token remains cryptographically valid.
- A TPP cannot retrieve another customer's account by changing identifiers.
- Consent purpose or recipient cannot be widened by request mutation.
- Rate limits apply per partner and sensitive operation.
- Gateway cannot be bypassed to reach protected internal services.
- Source schema drift is quarantined and does not silently corrupt curated data.
- Quality failures create observable exceptions and ownership.
- Data lineage traces curated metrics to source and transformation.
- RAG retrieval returns only authorised chunks for the caller.
- Prompt injection cannot grant tools or bypass data access policy.
- Model output is evaluated and citations resolve to authorised source records.
- Sensitive data is absent from logs and test artifacts.
- Backup restoration and signing-key recovery are demonstrated.

## CI quality gates
Fail on secrets, critical/high exploitable vulnerabilities under agreed policy, failed unit/contract/security tests, schema incompatibility, or missing required metadata. Exceptions must be explicit, time-bound and reviewed.

## Evidence
Store machine-readable test reports, SBOM, dependency scan results, build provenance, deployment manifests, API conformance results, data-quality reports, model evaluation results and runbook exercise records. Never store production secrets or raw customer data in CI artifacts.
