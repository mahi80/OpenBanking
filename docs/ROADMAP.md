# Delivery Roadmap — C5i JD Alignment

The roadmap demonstrates hands-on technical leadership across Open Banking/API integration, AI/advanced analytics and enterprise data management. It is an engineering plan, not a promise of regulatory certification.

## Phase 0 — Architecture, scope and governance
- [ ] Define ecosystem roles and target jurisdiction(s): UAE Open Finance, India AA, or both as separate adapters.
- [ ] Create context, container, deployment and sequence diagrams.
- [ ] Create data classification, threat model, privacy and retention baseline.
- [ ] Create ADRs for gateway, identity, consent, data platform and AI.
- [ ] Build regulatory/standards applicability matrix with legal/compliance review owner.
**Exit:** approved architecture baseline, explicit non-goals, traceable risks and decisions.

## Phase 1 — Platform foundation
- [ ] Choose one primary service language and establish service template.
- [ ] Docker Compose local stack with synthetic data and mock participants.
- [ ] CI: lint, unit, integration, SAST, SCA, secret scan, container and IaC scan.
- [ ] OpenTelemetry traces, metrics and structured redacted logs.
- [ ] Environment configuration and secrets/KMS abstraction.
**Exit:** reproducible local setup and green baseline CI with no committed secrets.

## Phase 2 — Partner, identity and API gateway
- [ ] Partner registry and governed onboarding/offboarding workflow.
- [ ] OAuth/OIDC client registration and exact redirect URI allowlist.
- [ ] FAPI profile decision; implement PAR/PKCE and sender constraint as applicable.
- [ ] Certificate inventory, rotation, revocation and JWKS lifecycle.
- [ ] Gateway policy for token, route, schema, rate, payload and request controls.
- [ ] Negative tests for issuer/audience/expiry/algorithm/replay and gateway bypass.
**Exit:** a mock TPP can securely authenticate and call a protected synthetic API.

## Phase 3 — Consent and financial APIs
- [ ] Versioned consent model with purpose, recipient, accounts, data categories and validity.
- [ ] Consent review, expiry, revocation and evidence.
- [ ] Resource-server checks for current consent and object ownership.
- [ ] Account, balance and transaction read APIs using synthetic data.
- [ ] Contract tests and API versioning policy.
- [ ] Revocation propagation and in-flight request tests.
**Exit:** customer-authorised mock TPP data flow with tested denial cases.

## Phase 4 — Enterprise data management
- [ ] Define canonical customer/account/transaction reference model.
- [ ] Source contracts, schema registry/versioning and ingestion framework.
- [ ] Raw/standardised/curated/serving zone design.
- [ ] Data quality rules: completeness, validity, uniqueness, consistency, timeliness and reconciliation.
- [ ] Metadata catalog, glossary, ownership, classification and lineage.
- [ ] Curated marts and semantic model.
- [ ] Power BI dashboard for data quality, freshness, API usage and operational KPIs.
**Exit:** traceable source-to-report lineage, monitored quality and governed access.

## Phase 5 — AI and advanced analytics
- [ ] Use-case register and data approval workflow.
- [ ] Baseline anomaly detection for API abuse or synthetic transaction patterns.
- [ ] RAG over approved policy/product/operational documents with access-aware retrieval.
- [ ] LLM gateway, prompt/version management, tool allowlist and PII safeguards.
- [ ] Evaluation set for retrieval relevance, groundedness, correctness, leakage and refusal.
- [ ] Human review and audit for consequential decisions.
**Exit:** demonstrable AI use case with measurable quality, access enforcement and traceable evidence.

## Phase 6 — India and UAE interoperability adapters
- [ ] ReBIT AA adapter against current published specifications and sandbox where access is available.
- [ ] UAE Open Finance / relevant central-bank framework applicability analysis.
- [ ] Participant-specific trust, consent, security and API contract mapping.
- [ ] Contract and certification preparation tests; no certification claim without formal result.
**Exit:** documented adapter conformance evidence and open gaps. Treat India AA and UAE Open Finance as distinct regulatory ecosystems.

## Phase 7 — Security, reliability and operations
- [ ] FAPI conformance and negative security test suite.
- [ ] BOLA, tenant isolation, replay, SSRF, rate-limit and abuse tests.
- [ ] SAST/SCA/SBOM, signed artifacts and deployment policy.
- [ ] SIEM detections, alert runbooks and incident exercises.
- [ ] Load, soak, failover, restore and key recovery tests.
- [ ] SLOs, RPO/RTO and capacity model.
**Exit:** evidence-backed operational readiness review; unresolved risks documented.

## Phase 8 — Separate payment integration (optional)
- [ ] Define separately authorised payment participant and applicable scheme rules.
- [ ] Separate API product, credentials, transaction consent, idempotency and fraud controls.
- [ ] Do not route payment initiation through AA assumptions.
**Exit:** independent approval and architecture review before implementation.

## Leadership deliverables
Architecture vision and trade-offs; delivery plan; engineering standards; security and data governance controls; stakeholder decisions; quality gates; risk register; production runbooks; measurable outcomes.
