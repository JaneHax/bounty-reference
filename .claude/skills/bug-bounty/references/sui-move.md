# Sui / Move Smart Contract

For Move-language contracts on Sui (broadly applicable to Aptos Move, with dialect differences). Reproduce on a local network or testnet with `sui move test`; mainnet stays untouched. A finding needs a Move test (or a transaction) that asserts the broken invariant.

## Setup
- Clone the in-scope package (e.g. the CLMM repo). Note the Move edition, Sui framework version, and which modules/functions are published (`public`/`entry`) vs internal.
- Install the Sui toolchain (`sui` CLI). Build with `sui move build`, test with `sui move test` (and `--coverage`). Use `sui client` against a local validator / devnet for transaction-level PoCs.
- Map every `public` and `entry` function, every struct with `key`/`store`, every shared object, and every capability (`*Cap`) type. Trace value through `Coin` / `Balance`.

## Move / Sui model (what differs from EVM)
- **Abilities** `copy, drop, store, key` gate what can be duplicated, discarded, stored, or made an object. A resource that can `copy` or `drop` when it should not is itself a bug.
- **Owned vs shared objects**: owned objects need the owner's signature; **shared objects can be supplied by anyone**, so every function taking a shared object must enforce its own access control.
- **No fallback / classic reentrancy**, but PTBs (programmable transaction blocks) batch and compose calls; the **hot-potato** pattern (a struct with no `drop`/`store` that must be consumed in the same tx) is Sui's flash-loan primitive.
- **Arithmetic aborts on overflow/underflow** (no silent wrap). So overflow is usually a *freeze / DoS*, and the dangerous bugs are **truncation and rounding direction**, division-before-multiplication, u64 to u128 intermediate overflow, and downcasting.
- `init` runs once at publish; the **one-time witness (OTW)** must be genuinely one-time.

## Attack surface
- **Access control**: every sensitive `public`/`entry` function (mint, admin, withdraw, set-fee, upgrade) — does it require the correct `Cap` object, is that Cap un-forgeable, and can it be transferred to an attacker? Confused-deputy via a leaked or mintable capability.
- **Shared-object authorization**: a shared pool/vault passed by an attacker — is the caller/authority checked, or can anyone mutate it?
- **Object / type confusion**: functions taking a caller-supplied object — is it asserted to belong to the right pool/market? Can an attacker pass *their own* object (same type) to act on *another's* state?
- **Coin / Balance accounting**: split/merge/join, zero-amount edges, balance conservation, rounding when converting Balance to/from Coin.
- **Arithmetic & rounding**: truncation that favors the user, division-before-multiply, intermediate overflow, cast truncation; any rounding in the user's favor that compounds.
- **Hot-potato / flash-loan**: can the obligation struct be discharged without full repayment, or routed to skip a check?
- **init / OTW / upgrade**: re-initialization, OTW forgery, unsafe package upgrade breaking struct layout or authority.
- **Dynamic fields**: unchecked `dynamic_field` / `dynamic_object_field` access, key collisions, orphaned fields.
- **Oracle / price**: manipulable feeds (note: some programs exclude oracle testing — check scope).

## Evidence
- A `sui move test` that sets up pool/account state, runs the exploit path, and `assert!`s the broken invariant (balance delta, drained pool, bypassed Cap check, bricked position). Include the failing/passing assertion.
- Or a devnet/local transaction sequence (PTB) with the tx digest and before/after object state.
- State the exact invariant violated and realistic preconditions (capital, which objects/caps the attacker must hold).

## Severity cues
Direct theft of funds, permanent freezing, and protocol insolvency sit at the top. An arithmetic-abort that freezes a pool or position is usually a freeze-class finding. Weigh capital required, whether it works under normal conditions, and whether it needs a privileged object the attacker cannot obtain.
