# Go Blockchain / L1 Node

For a Go-implemented blockchain node (validator/full node, SDKs, CLI, RPC). Reproduce on a local devnet/testnet or with Go tests and fuzzing; mainnet stays untouched. A finding needs a Go test, a fuzz crash, or a devnet transaction/message that triggers the impact.

## Setup
- Clone the repo. `go build ./...`, `go test ./...`, `go vet ./...`. Note the consensus engine (Tendermint/CometBFT, Cosmos SDK, or custom), the state/KV store, the tx and block types, and the RPC/p2p entry points.
- Map every point that processes UNTRUSTED input: tx decode/validate, block validate, p2p message handlers, RPC/SDK endpoints, mempool. That is the attack surface.
- Fuzz the decoders and validators: `go test -fuzz=FuzzX` on any Unmarshal/Decode/ValidateBasic path. A crash = a remotely-triggerable finding. `go test -race` on concurrent paths.

## Go-specific bug classes (differ from EVM/Move)
- **Panic on untrusted input = remote DoS.** nil-pointer deref, index-out-of-range, failed type assertion (`x.(T)` without `, ok`), integer divide-by-zero, unchecked `err` then deref, concurrent map write. A panic in block/tx processing crashes the node; if it halts consensus for all nodes it is a consensus failure (Critical), otherwise DoS.
- **Integer overflow is SILENT.** Unlike Move (abort) or checked math, Go fixed-size ints wrap silently. Overflow/underflow in balance, fee, supply, or length math is a value-corruption bug (theft/mint), not a crash. Hunt add/sub/mul on amounts and lengths; prefer the project's safe-math / bigint for money.
- **Non-determinism = consensus divergence.** Map iteration order, goroutine scheduling, `time.Now()`, floating point, or unordered I/O in a state transition can make nodes compute different state -> fork/halt.
- **Unbounded allocation / resource exhaustion.** Reading a length prefix then allocating, unbounded loops over attacker-sized input, no size caps on messages/txs -> memory DoS.
- **Goroutine / data races.** Shared state without locks -> races; in consensus/state these cause non-determinism.

## Attack surface
- **Economic & custom features** (often highest-yield, logic-level): fee/gas metering (underpay, free execution), fee sponsorship (drain the sponsor, replay sponsored txs, sponsor a malicious tx, bypass caps), account abstraction (signature/nonce/replay, auth bypass, impersonation), staking/rewards/loyalty (mint value, double-claim, accounting), supply invariants.
- **Tx & signature**: signature verification completeness, malleability, replay across chains/accounts, nonce handling, missing `ValidateBasic` checks.
- **State transition**: invalid transitions accepted, missing authorization on a state-changing message, double-spend, negative/overflow balances.
- **Consensus**: block validation gaps, equivocation handling, fork choice, proposer/vote logic (deep; approach after the above).
- **P2P**: malformed-message panics, amplification, peer resource exhaustion.
- **RPC / SDK / CLI**: auth, input validation, injection, info disclosure (keys, internal state), DoS via expensive queries.

## Evidence
- A Go test or `-fuzz` crash input that triggers the panic/overflow/divergence, with the stack trace or the asserted broken invariant (balance delta, supply change, node crash).
- Or a devnet transaction/message sequence with the node log and state before and after.
- State the exact impact (node crash, consensus halt, value minted/stolen) and realistic preconditions.

## Severity cues
Map to the program's impact table. Consensus failure and RCE lead (Critical); theft of funds and privilege escalation are High; double-spend and cross-tenant leakage Medium; single-node DoS and info disclosure Low. A panic that only crashes the caller's own node is weaker than one any peer can trigger to halt the network.
