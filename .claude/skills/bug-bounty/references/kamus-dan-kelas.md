# Glossary and vulnerability class matrix

A bug bounty glossary plus a 93-class vulnerability matrix (71 core classes and 22 additional ones). Use it to read reports consistently and to check class coverage in a per-target CLASS-MATRIX.md.

## Terms used during validation

Programs and scope
- Bug bounty (BBP) = has a payout table. VDP = reporting channel without fixed payouts (credit / Hall of Fame).
- Safe harbor = clause promising no legal action when the policy is followed. Rules of engagement / program policy = the rules, scope, exclusions and reporting method.
- Public / private (invite-only). Managed (the platform triages) / unmanaged (straight to the internal team). White-box / source-available = reading the code is allowed.
- Asset = an authorised target. Wildcard `*.example.com` = every subdomain except the excluded ones.
- In scope / OOS. Known issue, accepted risk, by design = not a finding. Third party = usually OOS.
- Good-faith research, minimal PoC: just enough proof, then stop. PII: minimal sample, then delete.
- Scope creep = testing assets outside scope. Avoided.

Report status
- New/pending, Triaged, NMI (needs more info), Informative, Duplicate, N/A, Spam, Resolved, Retest, Disclosed.
- SLA, time to triage, time to resolution. Mediation = the platform arbitrating a dispute.
- First reporter wins; collision = two hunters find the same thing close together.

Severity and payouts
- CVSS 3.1 vector: AV, AC, PR, UI, S, C/I/A. Always recalculate the score from the vector.
- P1-P5 and VRT = Bugcrowd's scale. CWE = weakness class, CVE = identifier of a specific vulnerability.
- Bounty table/range, bonus, swag, HoF, reputation/signal/impact (H1), KYC before payout.
- Immunefi: Primacy of Impact vs Primacy of Rules.

Ways of working
- Recon, attack surface, enumeration. Black/gray/white box. Authenticated testing.
- False positive, chaining (a chain is judged as a whole), bypass (WAF/2FA/CSP controls).
- Scanner dump = tool output without impact, almost always rejected. Noise = low-quality reports.

Report contents
- Title (class + location + impact), Summary, Steps to reproduce, PoC, Impact, Root cause, Affected assets/version, Remediation, Mitigation, Workaround, References (CWE).

## Class matrix (93)

Web and API
1 XSS, 2 Reflected XSS, 3 Stored XSS, 4 DOM XSS, 5 Blind XSS, 6 Self-XSS (only when it can be chained), 7 CSRF, 8 Clickjacking (sensitive actions), 9 Open redirect (especially login/OAuth), 10 SQLi/NoSQLi, 11 Command injection, 12 SSTI, 13 LFI/RFI, 14 Path traversal, 15 XXE, 16 SSRF, 17 RCE, 18 Insecure deserialization, 19 File upload flaw, 20 IDOR, 21 BAC, 22 BFLA, 23 BOPLA, 24 Privilege escalation, 25 ATO, 26 Auth bypass, 27 Session fixation/hijacking, 28 JWT issue, 29 OAuth/OIDC flaw, 30 Password reset poisoning, 31 2FA/MFA bypass, 32 CORS misconfiguration, 33 CSRF token, 34 HTTP request smuggling, 35 Cache poisoning/deception, 36 Host header injection, 37 CRLF/response splitting, 38 HPP, 39 Mass assignment, 40 Business logic flaw, 41 Race condition/TOCTOU, 42 Information disclosure, 43 Exposed secrets, 44 Directory listing/debug endpoint, 45 Subdomain takeover, 46 Prototype pollution, 47 GraphQL issue, 48 Missing security header (only with impact)

Mobile, cloud, supply chain
49 Insecure local storage, 50 Hardcoded secret, 51 Deeplink/URL scheme abuse, 52 WebView issue, 53 Certificate pinning (the impact behind it), 54 Cloud metadata SSRF, 55 Public bucket/blob, 56 Dependency/supply chain, 57 Exposed admin panel

Web3 and smart contracts
58 Reentrancy, 59 Access control flaw, 60 Oracle manipulation, 61 Flash loan attack, 62 Signature replay, 63 Allowance/approval issue, 64 Rounding/precision, 65 First-depositor/inflation attack, 66 Integer overflow/underflow, 67 Proxy/upgradeability issue, 68 Front-running/sandwich, 69 Griefing, 70 Permanent freezing of funds, 71 Insolvency

Additional classes
72 AI/LLM prompt injection leading to data exfiltration or tool abuse, 73 AI/MCP cross-tenant leakage and tool authorization, 74 SAML (signature wrapping, assertion replay, trusted domain), 75 Passkey/WebAuthn flaw, 76 Pre-account takeover/account linking, 77 Email verification bypass/registration flaw, 78 Unicode/case normalization collision, 79 OTP/brute force on auth endpoints, 80 postMessage misconfiguration, 81 WebSocket (CSWSH, auth over WS), 82 Client-side path traversal (CSPT), 83 HTML injection/dangling markup, 84 SSRF through HTML-to-PDF/image processing, 85 Zip slip/archive extraction, 86 Legacy/shadow API, 87 CI/CD (GitHub Actions pwn request, secrets in workflows), 88 Mobile exported component/intent/IPC and Firebase misconfiguration, 89 Cookie tossing/cookie scoping, 90 Single-request app-level DoS (ReDoS, XML bomb, crash), 91 L1/node (tx/block validation, consensus, P2P crash, mempool), 92 Bridge/cross-chain message verification, 93 Governance attack, liquidation logic, ERC-4626

## How the validator uses this

- Check the agent's CLASS-MATRIX.md: every row is TESTED-POSITIVE/NEGATIVE, BLOCKED or N/A with a reason and an evidence path; no TODO rows when the target is closed.
- Classes that are often OOS on their own: 6, 8, 9, 48, 53, rate limiting without impact, scanner dumps. They only count when chained to real impact.
- For every finding, label the report with the terms above (Title, Root cause, CWE, full CVSS vector).
