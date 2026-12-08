# bounty-reference

A bug bounty reference for [Claude Code](https://claude.com/claude-code): a hunting and reporting skill with playbooks per target class, a 93-class vulnerability matrix, a policy-compliant SuperElit workflow, and an independent validation protocol.

It is built around one idea: scanner output and code reading are hypotheses. A finding only counts after it is reproduced, proven to have real impact, checked against the program policy, and scored from a full CVSS vector.

## Layout

```
.
├── CLAUDE.md                 # fixed rules for every session
├── PLAYBOOK.md               # workflow and mindset SOP
├── TOOLING.md                # tools per phase, triage, high-yield bug patterns
├── VALIDATION.md             # independent re-execution protocol
└── .claude/skills/bug-bounty/
    ├── SKILL.md              # core workflow: scope -> method -> validation -> severity -> report
    └── references/
        ├── web.md            # web app, API, GraphQL, WebSocket
        ├── field-web2.md     # field playbook for web/API targets
        ├── field-sc.md       # field playbook for smart contract targets
        ├── smart-contract.md # EVM / Solidity
        ├── sui-move.md       # Sui / Move
        ├── clmm-amm.md       # concentrated-liquidity AMM patterns
        ├── go-blockchain.md  # Go blockchain / L1 node
        ├── android.md        # Android apps
        ├── ios.md            # iOS apps
        ├── kamus-dan-kelas.md# glossary and the 93-class vulnerability matrix
        └── superelit/        # SuperElit workflow (VHS P0-P6) and technique batteries
```

`SKILL.md` is the entry point and picks the matching playbook from `references/` by target class.

## Usage

Clone the repo and open it in Claude Code; the skill loads from `.claude/skills/` and the rules from `CLAUDE.md`. It triggers on prompts such as "bug bounty", "audit this target", "is this bug valid" or "write up this finding", or directly with `/bug-bounty`.

To use the skill in other projects, copy `.claude/skills/bug-bounty/` into `~/.claude/skills/` (all projects) or into that project's `.claude/skills/`.

## Rules in short

- Only test programs with a published policy, and only in-scope assets.
- Own accounts and test data only; no real user data, no fake identities, no rented SMS numbers.
- Respect each program's limits on scanners and request volume; hosts behind a WAF get passive recon only.
- Web3 testing happens on forks or localnets, never on mainnet or public testnets.
- 5-point gate before reporting: reproduced 3 times, in scope, real impact, not by design or known, full CVSS 3.1 vector.
- One root cause per report, escalated as far as the evidence allows.

The full list is in `CLAUDE.md`.

## The 93-class matrix

For each target, keep a `CLASS-MATRIX.md` that marks every class in `references/kamus-dan-kelas.md` as TESTED-POSITIVE, TESTED-NEGATIVE, BLOCKED or N/A, with an evidence file of real requests and responses and the number of variants tried. A row without evidence counts as untested, and no TODO rows are left when a target is closed.

## Working data

Keep target notes, evidence, drafts and credentials out of git. The `.gitignore` already excludes `targets/`, `findings/`, `evidence/`, `reports/`, `loot/`, `.env*`, keys, HAR/PCAP captures and APK/IPA builds.

## License

MIT, copyright (c) 2026 Jane. See `LICENSE`.

The SuperElit workflow and batteries under `references/superelit/` are adapted from SuperElit (MIT, tomzsh and Dendy RO) and keep their original notice; see `references/superelit/LICENSE-superelit`.
