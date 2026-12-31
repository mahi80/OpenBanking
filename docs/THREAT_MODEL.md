# Threat Model

**Status:** Initial design baseline, not a completed penetration test or security certification.

## Assets
Customer identity and authentication factors; financial data; account references; consent artefacts; partner credentials; certificates and private keys; tokens and authorization codes; metadata and lineage; feature and vector stores; prompts and model outputs; audit evidence; pipeline credentials and deployment identities.

## Trust boundaries
1. Customer device to bank / identity provider.
2. TPP to public edge and gateway.
3. Gateway to identity, consent and resource services.
4. Platform to FIP/FIU/AA and other financial participants.
5. Workloads to databases, caches, queues, object storage and KMS/HSM.
6. Data ingestion to curated lakehouse and analytics.
7. AI orchestration to retrieval indexes, model providers and tools.
8. CI/CD to source control, registries and production.
9. Operators to privileged control plane and audit evidence.

## Abuse cases and controls

| Threat | Example | Required mitigation and evidence |
|---|---|---|
| BOLA / IDOR | Change account ID to another customer | Resource-level ownership and consent checks; cross-tenant negative tests |
| Consent substitution | Alter purpose, account or recipient | Bind consent to customer, client, purpose, resource and version; integrity tests |
| Consent replay | Reuse old or revoked consent | Nonce/state, expiry, replay protection and current-state checks |
| Authorization code theft | Intercept redirect code | PKCE, exact redirect matching, one-time code, short lifetime |
| Login/consent CSRF | Trick user into approving attacker request | state, nonce, issuer binding and clear consent UX |
| Token theft | Token exposed in logs or browser storage | Sender-constrained tokens, short TTL, secure storage and redaction |
| JWT confusion | Accept wrong issuer/audience/algorithm | Strict issuer, audience, algorithm and key allowlists |
| Certificate compromise | Partner private key stolen | Rotation, revocation, incident playbook and certificate inventory |
| SSRF | Malicious callback targets cloud metadata | Egress allowlist, DNS/IP validation, block private/link-local ranges |
| API scraping | Enumerate accounts or transactions | Per-client/user/object quotas, pagination caps and detection |
| Gateway bypass | Call internal service directly | Private ingress, workload identity and network policy tests |
| Cache leakage | Shared cache returns another user's data | No-store for sensitive responses by default; isolation tests |
| Data poisoning | Malformed or manipulated source records | Schema contracts, provenance, reconciliation and quarantine |
| Metadata leakage | Catalog reveals sensitive dataset details | Catalog RBAC, classification-aware search and audit |
| RAG prompt injection | Document instructs model to reveal secrets | Treat retrieved text as untrusted, isolate tools, instruction hierarchy and tests |
| Cross-tenant retrieval | Vector search returns another tenant's chunks | Authorise before retrieval, tenant isolation and leakage tests |
| Model data leakage | Prompt/output contains PII or secrets | DLP, redaction, provider controls, retention and output inspection |
| Hallucinated banking advice | Unsupported output presented as fact | Grounding, citations, evaluation and human review for consequential use |
| Model/tool abuse | Prompt causes unauthorised tool call | Tool allowlist, per-action authorisation and approval gates |
| Supply-chain compromise | Malicious dependency or artifact | SCA, SBOM, provenance, signed artifacts and protected workflows |
| Privileged misuse | Operator changes consent/partner status | Least privilege, dual control, JIT access and immutable audit |

## Security invariants

- No data disclosure without valid consent and resource-level authorisation.
- A token never substitutes for consent.
- No cross-customer or cross-tenant access.
- No raw secrets, tokens or unnecessary PII in logs.
- No AI retrieval before access filtering and authorisation.
- No model-triggered financial action without separately authorised deterministic controls and human approval where required.
- Revocation must have a defined and tested enforcement latency.
- Unknown policy/consent state fails closed for protected data.

## Validation
Build automated negative tests for every invariant; run API fuzzing, auth-flow tests, token mutation tests, replay tests, BOLA tests, tenant-isolation tests, prompt-injection and retrieval-leakage tests, dependency scans and operational tabletop exercises. Record evidence and residual risk per control.
