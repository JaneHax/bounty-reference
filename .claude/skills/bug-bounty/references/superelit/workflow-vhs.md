# SuperElit VHS Workflow (P0-P6), policy-compliant version

Adapted from the VulnHunter-Superworkflow pipeline in SuperElit V3.2 (MIT, (c) 2026 tomzsh). The phase structure and evidence ledger are kept; the P0 auto-pass, tier E4, full dumps and the "unrestricted" doctrine are removed. The rules in `CLAUDE.md` and the program policy always win.

Core principle: scanner output or code reading is a HYPOTHESIS. It becomes a FINDING only after P4 proves real impact with controls.

## Phases (advance only when the previous phase gate passes)

| Phase | Contents | Exit gate |
|---|---|---|
| P0 Scope & policy | Read the full policy: in/out assets, forbidden methods, rate limits, reporting channel, account requirements. Check signup requirements (phone/SMS = skip the target). | Host allowlist written down, rate limit written down, accounts A/B ready. |
| P1 Modeling | Actors, roles, valuable assets, trust boundaries, invariants per flow. | Map of the CORE BUSINESS + invariant list on disk. |
| P2 Recon | Passive first (crt.sh, Wayback, JS bundles, API docs, repos, static APK). Active only when the policy allows it. | Endpoint inventory + host labels. |
| P3 Test design | Each hypothesis becomes `TST-###`: baseline, one mutation, negative control, expected result. 50-100 variations per class designed offline. | Prioritised TST list (strongest first). |
| P4 Validation | Per TST: check account ownership -> baseline -> one mutation -> observe -> negative control -> repeat -> clean up state -> store evidence `EV-###` (UTC, endpoint, actor, SHA-256, redaction). | E2/E3 evidence for access claims; reproduced 3 times. |
| P5 Triage | Root cause, chain, full CVSS 3.1, mapping to the program table, dedup against known issues. | Passes the 5-point gate in CLAUDE.md. |
| P6 Report | Package per channel (plain email / markdown form), handoff for the validator. | Complete package + handoff. |

## Evidence tiers (use the lowest tier that is enough)

- E0: static observation (version, client code). Lead only.
- E1: behavioural difference without protected impact. Strong lead.
- E2: cross-account/role proof using two accounts you own. Standard for IDOR, authorization, tenant isolation, replay.
- E3: minimal protected-state proof (canary read/write on your own record, sandbox/fork transaction).
- Tiers above E3 (real user data, real funds, persistence, service impact) are NOT done. If the only way to prove something needs them, stop and report what has been proven.

## Evidence patterns

- Unauthorized read: a record created by account B, which you own.
- Unauthorized write: change a canary field on your own record, then restore it.
- Enumeration: show the response difference on IDs you own; estimate counts from the pattern, never by downloading.
- Tokens: prove acceptance for an identity you own.
- Code execution: non-destructive marker (e.g. `id`), no persistent shell, artefacts removed.
- SSRF: your own callback; internal access proven with one minimal request.
- Financial / contract logic: sandbox or a fork pinned to a block.

## Conflicting results

Keep both results, check differences in actor/session/cache/region/state, shrink the claim to what remains observable, mark it `inconclusive` when the cause is unclear. Negative evidence is never discarded.

## Technique batteries (used in P3)

`webapp-ato-idor-bizlogic`, `webapp-failopen-authz-canonical-config`, `webapp-host-confusion-fileupload`, `injection`, `graphql-grpc`, `ai-llm`, `web3-signature-replay`, `onchain-contract-verification`. All in this folder.
