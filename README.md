# Open Banking & Financial API Security Platform

> A jurisdiction-aware enterprise reference platform spanning Open Banking/API integration, AI and advanced analytics, and enterprise data management.

**Status:** Architecture / foundation phase  
**Repository intent:** Enterprise reference implementation and architect-level demonstrator. This is not a licensed bank, Account Aggregator, payment system, or regulatory certification.

## Vision

Build a secure, observable and interoperable platform that demonstrates how regulated financial participants can expose approved services, govern enterprise data, and deliver AI-assisted insight without weakening customer privacy, consent or operational controls.

The platform will cover:

- Partner / Third-Party Provider (TPP) onboarding and lifecycle.
- Customer authentication, consent capture, consent lifecycle and revocation.
- OAuth 2.0 / OpenID Connect with a FAPI 2.0-aligned security profile.
- Strong client authentication, sender-constrained access tokens and certificate lifecycle.
- API gateway policy enforcement, schema validation, throttling and abuse protection.
- Financial data APIs and participant-specific adapters.
- Tamper-evident audit trails, security telemetry and operational observability.
- Conformance, contract, resilience, privacy and adversarial security testing.

## Jurisdictional boundary

The target role and platform vision include UAE banking/Open Finance considerations as well as the India Account Aggregator ecosystem. These must be treated as separate regulatory and technical profiles, not merged into one assumed standard. UAE applicability must be assessed against the current Central Bank framework and the actual regulated entity, product and participant role. India AA obligations and FIP/FIU/AA roles must be modelled separately.

## Important India-specific boundary

India's Account Aggregator (AA) ecosystem is a consent-based financial information sharing framework. The RBI AA Directions impose specific obligations on regulated NBFC-AAs, including explicit customer consent and restrictions on the AA's activities. An AA must not be treated as a payment initiation channel. Payment initiation, UPI or other transaction capabilities must be modelled as separate integrations with the relevant regulated entities, network rules and authorisations.

The implementation must distinguish these roles rather than collapsing them into a generic "open banking" service:

- **AA:** consent manager / information-sharing intermediary within the applicable regulatory perimeter.
- **FIP:** source of financial information.
- **FIU:** recipient using information for an authorised purpose.
- **Bank / ASPSP:** account-servicing institution and API provider in applicable ecosystems.
- **TPP:** third-party application, subject to ecosystem onboarding and authorisation.
- **Payment participant:** separately authorised participant for payment initiation or execution.

Regulatory applicability must be validated for the actual entity, role, product and jurisdiction before any production use.

## Architecture principles

1. **Consent before data:** no data retrieval or disclosure without a valid, purpose-bound, customer-authorised consent.
2. **Least privilege:** narrow scopes, account-level permissions, short token lifetimes and explicit audience restrictions.
3. **Standards before custom crypto:** use established OAuth/OIDC/FAPI implementations and vetted cryptographic libraries.
4. **Zero trust:** authenticate and authorise every service and partner boundary; do not trust network location.
5. **Data minimisation:** collect, process, retain and log only what is necessary for the defined purpose.
6. **Security by default:** deny by default; fail closed for security-critical policy and consent checks.
7. **Separation of duties:** identity, consent, policy, gateway, resource and audit responsibilities remain independently enforceable.
8. **Evidence over claims:** security controls must have automated tests, operational evidence and traceable requirements.
9. **Cloud-neutral core:** keep domain and policy logic portable; use provider-specific adapters for gateways, KMS/HSM, identity and telemetry.
10. **No production claims without proof:** passing unit tests is not regulatory compliance, certification or a production-readiness assessment.

## Reference architecture

```mermaid
flowchart TB
  C[Customer] --> TPP[Third-party application]
  TPP --> EDGE[DNS / CDN / DDoS / WAF]
  EDGE --> GW[API Gateway / Policy Enforcement]
  GW --> AUTH[OAuth 2.0 / OIDC Authorization Server]
  GW --> PDP[Policy Decision Point]
  PDP --> CONSENT[Consent & Permission Service]
  GW --> RS[Financial Resource APIs]
  RS --> ADAPTER[Bank / FIP / FIU adapters]
  ADAPTER --> CORE[Core Banking / Financial Systems]
  CONSENT --> AUDIT[Append-only Audit Evidence]
  AUTH --> KMS[KMS / HSM / PKI]
  GW --> TELEMETRY[Security Telemetry]
  RS --> TELEMETRY
  AUTH --> TELEMETRY
  TELEMETRY --> SOC[SIEM / Detection / Response]
  PARTNER[Partner Directory & Onboarding] --> AUTH
  PARTNER --> PDP
```

The diagram is logical, not a claim that one service should own all these responsibilities. Deployments may use managed gateway and identity products, but security decisions must remain explicit and testable.

## Security baseline

- FAPI 2.0 Security Profile and its attacker model as the target profile where the ecosystem supports it.
- OAuth 2.0 Authorization Code flow with PAR and PKCE as required by the selected profile; no implicit grant or resource-owner password credentials.
- Sender-constrained tokens (for example, DPoP or mTLS-bound tokens as dictated by the chosen profile and ecosystem).
- Strict issuer, audience, expiry, not-before, scope, client and proof-of-possession validation.
- Asymmetric signing keys with rotation, revocation, JWKS publication and emergency rollover procedures.
- TLS 1.2+ minimum with TLS 1.3 preferred; mTLS where required by the trust framework.
- Consent-bound authorisation enforced at the resource server, not only at the gateway.
- Object-level authorisation to prevent BOLA/IDOR and cross-customer access.
- Rate limits and quotas by client, user, endpoint, risk and cost.
- Request size, content-type, schema, method and protocol validation.
- Replay protection, idempotency and transaction-specific controls where applicable.
- Secrets in a managed secrets store; keys in KMS/HSM; no secrets in source, logs or images.
- PII-safe logs, immutable audit evidence, retention controls and access reviews.
- Secure SDLC: SAST, SCA, secret scanning, IaC scanning, container scanning, SBOM and signed build provenance.

## Proposed implementation stack

Keep the domain architecture independent of vendors. A practical reference deployment could use:

| Concern | Reference options |
|---|---|
| API gateway | Kong, Apigee, Azure API Management, AWS API Gateway |
| Identity / OAuth | Keycloak for lab; enterprise IdP / certified implementation for production |
| Services | Java + Spring Boot or Python + FastAPI; choose one primary service language |
| Data | PostgreSQL for transactional metadata; Redis only for ephemeral state / rate limits |
| Eventing | Kafka or a managed equivalent for domain events |
| Secrets / keys | Cloud KMS or HSM-backed PKI |
| Runtime | Docker locally; Kubernetes for a production-like deployment |
| Observability | OpenTelemetry, Prometheus, Grafana, centralised logs |
| Security operations | SIEM integration plus deterministic detection rules first |
| Policy | Explicit policy service / OPA where policy complexity justifies it |

These are candidate technologies, not decisions to adopt every product. Avoid premature microservices and avoid building a custom authorisation server or cryptographic protocol.

## Alignment to the Technical Lead — Open Banking, AI & Data role

The project explicitly demonstrates the three core pillars in the role: Open Banking/API integration; AI, ML, GenAI, LLM and RAG; and enterprise data architecture, quality and metadata management. Supporting capabilities include security/privacy, data warehousing and ETL/ELT, cloud architecture, Power BI/BI, SQL/Python and DevOps.

See [Architecture](docs/ARCHITECTURE.md), [Threat Model](docs/THREAT_MODEL.md), [Roadmap](docs/ROADMAP.md), [Security Controls](docs/SECURITY_CONTROLS.md), [Test Strategy](docs/TEST_STRATEGY.md), and [Regulatory & Standards Register](docs/REGULATORY_AND_STANDARDS.md).

## Delivery roadmap

| Phase | Outcome |
|---|---|
| 0. Architecture & threat model | Actors, trust boundaries, regulatory mapping, abuse cases, ADRs |
| 1. Secure platform foundation | Local environment, CI, secrets, service skeleton, telemetry |
| 2. Partner and identity | Partner registry, client authentication, OAuth/OIDC, key lifecycle |
| 3. Consent and policy | Consent artefact, lifecycle, purpose/scope binding, revocation |
| 4. Gateway and resource APIs | Gateway policies, account/transaction read APIs, object-level checks |
| 5. India AA interoperability | FIP/FIU/AA adapters against published ReBIT specifications and sandbox |
| 6. Security engineering | FAPI conformance tests, threat simulations, SAST/SCA, resilience |
| 7. Operations & governance | Dashboards, runbooks, incident response, audit evidence, deployment |
| 8. Optional payment boundary | Separate payment-participant integration, never conflated with AA |

## Repository map

- `docs/ARCHITECTURE.md` — logical and deployment architecture, flows and boundaries.
- `docs/THREAT_MODEL.md` — assets, trust boundaries, abuse cases and mitigations.
- `docs/SECURITY_CONTROLS.md` — control catalogue and verification evidence.
- `docs/ROADMAP.md` — sequenced engineering backlog and acceptance criteria.
- `docs/ADRS/` — architecture decision records.
- `docs/REGULATORY_AND_STANDARDS.md` — standards and regulatory source register.
- `docs/TEST_STRATEGY.md` — test pyramid, conformance and adversarial testing.

## Non-goals for the initial release

- Holding customer funds, operating a bank, or becoming an NBFC-AA.
- Direct production connectivity to real customer accounts.
- Claiming RBI, NPCI, FAPI or other certification without formal evidence.
- Building payment rails or a UPI switch.
- Storing raw financial information without an approved purpose, legal basis, retention model and explicit architecture review.
- Replacing a bank's core banking, fraud, IAM, consent or regulatory systems.

## First engineering rule

Start with a threat model and executable security requirements. Do not begin by exposing endpoints and adding security afterwards. Every API must have an owner, data classification, consent requirement, authorisation policy, abuse case, audit event and automated negative test.

## References

- [RBI NBFC-AA Directions, 2025](https://www.rbi.org.in/Scripts/BS_ViewMasDirections.aspx?id=12936)
- [RBI NBFC-AA Directions, 2016 (historical / prior consolidated direction)](https://www.rbi.org.in/scripts/BS_ViewMasDirections.aspx?id=10598)
- [ReBIT Account Aggregator API specifications](https://api.rebit.org.in/)
- [OpenID Foundation FAPI 2.0 Security Profile](https://openid.net/specs/fapi-security-profile-2_0-final.html)
- [FAPI 2.0 Attacker Model](https://openid.net/specs/fapi-attacker-model-2_0-final.html)
- [OpenID Foundation FAPI specifications](https://openid.net/wg/fapi/specifications/)

---

**Current state:** Architecture charter, detailed architecture, threat model, JD-aligned roadmap, security controls, test strategy and regulatory research register are committed. Runtime implementation, security validation, ecosystem conformance and production readiness remain future work.
