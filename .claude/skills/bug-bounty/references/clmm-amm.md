# Concentrated-Liquidity AMM (CLMM) bug patterns

Use alongside the chain playbook (`sui-move.md` for Sui/Move, `smart-contract.md` for EVM). A CLMM is Uniswap-V3-style concentrated liquidity: ticks, per-position liquidity, and fee-growth accounting. It is math-heavy and the bugs are subtle; it is also heavily audited, so go deep on one path rather than wide.

## Map first
- Identify the math modules: tick <-> sqrtPrice conversion, swap-step math, liquidity math, fee-growth accounting, position management (mint/burn/collect).
- Note the fixed-point representation (Q64.64, Q96, u128/u256) and every place a value is cast, truncated, or rounded.

## High-yield bug classes
- **Rounding direction**: the invariant is *always round in the protocol's favor* — amountIn up, amountOut down, liquidity owed up, fees owed down. Any single rounding in the user's favor compounds into a drain over many swaps. This is the number-one CLMM bug.
- **Fee-growth subtraction wraparound (porting bug)**: Uniswap V3 computes `feeGrowthInside = feeGrowthGlobal - feeGrowthBelow - feeGrowthAbove` relying on **intentional unsigned underflow wraparound**. On Move/Rust, where subtraction **aborts** (or on any checked-math port), a naive port either **bricks positions** (freeze) or, if "fixed" by clamping, **miscredits fees** (theft). How the clone handles this subtraction is a prime candidate.
- **Tick math**: tick->sqrtPrice and back rounding, tick-spacing enforcement, tick-bitmap next-initialized-tick, liquidityNet sign on cross, off-by-one at tick boundaries.
- **Liquidity accounting**: liquidityGross/liquidityNet updates on mint/burn, active liquidity on tick crossing, under/overflow of liquidity on add/remove.
- **Swap math**: per-step amount computation, sqrtPrice not moving past the target, exact-in vs exact-out asymmetry, zero-liquidity ranges, price-limit handling.
- **Position / fees**: feeGrowthInside snapshot at mint vs collect, tokensOwed accumulation, collecting more than earned, principal vs fee separation.
- **Initialization**: first-deposit / uninitialized-pool edges (some programs exclude pre-provideLP losses — check scope), price-initialization manipulation.

## PoC target
Show a concrete sequence (swaps + mint/burn/collect) where an invariant breaks: the pool pays out more than it took in, a position collects fees it never earned, a position/pool is permanently bricked (freeze), or liquidity/price reaches an inconsistent state. Assert the token-balance delta or the frozen state in a test.

## Reference incidents to study
- Uniswap V3 math (the canonical spec) and its rounding rules.
- Sui CLMM deployments and their audits (e.g. Cetus) and public post-mortems.
- Audit reports from firms doing Move/Sui DeFi (OtterSec, Zellic, MoveBit) for recurring CLMM finding patterns.
