# Regulatory and Standards Research Register

This file is a research register, not legal advice or a compliance attestation. Confirm the current version, applicability and entity-specific obligations with qualified UAE/India regulatory and legal specialists before implementation or production use.

## Jurisdictional separation

### India
- RBI NBFC-Account Aggregator Directions and applicable amendments.
- ReBIT Account Aggregator API specifications and ecosystem requirements.
- FIP/FIU/AA role boundaries and consent artefacts.
- Applicable RBI, DPDP and sectoral requirements depending on entity, data and processing role.

Important: the AA framework is for consent-based financial information sharing. Do not assume it authorises payment initiation.

### UAE
- Determine the currently applicable UAE Central Bank Open Finance / Open Banking framework, standards, licensing and participant requirements for the actual institution and product.
- Map participant roles, customer consent, API security, data residency, outsourcing, cloud, cyber resilience, incident reporting and privacy requirements.
- Verify whether the project is an implementation for a licensed financial institution, a technology provider, or a sandbox/reference demonstrator; obligations differ.

Do not reuse India AA assumptions as UAE Open Finance rules. Build separate ecosystem adapters and policy profiles.

## Technical standards
- OAuth 2.0 and OpenID Connect: authorization and identity foundations.
- OpenID Foundation FAPI 2.0 Security Profile and attacker model: financial-grade API security baseline where adopted by the target ecosystem.
- PAR, PKCE, sender-constrained tokens and mTLS/DPoP according to the selected profile.
- OpenAPI for API contracts; JSON Schema for payload validation.
- OpenTelemetry for traces, metrics and logs.
- OWASP API Security Top 10 and relevant application security guidance.
- NIST / ISO security and privacy frameworks as supporting control references where contractually appropriate.

## Official starting points
- RBI NBFC-AA Directions: https://www.rbi.org.in/Scripts/BS_ViewMasDirections.aspx?id=12936
- ReBIT AA API specifications: https://api.rebit.org.in/
- UAE Central Bank: https://www.centralbank.ae/
- OpenID FAPI specifications: https://openid.net/wg/fapi/specifications/
- FAPI 2.0 Security Profile: https://openid.net/specs/fapi-security-profile-2_0-final.html
- FAPI 2.0 Attacker Model: https://openid.net/specs/fapi-attacker-model-2_0-final.html
- OWASP API Security: https://owasp.org/www-project-api-security/

## Required compliance work product
For each requirement capture: source and version/date; regulated entity and role; applicable product and jurisdiction; control objective; architecture component; implementation; test evidence; owner; residual gap; approval. Do not label the platform compliant until the relevant entity has completed its formal assessment and approvals.
