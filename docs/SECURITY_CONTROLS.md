# Security and Governance Control Catalogue

| Domain | Control | Verification evidence |
|---|---|---|
| Identity | OAuth/OIDC standards-based flows | Protocol tests, issuer/client configuration review |
| FAPI | Selected FAPI profile and deviations documented | Conformance suite and threat-model traceability |
| Client authentication | Registered clients, mTLS or profile-required method | Certificate and client-auth negative tests |
| Token | Short-lived, audience-bound, sender-constrained token | Mutated token and replay tests |
| Consent | Purpose, recipient, resource and duration binding | Consent tampering, expiry and revocation tests |
| Authorisation | Resource-level ownership and policy checks | BOLA/IDOR and cross-tenant tests |
| Gateway | WAF, schema, payload, rate and route controls | Policy tests, fuzzing and load tests |
| Encryption | TLS in transit; managed encryption at rest | Configuration review and key-management evidence |
| Key management | KMS/HSM, rotation, revocation and separation | Rotation/recovery exercise |
| Data privacy | Classification, minimisation, masking and retention | Data inventory, DLP and deletion evidence |
| Data quality | Rules, thresholds, reconciliation and stewardship | Quality scorecards and exception logs |
| Metadata | Ownership, glossary, lineage and access classification | Catalog and lineage review |
| AI governance | Approved datasets, model registry, prompt versioning | Use-case approval and model cards |
| RAG security | Access-aware retrieval, injection tests and citations | Tenant leakage and prompt-injection test reports |
| LLM privacy | PII controls, provider retention review and redaction | Red-team and configuration evidence |
| Audit | Append-only/tamper-evident records and restricted access | Integrity verification and access review |
| Supply chain | SAST, SCA, secrets, SBOM, provenance | CI reports and signed artifact verification |
| Operations | Monitoring, alerting, incident response and recovery | Runbooks, tabletop and restore test |
| Privileged access | Least privilege, JIT, dual control for sensitive changes | Access review and admin audit |
| Regulatory | Entity/product/jurisdiction applicability assessment | Compliance/legal sign-off; no blanket compliance claim |

## Control implementation rules
- Every control has an owner, system boundary, requirement, implementation, test, evidence location and review cadence.
- Exceptions require a named approver, rationale, expiry and compensating control.
- Security-critical dependencies fail closed.
- Do not put tokens, secrets, full account identifiers or raw financial payloads in logs.
- Treat compliance mapping as a living assessment; do not claim UAE or India regulatory compliance from this catalogue alone.
