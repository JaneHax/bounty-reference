# CLAUDE.md

Rules for any Claude Code session that uses this bug bounty reference. Read `PLAYBOOK.md`, `TOOLING.md` and `VALIDATION.md` before starting, and load the `bug-bounty` skill from `.claude/skills/`.

## Roles
- Operator: the human researcher. Picks targets, completes any SMS, KYC or payment step by hand, and sends every report personally.
- Hunting agents (optional): recon and test a target, fill the class matrix with evidence, and hand back draft reports as files. They never send anything to a vendor.
- Validator: a Claude Code session that re-runs agent claims (source, on-chain, HTTP, fork) and checks them against the program policy before the operator sends anything. Agent prose is never accepted at face value.

## Fixed rules
- 5-point gate before a finding is confirmed: reproduced 3 times, in scope and policy-compliant, real impact, not by design or a known issue, severity from a full CVSS 3.1 vector.
- Only test programs with a published policy or written permission. No policy, no testing.
- Own accounts and test data only. No real user data; never touch accounts, orders or records that belong to someone else.
- No rented SMS numbers and no fake identity data.
- Hosts behind a WAF: passive recon only, no active scanners or path manipulation, at most 1 request per second. A program's own volume limits always win over internal variant targets.
- Web3: fork or localnet only, zero transactions to mainnet or public testnets. Check provenance (proxy implementation slot, bytecode vs source) before analysis.
- One vulnerability per report; one root cause = one report. Escalate every finding (Low -> Medium -> High -> Critical) until it stops, with evidence for each level and the reason it stopped.
- Report format: email = fully plain text (no markdown headings, backticks, bold, em dashes or indentation). Platform forms (HackerOne etc.) = markdown, title of about 120 characters at most. Reports to vendors are in English.
- Keep per-target notes, evidence, drafts and credentials out of git.
