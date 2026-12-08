---
name: bug-bounty
description: >
  Hunt, validate, and report bug bounty findings on any target: Solidity / smart
  contracts, web apps, APIs, Android apps, iOS apps. Use for scoping a program,
  recon, picking attack surface, building a repeatable PoC, deciding severity,
  killing false positives, and drafting the report. Triggers on "bug bounty",
  "audit this target", "find vulns", "pentest scope", "is this bug valid",
  "write up this finding", "smart contract audit", "web/mobile security test".
---

# Bug Bounty

Operate like a paid researcher: in scope, evidence-driven, one validated finding at a time. Reward follows proven impact, never a theory.

## 0. Gate every action on scope

1. Read the program page/listing fully. Extract: in-scope assets, out-of-scope assets, severity model, reward tiers, known issues, prohibited actions, reporting channel, payout/KYC rules.
2. **Out-of-scope wins over in-scope.** An asset counts as in-scope only when it is listed explicitly.
3. An asset that looks relevant yet is unlisted → record as candidate, request scope confirmation through the official channel, hold active testing on it.
4. Confirm ownership before touching a web/app asset: DNS, cert, redirect, hosting, relation to the org.
5. Use researcher-controlled accounts and dummy data only. Log for every action: asset, endpoint/contract+chain, source IP, `User-Agent: bugbounty-<username>`, UTC timestamp, request/tx ID.

## 1. Pick the surface, then load the playbook

Identify the target class, then read the matching reference file and follow it:

- EVM / Solidity smart contract → `references/smart-contract.md` (plus `references/field-sc.md` — field playbook: pre-dive kill-signals, 10 bug-class greps, on-chain confirmation, Foundry fork PoC)
- Sui / Move smart contract → `references/sui-move.md`
- Concentrated-liquidity AMM (any chain) → also read `references/clmm-amm.md`
- Go blockchain / L1 node (Cosmos SDK, Tendermint, custom) → `references/go-blockchain.md`
- Bounty glossary + the 93-class matrix (check agent CLASS-MATRIX coverage) → `references/kamus-dan-kelas.md`
- Web app / API / GraphQL / WebSocket → `references/web.md` (plus `references/field-web2.md` — field playbook: recon one-liners, bug-class variants, chain tables, 5-point validation gate, always-rejected list, report formula)
- Android app → `references/android.md`
- iOS app → `references/ios.md`

A target spanning several classes: handle each with its own playbook, keep evidence separate.

Execution spine for every target: `references/superelit/MASTER-WORKFLOW.md` (orchestrator) + `references/superelit/workflow-vhs.md` (phases P0-P6, TST/EV ledger, evidence tiers E0-E3). Technique batteries for P3 live in `references/superelit/` (ATO/IDOR/business logic, fail-open authz, host confusion/upload, injection, GraphQL/gRPC, AI/LLM, signature replay, on-chain verification). They follow program policy; the source's unrestricted doctrine is not adopted.

## 2. Universal method

1. **Passive first.** Map the attack surface from public data, source, docs, and read-only requests before any active probe.
2. **Model the trust boundaries.** List every place where privilege, ownership, tenant, funds, or signature changes hands. Bugs live on those lines.
3. **Attack one boundary at a time** with the smallest request that would prove a crossing.
4. **Two identities.** Prove authorization gaps with two researcher accounts/wallets: A's object, B's session.
5. **State transitions.** Test before and after revoke, logout, close, liquidate, role change, upgrade, delete, invite removal.
6. **Throttle and mark.** Minimal traffic, unique markers in dummy data, access limited to the minimum that proves the issue.
7. **Stop line.** Real user data, real funds, or unclear-status environment appears → halt on that asset, flag scope review required.

## 3. Validate before you believe it (kill false positives)

A finding is real only when all hold. Drop or downgrade otherwise:

- **Reproducible** from a clean state, deterministically, more than once.
- **Impact is demonstrated,** not asserted: funds moved, state changed, data read, access gained — shown in the evidence.
- **Root cause identified** at the code/config line, not "the app behaves oddly".
- **In scope** per section 0, with the exact listing reference.
- **Not a known issue / prior-audit item / documented behavior.**
- **Severity matches real-world impact + preconditions,** not the worst case imaginable. High preconditions lower severity.
- **Not duplicate** of your own earlier finding.

Self-check each candidate: "What concretely breaks, for whom, and what must be true first?" No crisp answer → it is not ready.

## 4. Severity

Map impact to the program's own model (Immunefi for contracts, CVSS/OWASP for web/app) using demonstrated impact and realistic preconditions. Rank reportable impact:

account/wallet takeover · theft or freezing of funds · insolvency / accounting manipulation · cross-tenant exposure · privilege escalation · unauthorized data access or modification · signature/replay abuse · oracle/price manipulation with financial impact · SSRF-to-internal / RCE · sensitive data disclosure · unauthorized transaction or state change · persistent compromise.

## 5. Report (draft-only until approved)

One finding per report. Structure with plain-text or bold headings:

```
Summary
Affected Asset + Scope Reference
Severity (+ CWE/OWASP or program severity)
Vulnerability Details + Root Cause
Preconditions
Steps to Reproduce
Proof of Concept        (fork/test script, tx trace, or sanitized req/resp)
Impact                  (what was demonstrated)
Remediation
Testing Info            (source IP, UTC timeframe, UA identifier, accounts/wallets used)
```

Workflow:
1. Natural, concise, professional English. If a `humanizer` skill is present, use it on the prose.
2. Present the full draft + a verification checklist (section 3 items, each ticked with its evidence).
3. Hold. Send only on the exact command `APPROVE SEND`.
4. After sending: record submission ID / Message-ID, UTC timestamp, recipient. Watch the same thread for replies.
5. Purge obtained data once the minimum evidence and report are complete.
