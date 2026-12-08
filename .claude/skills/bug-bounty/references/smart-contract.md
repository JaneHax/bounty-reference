# Smart Contract / Solidity

Reproduce on a fork or testnet with simulated funds. Prove impact with a deterministic, repeatable test (Foundry `forge test` preferred, Hardhat fine). Mainnet stays read-only.

## Setup
- Pull verified source from the explorer; confirm the on-chain bytecode matches. Note compiler version, optimizer, chain, proxy pattern.
- Build a local fork at a recent block. Fund researcher-controlled accounts with simulated balances.
- Map contracts, roles, external calls, and value flow before writing any exploit.

## Attack surface
- **Accounting / balance integrity**: deposit, withdraw, allocation, PnL, funding, fees, rounding, precision, solvency. Hunt for paths that mint value from nothing or drain more than owed.
- **Access control**: every privileged function — who may call it, modifier correctness, role init, ownership transfer, missing checks on upgrade/admin paths.
- **Signatures / intents**: ECDSA recovery, EIP-712 domain, nonce, replay across chains/contracts, expiry, malleability.
- **Reentrancy & ordering**: external call before state write, cross-function and read-only reentrancy, multi-step settlement interleaving.
- **Oracle / price**: manipulable spot price, stale data, single-source feed, TWAP window, flash-loan-driven moves.
- **Math**: unchecked blocks, overflow/underflow boundaries, division-before-multiplication, decimal mismatch, downcast truncation.
- **Upgradeability**: storage collision, uninitialized implementation, `delegatecall` targets, selector clashes (diamonds).
- **Economic / MEV**: sandwich, liquidation griefing, first-depositor, donation/share-inflation, griefing via dust.

## Evidence
- A `forge` test (or script) that sets up state, runs the exploit, and asserts the broken invariant (balance delta, drained pool, bypassed guard).
- Attach the test file, the failing/passing assertion, and a trace (`forge test -vvvv` or `cast run`).
- State the exact invariant violated and the realistic on-chain preconditions (capital, roles, timing).

## Severity cues
Direct theft / freezing of funds and protocol insolvency sit at the top. Weigh capital required, roles needed, and whether it works under normal network conditions.
