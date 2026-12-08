# Validation Protocol (Independent Re-execution)

The validator (the Claude Code session doing the review) never stops at "trust the agent's report". Before a finding is marked validated, the validator **re-runs everything that can be re-run** and explicitly flags what cannot. This is the gate before the operator sends a report.

## Requirements for re-execution

Two things are needed: **ground truth** (source / PoC / input) and a **toolchain**. The agent provides the ground truth through the draft report (.md) plus evidence files (real requests and responses) in the target folder. The validator installs the toolchain the target needs (`sui`, `forge`, `node`, etc.) in its own environment and clones the target repository itself when it is public.

## Tiers (what can be verified)

**Tier 1: smart contract / code audit (public or attachable repository): FULL re-execution.**
Clone repo@commit independently, read the code at file:line, install the toolchain, run the PoC. Do not depend on the agent's report. Verify every code claim against the source, not against prose. This is the most verifiable tier.

**Tier 2: local runtime PoC (wasm, harness, script): re-execution IF artefacts exist.**
The agent hands over the PoC file plus input; the validator runs it in its own environment. The files are required, not a summary.

**Tier 3: live web / API findings: LIMITED.**
The validator verifies the logic and the request/response pairs provided, and may resend a single request when there is an exact reproduction plus test credentials. Hitting production repeatedly has a scope and rate cost, so this is not a free re-run. Mark it explicitly: "logic verified only, not a full re-run".

## Always recalculated independently

- **CVSS**: compute the score from the vector with the formula (never accept the number as given). A score that does not match its vector gets corrected first.
- **Contradictions**: the vector vs the "what is not proven" section, impact claims vs evidence.
- **Scope and dedup**: the asset is really in scope, and the ledger is checked so we do not duplicate ourselves.

## Gate before a report is sent

1. All handoff artefacts are present.
2. For Tier 1-2: the PoC was re-run by the validator and the broken invariant was re-asserted; code claims were confirmed against the source at file:line.
3. For Tier 3: logic and request/response were verified; the re-run limit is stated.
4. CVSS recalculated, severity honest, class not excluded, not a duplicate.
5. Anything that could not be re-executed is flagged explicitly in the verdict.

Only after this is a finding marked validated and handed to the operator to send.

## Class coverage

When closing a target, check the agent's CLASS-MATRIX.md against the 93-class matrix in `.claude/skills/bug-bounty/references/kamus-dan-kelas.md`: every class is tested, blocked or N/A, with a reason and an evidence path, and no TODO rows.

Evidence spot-check: before accepting a matrix, open several of the referenced evidence files (at random, including TESTED-NEGATIVE and N/A rows) and confirm they contain real requests/responses with the claimed number of variants. A row without an evidence file counts as untested.
