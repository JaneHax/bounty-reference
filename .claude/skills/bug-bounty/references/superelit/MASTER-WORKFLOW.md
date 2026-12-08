---
name: superelit-v3-master-workflow
description: SuperElit V3 orchestrator, this repo's version. VHS P0-P6 is the spine (evidence first); the attack-brain layer is the SuperElit batteries/bibles. "Hunt like V2.2, prove like VHS." Adapted from the SuperElit V3.0 MASTER-WORKFLOW (MIT, tomzsh); the P0 auto-pass, doctrine-soul and third-party signatures were replaced to fit CLAUDE.md.
---

# SUPERELIT MASTER WORKFLOW (VHS PRIMARY, BATTERY BACKING)

Required order: P0 -> P1 -> P2 -> P3 -> P4 -> P5 -> P6 -> (Deepen Sweep) -> DONE.
A phase is not finished until its gate passes and a checkpoint is written to disk. Scanner output is a hypothesis until P4 proves impact.

Mindset: think like the most creative attacker (every angle is tried as a hypothesis), prove with engineering discipline (baseline, mutation, negative control, real impact). When stuck, climb the pivot ladder instead of stopping; still validate before claiming.

## Two layers
1. Execution spine (primary): VHS P0-P6, details in `workflow-vhs.md`. Owns the phase order, the gates and the evidence standard.
2. Attack brain (supporting): the batteries in this folder, the field playbooks (`../field-web2.md`, `../field-sc.md`), and the skill playbooks per target class (`../web.md`, `../smart-contract.md`, `../android.md`, `../ios.md`, etc.). They feed hypotheses into P3; they never bypass the P4 gate.

Fusion contract: hunt like an attacker (no angle skipped), verify like VHS (no finding without baseline/mutation/negative control + proven impact).

## Registry

| File | Used in |
|---|---|
| `workflow-vhs.md` | every phase (spine, evidence tiers E0-E3) |
| `../field-web2.md` / `../field-sc.md` | P2-P5 (kill signals, bug classes, 5-point gate, always-rejected) |
| `webapp-ato-idor-bizlogic-battery.md` | P3 ATO/IDOR/business logic |
| `webapp-failopen-authz-canonical-config-battery.md` | P3 fail-open authz, configuration |
| `webapp-host-confusion-fileupload-battery.md` | P3 host header, uploads |
| `injection-battery.md` | P3 SQLi/NoSQLi/SSTI/CMDi/CSRF/WS/cache deception |
| `graphql-grpc-battery.md` | P3 GraphQL/gRPC |
| `ai-llm-battery.md` | P3 AI/LLM/agents (prompt injection with impact) |
| `web3-signature-replay-battery.md` | P3 signature replay |
| `onchain-contract-verification-battery.md` | P4 contract provenance/verification |
| `../android.md`, `../ios.md` | P2 static mobile |

Other SuperElit files from the full distribution (bibles, extra batteries, toolchain) may be used as TECHNIQUE references in P3/P4. Not used: `doctrine-soul.md`, `p0-authorization.md` (auto-pass), `state/engagement_auth.json` (unrestricted mode), tier E4, and the "Dendy RO" signature instruction.

## Phase router

- **P0 Scope & policy (a real gate, not an auto-pass):** read the full policy, host allowlist, rate limits, reporting channel, account requirements (phone/SMS = skip the target). A program without written authorisation is not tested.
- **P1 Modeling:** actors/objects/actions/policies/boundaries, falsifiable invariants; seed from the ATO/business-logic battery.
- **P1-research:** public hacktivity and writeups relevant to the target stack (dedup + inspiration).
- **P2 Surface map:** inventory with provenance and scope status, deny-first. Mobile: static APK/IPA.
- **P3 Test design:** `TST-###` -> `HYP-###` matrix, risk-prioritised; batteries per class; 50-100 variations per class designed and recorded.
- **P4 Validation (evidence gate):** baseline -> mutation -> negative control -> reproduce 3 times -> cleanup -> `EV-###` + SHA-256. Tiers E0-E3 only. Web3: fork PoC (Foundry/Hardhat), result PROVEN/REFUTED.
- **P5 Root cause, severity, chain:** dedup per root cause, full CVSS 3.1, mapping to the program table, chaining composite findings.
- **P6 Report & retest:** redaction, the worst PROVEN impact up front, retest before handing over, format per channel (plain email / markdown form), reporter name = your own handle.
- **Deepen sweep:** after P6, check untouched angles and variants of the findings.

## Checkpoint
After P2/P4/P5, write per-target state to disk (STATE, TST/EV ledger). Resume from disk, not from chat memory.
