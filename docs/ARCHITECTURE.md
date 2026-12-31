# Open Banking Reference Architecture

## Scope and actors

This is a reference implementation for consent-driven financial data exchange and enterprise data/AI capabilities. It is not a licensed bank, NBFC-AA, payment system, or regulatory certification.

| Actor | Responsibility |
|---|---|
| Customer | Authenticates and grants, reviews or revokes consent |
| TPP / client | Requests a defined service for a declared purpose |
| Bank / ASPSP | Authenticates customers and exposes account services |
| FIP | Source of financial information in the AA ecosystem |
| FIU | Recipient of information for an authorised purpose |
| AA | Consent-based information-sharing intermediary within its regulatory perimeter |
| Gateway | Enforces transport, client, protocol and coarse-grained API policies |
| Authorization server | Authenticates clients and issues tokens |
| Consent service | Stores consent state and evaluates validity |
| Resource server | Enforces consent, scope and object-level access |
| Data platform | Ingests, validates, models, catalogues and serves governed data |
| AI services | Run approved analytics and retrieval workflows over governed data |
| Audit service | Records security-relevant events and evidence |

## Logical architecture

```mermaid
flowchart TB
  C[Customer] --> TPP[TPP / Digital channel]
  TPP --> EDGE[Edge / DDoS / WAF]
  EDGE --> GW[API Gateway / PEP]
  GW --> AUTH[OAuth 2.0 / OIDC Authorization]
  GW --> PDP[Policy Decision Point]
  PDP --> CONSENT[Consent & Permission Service]
  GW --> RS[Financial Resource APIs]
  RS --> ADAPTER[Bank / FIP / FIU adapters]
  ADAPTER --> CORE[Core Banking / Financial Systems]
  RS --> EVENT[Governed Data Ingestion]
  EVENT --> QUALITY[Data Quality & Validation]
  QUALITY --> LAKE[Lakehouse / Warehouse]
  LAKE --> CATALOG[Metadata / Lineage / Catalog]
  LAKE --> SEM[Semantic & Metrics Layer]
  SEM --> BI[Power BI / Analytics]
  SEM --> AI[AI / ML / RAG Services]
  AI --> GUARD[AI Gateway / Guardrails]
  GUARD --> TPP
  CONSENT --> AUDIT[Audit Evidence]
  AUTH --> KMS[KMS / HSM / PKI]
  GW --> TEL[OpenTelemetry / Security Events]
  RS --> TEL
  AI --> TEL
  TEL --> SOC[SIEM / Detection / Response]
  PARTNER[Partner Registry] --> AUTH
  PARTNER --> PDP
```

## Three architectural pillars

### A. Open Banking and API integration
- Partner onboarding, client registration, certificates, callback allowlists and lifecycle status.
- Standards-based OAuth/OIDC and selected FAPI profile.
- Consent capture, versioning, expiry and revocation.
- Gateway policy enforcement plus resource-server authorisation.
- Versioned APIs, canonical domain models and ecosystem adapters.
- Contract, conformance, negative and partner interoperability tests.

### B. AI and advanced analytics
- Approved use-case registry and data access policy for each AI workflow.
- Governed ingestion and feature/semantic layers.
- Traditional ML for anomaly, risk and forecasting use cases.
- RAG over approved banking policies, product documents and operational knowledge.
- LLM gateway with model allowlists, prompt and output controls, PII handling, evaluation, traceability and cost/latency monitoring.
- Human approval for high-impact decisions; no autonomous payment or credit decision in the initial demonstrator.

### C. Enterprise data management
- Data domains, ownership, stewardship and classification.
- Batch and streaming ingestion with schema contracts.
- Data quality rules, reconciliation, freshness and exception workflow.
- Business glossary, technical catalog, lineage and metadata.
- Canonical banking models and dimensional marts.
- Semantic model and governed Power BI datasets.
- Retention, deletion, masking, access policy and audit.

## Data access sequence

1. Partner is onboarded and client credentials are approved.
2. TPP initiates the ecosystem-required authorization flow.
3. Authorization server validates client identity, redirect URI and protocol parameters.
4. Customer authenticates and sees purpose, recipient, data categories, accounts and duration.
5. Consent service records a versioned artefact and evidence of customer action.
6. Authorization server issues a short-lived, audience-restricted, sender-constrained token.
7. TPP calls gateway with token and required proof-of-possession / client certificate.
8. Gateway validates transport, client, token, route, quota and schema.
9. Resource server independently validates consent, purpose, recipient, account ownership and object-level permission.
10. Adapter retrieves only authorised data; response is minimised.
11. Data quality, lineage and disclosure events are recorded.
12. Revocation/expiry is enforced at resource servers, not merely by waiting for token expiry.

## Consent lifecycle

Model consent as an immutable, versioned artefact with explicit lifecycle states: proposed, authorised, active, paused (if permitted by ecosystem), revoked, expired and rejected. The exact state machine must be aligned to the applicable ecosystem contract.

Required attributes include customer reference, recipient/client, purpose, data categories, selected accounts/resources, frequency, validity period, policy version, timestamps, status and evidence. Never silently broaden an existing consent.

Revocation must define atomic state change, durable event publication, cache invalidation, in-flight request behaviour, idempotency, maximum propagation delay and fail-closed behaviour when current state cannot be determined.

## API gateway policy layers

1. Edge: DDoS protection, WAF, TLS and ingress controls.
2. Client: registered identity, mTLS / certificate status where required.
3. OAuth: signature, issuer, audience, expiry, scope and sender constraint.
4. FAPI: PAR, PKCE, request integrity and profile-specific controls.
5. API: method, path, content type, schema, version and payload limits.
6. Abuse: client/user/account/operation quotas and anomaly signals.
7. Application: consent, purpose, tenant, account ownership and object-level access.
8. Response: minimisation, safe errors, cache controls and redaction.
9. Evidence: correlated audit and telemetry.

Gateway authentication is not consent. The resource server must enforce final authorisation. Never trust caller-supplied customer/account IDs without binding them to authenticated identity and consent.

## Enterprise data architecture

### Ingestion
Use source-specific adapters and contract-driven ingestion. Support batch and streaming only where justified. Preserve source event IDs, event time, ingestion time, schema version and lineage identifiers. Quarantine malformed or policy-violating records.

### Data zones
- Landing/raw: encrypted, tightly restricted, short retention where possible.
- Standardised: validated, typed, deduplicated and reconciled.
- Curated: domain-aligned, quality-scored and governed.
- Serving: marts, semantic models, APIs and approved AI retrieval indexes.

Do not copy sensitive raw banking data into every zone by default. Define purpose, retention and access per dataset.

### Data quality dimensions
Completeness, validity, uniqueness, consistency, timeliness, accuracy/reconciliation and referential integrity. Each critical dataset needs a named owner, rules, thresholds, monitoring and remediation workflow.

### Metadata and lineage
Capture business glossary terms, technical schema, owner/steward, classification, source, transformation, lineage, quality score, refresh SLA, retention, access policy and downstream consumers. Propagate lineage to BI and AI outputs.

## AI and RAG architecture

1. Use case and data owner approve the purpose and permitted datasets.
2. Ingestion pipeline classifies, redacts and versions documents/records.
3. Chunking preserves source, tenant, classification, effective dates and access labels.
4. Embeddings and indexes are segregated or filtered by policy boundary.
5. Retrieval enforces the caller's identity and dataset entitlements before content reaches the model.
6. Prompt orchestration applies injection-resistant templates and tool allowlists.
7. Model output is checked for policy, sensitive data and grounding; citations point to authorised sources.
8. Evaluation measures retrieval relevance, faithfulness, answer correctness, leakage and refusal behaviour.
9. Traces record model/version, prompt template version, retrieval IDs and policy decisions without logging secrets or unnecessary PII.

Never treat vector-store filtering alone as the authorisation boundary. Do not train or fine-tune on customer data without explicit approved purpose, legal basis and governance.

## Deployment and resilience

Local: Docker Compose, synthetic data, mock FIP/TPP, local gateway and identity provider, PostgreSQL, OpenTelemetry.

Production-like: isolated edge, gateway, identity, consent, resource, adapter and data workloads; private networking; workload identity; KMS/HSM; managed databases; egress controls; central telemetry; backup and disaster recovery.

Use timeouts, bounded retries, jitter, circuit breakers, bulkheads, idempotency and back-pressure. Security/consent checks fail closed. Define RPO/RTO and test restoration and key recovery.

## Architectural decisions required

Record ADRs for gateway, identity provider, FAPI profile, consent state model, token revocation, key custody, data platform, canonical banking model, metadata/catalog, AI gateway, vector store, audit evidence, retention, cloud topology and payment boundary.
