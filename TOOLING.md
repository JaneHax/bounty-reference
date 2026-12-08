# Bug Bounty: Tooling and Methodology

Tools per phase and the vulnerability patterns that most often produce Critical/High findings. See also [PLAYBOOK.md](PLAYBOOK.md) for the workflow.

---

## Ground Rules (read the target policy FIRST)

- Follow each program's **scope allowlist** and **exclusions**.
- Many programs forbid automated scanners, DoS, rate-limit testing and access to other users' data; check before pointing nuclei/sqlmap/ffuf at production.
- All testing on **your own accounts** (create 2 accounts for cross-account tests), **non-destructive**, **low volume** (about 1 request per second), and stop as soon as impact is proven.
- Critical/High almost always comes from **manual logic testing**, not scanners. Raw tool output is not a finding.

---

## 0. Triage Before Deep Work (step 0, the BIGGEST time saver)

Do this in the first 5 minutes, before recon, cloning or creating accounts. Abort early when the expected value is thin; this saves hours, more than any tool.

- **Reachability and gates.** Web: is there a paywall, email OTP, KYC or card checkout before the panel opens? (Example: a target whose signup needed an OTP and a card before anything opened; checking that in the first minutes would have saved every lane prepared for it.) An expensive gate that a free account cannot pass: note it and consider dropping the target.
- **Real payout.** What do the tiers pay, is it only Critical/High or Medium too, and what is the cap? (A cap around $500 means thin EV. A program paying $0 for Medium makes Medium findings worthless.) Small payout plus a hardened target = skip.
- **Submission channel.** Which email, form or platform, is PGP required? Confirm BEFORE drafting; ignore other channels.
- **Kill signals (smart contracts).** At most one top-tier audit on this version, a thick enough surface, newest or least-reviewed code = priority. Two or more top-tier audits: shift focus.
- **Where money can live.** Before auditing, map the PERMISSIONLESS entry points that move funds. If all of them are gated (operator/relayer/owner), an external Critical is close to impossible by architecture (example: a `trade()` that needs a whitelisted operator leaves an external surface of about zero).

Rule: confirm reachability, payout, channel and gates in the first minutes. Deep recon only after step 0 passes.

---

## 1. Recon and Asset Enumeration

| Need | Tool |
|---|---|
| Subdomains | subfinder, amass, assetfinder, crt.sh |
| Live hosts / tech | httpx |
| Mass resolution | dnsx, puredns |
| Assets and ports | shodan, censys, fofa |
| Leaked secrets and assets | trufflehog, gitleaks, github-dorks, github-subdomains |
| Cloud / buckets | cloud_enum, s3scanner |
| Hidden assets | tlsx, favicon hash |

## 2. Content and Endpoint Discovery

| Need | Tool |
|---|---|
| URLs and crawling | katana, gau, waybackurls, gospider |
| Path/file fuzzing | ffuf, feroxbuster, dirsearch |
| Hidden parameters | arjun, paramspider |
| Endpoints and keys in JS bundles | LinkFinder, js-beautify |
| Wordlists | SecLists, Assetnote |

## 3. Proxy and Manual Testing (CORE)

- **Burp Suite / Caido**
  - Repeater, Intruder, Turbo Intruder, Logger, Match & Replace
  - **Autorize** extension for IDOR
  - DOM Invader
  - HTTP Request Smuggler
  - InQL for GraphQL
- **mitmproxy**
- **Browser DevTools**

## 4. Scanners (supporting, targeted; respect program rules)

- **nuclei**: targeted templates, not full blast
- **nikto**
- **wpscan**
- **testssl.sh**
- **sqlmap**: only on points already suspected

## 5. API

- **Postman / curl**: test endpoint authorization
- **jwt_tool, jwt.io**: tokens: `alg: none`, weak secret, scope
- **kiterunner**: API endpoint brute forcing
- **GraphQL**: graphql-cop, clairvoyance, InQL

## 6. Mobile

- **apktool, jadx**: decompile Android
- **MobSF**: static and dynamic analysis
- **Frida, objection**: runtime, pinning bypass
- **Ghidra / Hopper**: binaries / iOS

## 7. Smart Contracts / DeFi

- **Foundry** (forge / cast / anvil), **Hardhat**: mainnet fork and PoC
- **Slither, Mythril**: Solidity static analysis
- **Tenderly**: transaction debugging and simulation

## 7b. Compile-Heavy Targets (Rust / L1 nodes: saves hours, not minutes)

Lesson from Rust L1 targets: compile churn, cargo locks and waiting are the number one time sink (one lane spent 4h15m in a sleep, rerun, lock loop). What helps:

- **Build once, test many via filters.** `cargo nextest run -E 'test(/pattern/)'` builds once and runs many tests in parallel. Avoid repeated `cargo test` that recompiles every time.
- **sccache** (shared compile cache): `export RUSTC_WRAPPER=sccache`. The first cold build still takes 5-8 minutes, but rebuilds and other lanes hit the cache in seconds, which also removes lock contention.
- **Isolate lanes without filling the disk.** A Rust target dir can be 20GB+. Do not blindly give each lane its own `CARGO_TARGET_DIR` (N x 20GB = full disk). Choose: (a) one serial warm build up front, then lanes share the artefacts, or (b) a git worktree per lane plus sccache (shared cache, fast recompiles). Watch `df -h`.
- **Event-driven waits, not sleep.** Avoid `sleep 400` and rerun: run builds/tests in the background and wake up when the process exits. Sleep-polling plus a lock on a shared repo = dead loop.
- **Recurring build recipes (write them down once).** fiber/CKB needs clang headers for rocksdb; the package name is `fnn` (not `fiber-lib`). Keep per-target recipes so the next session saves 20-40 minutes of setup.
- **Clean up after closing.** `rm -rf target` or delete 20GB+ repos once a target is done, to free disk for the next one.

## 8. Supporting Tools

| Need | Tool |
|---|---|
| SSRF / blind OAST | interactsh, Burp Collaborator |
| SSRF | SSRFmap |
| CORS | corsy |
| Prototype pollution | ppmap |
| Subdomain takeover | subzy + nuclei takeover templates |
| Callbacks | own listener / ngrok |
| Mass screenshots | gowitness, EyeWitness |

---

## Specific Vulnerability Classes That Often Reach High/Critical

- **GraphQL**: introspection, batching, IDOR
- **Race conditions**: double spend, a voucher/coupon used twice, duplicated balance (Turbo Intruder / parallel sends)
- **SSRF**: uploads, webhooks, URL previews
- **CORS misconfiguration**
- **Prototype pollution**
- **OAuth/SSO**: redirect_uri, state, token leakage leading to ATO
- **Request smuggling**
- **Subdomain takeover**

## Patterns That Produce Critical/High

Test manually, on your own accounts:

- **Payment bypass**: price/amount/currency manipulation, double spend, payment callback replay
- **IDOR** and cross-account read/write
- **Account takeover**: auth bypass, logic flaws in password reset and OTP
- **Broken API authorization** across accounts
- **Redemption / balance / voucher abuse**
