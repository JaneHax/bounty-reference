# Web App / API

Production assets only when explicitly in scope. Throttle, mark dummy data, keep traffic minimal.

## Setup
- Enumerate surface: subdomains, hosts, endpoints, JS bundles, source maps, API schemas (OpenAPI/GraphQL introspection), WebSocket channels.
- Create test accounts through official signup only. Hold at least two accounts for authorization proofs.
- Capture a clean request/response baseline per endpoint before mutating.

## Attack surface
- **AuthN**: login, MFA, OAuth/SSO, password reset, magic link, account recovery, session fixation, JWT alg/claims, token lifetime and revocation.
- **AuthZ / access control**: IDOR on object/account/tenant/resource IDs, role escalation, object ownership, forced browsing to admin routes, mass-assignment.
- **Injection & SSTI**: SQL/NoSQL, command, template, header, LDAP; context-aware payloads.
- **XSS**: stored > reflected > DOM; confirm execution in a sink, note the sink and context.
- **SSRF**: URL/webhook/import/preview/PDF params; probe internal metadata and services, note the reachable target.
- **Path traversal / file**: upload type/size/path checks, download/export param traversal, unsafe processing.
- **Business logic**: billing, subscription, voucher, order, refund, quantity/price tampering, race conditions, state-machine skips.
- **Webhooks / callbacks**: signature validation, replay, nonce, expiry, recipient confusion.
- **Infra**: cache poisoning, origin exposure, CORS misconfig, cross-tenant response mixing, verbose errors / debug / config leakage.

## Evidence
- Sanitized request/response pairs showing the crossing (A's data via B's session, etc.).
- For XSS/SSRF: proof of execution or the internal response reached. Screenshot or short video when it clarifies.
- Exact URL, method, parameter, account/role used, and the state change observed.

## Severity cues
Account takeover, cross-tenant/data exposure, privilege escalation, SSRF-to-internal, RCE lead. Factor auth level and preconditions.
