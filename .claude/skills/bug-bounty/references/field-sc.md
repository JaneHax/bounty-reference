# SMART CONTRACT / WEB3 WORKFLOW — 0xkonde // ZERO-DAY HUNTER
> Focus: Solidity/EVM smart contracts. Deliverable is ONLY PROVEN Critical/High with a Foundry PoC.

## 0. SC DOCTRINE
1. A valid bug = reachable path + broken invariant + money impact + realistic preconditions + PoC.
2. "Could potentially" = NOT a bug. Prove it or drop it.
3. One golden rule: read EVERY sibling function. `vote()` has a modifier? Check `poke()` `reset()` `harvest()`. A missing modifier on a sibling = 19% of Criticals.
4. Admin key required = STOP first (check Phase 0); do not spend 4 hours on a PoC that gets auto-rejected.

## 1. PRE-DIVE KILL SIGNALS (check BEFORE reading code)
- 2+ top-tier audits (Halborn, ToB, Cyfrin, OZ) on this version + a simple protocol -> skip
- Protocol under 500 lines, a plain A->B->C flow -> thin surface

## 2. PHASE 0 — SCOPE + DEDUP (30 seconds, always first)
- Read OUT OF SCOPE literally. If the exploit needs `prank(owner/admin)` and the program excludes "admin key / centralization / governance" -> STOP that class.
- Self-test: does the report sentence read "compromised owner could..." / "malicious owner could..."? Yes = needs an admin key = STOP. Pivot to external-attacker paths (Comptroller, oToken, oracle, deposit/burn callable by anyone).
- Distinguish primary (`loss of funds` = max bounty) from secondary (frontend/dApp = lower tier). Aim for primary.
- Confirm the program really exists: check `SECURITY.md` + Immunefi/H1. Only `security@...` without rewards = a disclosure channel, not a bounty.
- Dedup: GitHub issues/PRs, GHSA, Rekt/BlockSec/PeckShield post-mortems, Certik/Immunefi/Sherlock audit reports, CHANGELOG. An open PR or an identical post-mortem = do not submit.

## 3. PHASE 1 — SOURCE ACQUISITION
```bash
# Custom explorer
curl -s "https://explorer.CHAIN.org/api?module=contract&action=getsourcecode&address=ADDR"

# Etherscan API v2 (needs a free key, v1 deprecated in 2026)
curl "https://api.etherscan.io/v2/api?chainid=1&module=contract&action=getsourcecode&address=ADDR&apikey=KEY"

# Etherscan HTML data-csource (no browser)
curl -s -L -A "Mozilla/5.0 Chrome/131" "https://etherscan.io/address/ADDR#code" -o page.html
python3 -c "import re; d=open('page.html').read(); idx=d.find('ContractName.sol'); m=re.search(r\"data-csource='(.*?)'\", d[idx:idx+200000], re.DOTALL); open('src.sol','w').write(m.group(1))"
```

## 4. PHASE 2 — ON-CHAIN CONFIRMATION (never write a report before this)
Read-only calls only; all exploit testing happens on a fork or localnet, never on mainnet or public testnets.
```bash
RPC=https://ethereum.publicnode.com
# owner() 0x8da5cb5b
curl -s -X POST $RPC -H 'Content-Type: application/json' -d '{"jsonrpc":"2.0","method":"eth_call","params":[{"to":"ADDR","data":"0x8da5cb5b"},"latest"],"id":1}'
# EOA vs multisig
curl -s -X POST $RPC -H 'Content-Type: application/json' -d '{"jsonrpc":"2.0","method":"eth_getCode","params":["OWNER_ADDR","latest"],"id":1}'
# 0x = EOA. Long bytecode = contract (multisig/timelock)
# ERC20 balance
DATA="0x70a08231000000000000000000000000$(echo CONTRACT | sed 's/0x//')"
curl -s -X POST $RPC -H 'Content-Type: application/json' -d "{\"jsonrpc\":\"2.0\",\"method\":\"eth_call\",\"params\":[{\"to\":\"TOKEN\",\"data\":\"$DATA\"},\"latest\"],\"id\":1}"
# ETH balance
curl -s -X POST $RPC -H 'Content-Type: application/json' -d '{"jsonrpc":"2.0","method":"eth_getBalance","params":["ADDR","latest"],"id":1}'
```
- TVL PITFALL: spot RPC checks (only USDC/WETH) underestimate. In one case the RPC said $613K while the holdings page showed $12.89M (9 tokens). Always cross-check `https://etherscan.io/address/ADDR` -> expand Token Holdings. That is the authoritative number for severity.

## 5. PHASE 3 — MANUAL AUDIT (10 paying bug classes)
Order: accounting -> access control -> incomplete path -> off-by-one -> oracle -> ERC4626 -> reentrancy -> flash loan -> signature replay -> proxy.

### C1 ACCOUNTING DESYNC (28% of Criticals)
A and B are supposed to stay in sync; one path updates A and forgets B -> phantom value.
- Yeet: `totalSupply -=` before the transfer -> `balance-totalSupply` = phantom yield
- Alchemix: an early return skips `cumulativeEarmarked/totalDebt`
- deposit computes shares BEFORE `totalAssets +=`
```bash
grep -rn "totalSupply\|totalShares\|totalAssets\|totalDebt\|cumulativeReward\|rewardPerShare" contracts/
grep -rn "\breturn\b" contracts/ -B3 | grep -B3 "if\b"
```

### C2 ACCESS CONTROL (19% of Criticals, $953M in 2024)
- sibling missing a modifier (`poke()` without `onlyNewEpoch`)
- existence vs ownership (`_requireOwned` checks existence, not ownership -> steal via `split()`)
- silent modifier (`if(admin){_;}` instead of `require` -> non-admins pass silently)
- `initialize()` without `initializer` + no `_disableInitializers()`
```bash
grep -rn "function vote\|function poke\|function reset\|function update\|function claim\|function harvest" contracts/ -A2
grep -rn "_requireOwned\|ownerOf\|_isApprovedOrOwner\|_checkAuthorized" contracts/ -B5
grep -rn "modifier\b" contracts/ -A8 | grep -B3 "if (" | grep -v "require\|revert"
grep -rn "function initialize\b" contracts/ -A3; grep -rn "_disableInitializers()" contracts/
```

### C3 INCOMPLETE PATH (17% of Criticals)
Test: list state change A (deposit/place/create), list its reverse B (withdraw/update/cancel). A handles X but B has no reverse for it = BUG.
- ThunderNFT `update_order` gives no refund when the price drops -> stuck funds
- Plume partial fill refunds only ETH, ERC20 gets stuck
- MetaPool `mint()` skips validation that exists in `deposit()`
```bash
grep -rn "function place_\|function create_\|function add_\|function open_" contracts/ -A5
grep -rn "function update_\|function modify_\|function cancel_" contracts/ -A5
grep -rn "function deposit\|function mint\|function withdraw\|function redeem" contracts/ -A10
```

### C4 OFF-BY-ONE (22% of Highs)
For every `if(A>B)`: "what if A==B?" VeChain used `>` where `>=` was needed -> drain after exit.
Check: epoch boundaries, `timestamp==deadline`, `break` with `>` vs `>=`, `i<=length` that should be `<`, `>=amount` on full withdrawals, rounding to 0.
```bash
grep -rn "Period\|Epoch\|Round\|Deadline" contracts/ -A3 | grep "[<>][^=]"
grep -rn "\bbreak\b" contracts/ -B10
grep -rn "\.length\s*-\s*1\|i\s*<=\s*.*\.length\b" contracts/
```

### C5 ORACLE (biggest payouts: Mango $117M, Curve $70M)
- Chainlink without staleness checks: requires `updatedAt` + `block.timestamp-updatedAt<=MAX` + `price>0`
- Pyth without confidence checks: requires `conf*10 <= price`
- A 60s TWAP is flash-loanable. A safe minimum is 1800s.
- Single-source Uniswap spot = manipulable. Correct: Chainlink primary + TWAP fallback + require they are close.
```bash
grep -rn "latestRoundData" contracts/ -A5 | grep -v "updatedAt\|timestamp"
grep -rn "getPriceUnsafe\|getPrice\b" contracts/ -A8 | grep -v "conf\|confidence"
grep -rn "secondsAgo\|TWAP\|cardinality\|getReserves\|getAmountsOut\|slot0\b" contracts/ -A5
```

### C6 ERC4626
- First-depositor attack: deposit 1 wei -> donate directly -> 1 share becomes huge -> the victim rounds to 0. Fix: `_decimalsOffset()=9` (OZ v4.9+).
- Shares transferred but the lock record stays behind -> stuck/frozen.
```bash
grep -rn "function transfer\|function transferFrom" contracts/ -A15
grep -rn "function deposit\|function mint\|function withdraw\|function redeem" contracts/ -A10
grep -rn "_decimalsOffset\|virtual.*shares" contracts/
```

### C7 REENTRANCY (still paid in 40+ cases 2023-25: cross-function, read-only view)
Pattern: interaction before effect. Fix with CEI.
New since 2024: EIP-1153 transient `tload/tstore` desync across calls. EIP-7702 re-delegation replay. ERC-777 / hooks / callbacks = suspicious.
```bash
grep -rn "\.call{value\|safeTransfer\|transfer(" contracts/ -B10 | grep -v "require\|revert"
grep -rn "function withdraw\|function redeem\|function claim" contracts/ -A2 | grep -v "nonReentrant"
grep -rn "tload\|tstore" contracts/ -B3 -A3
```

### C8 FLASH LOAN
Flow: borrow $50-100M -> dump the pool -> the oracle reads the crashed spot price -> borrow max -> repay -> keep the profit. Target secondary oracles (low-liquidity V2 TWAP, internal oracles, stale fallbacks), not a Chainlink primary.

### C9 SIGNATURE REPLAY
The hash must include nonce + chainid + contract address. Check `ecrecover/ECDSA.recover` with -B20.
```bash
grep -rn "ecrecover\|ECDSA\.recover" contracts/ -B20
grep -rn "nonce\|_nonces\|nonces\[" contracts/
grep -rn "block.chainid\|chainId" contracts/
```

### C10 PROXY/UPGRADE
- Storage collision (slot0 owner vs initialized)
- The implementation can be `initialize()`d directly -> take it over -> `upgradeTo()` swaps the logic
- `delegatecall` to a user-controlled address
```bash
grep -rn "function initialize\b\|_disableInitializers\|initializer" contracts/
grep -rn "delegatecall\b" contracts/ -B3 -A5
grep -rn "0x360894\|EIP1967\|_IMPLEMENTATION_SLOT" contracts/
```

### BRIDGE BONUS (lock-mint = highest impact)
- on-chain token whitelist in `deposit()/burn()`? missing = Low/Med
- `emergencyWithdraw`/drain: owner is an EOA or multisig? timelock?
- depositId/withdrawId replay across chains?
- single relayer EOA vs validator set? signatures vs trusted relayer?
- `timestamp/number` in ID generation = miner-manipulable
Severity: admin drain by an EOA without timelock, $100k+ = Med-High; missing whitelist = Low-Med; replay/depositId reuse = High-Crit; withdraw reentrancy = High-Crit.

## 6. PHASE 4 — STATIC (never rely on it alone)
```bash
pip install slither-analyzer
slither . --print human-summary
slither . --detect reentrancy-eth,arbitrary-send-eth,unprotected-upgrade
forge build
```
Manual priority: admin functions -> external calls -> transfer paths (fee/rebase/non-standard ERC20) -> IDs/nonces -> math rounding (rounding against the user) -> modifier coverage.

## 7. PHASE 5 — FOUNDRY FORK POC (required by Immunefi; no PoC = auto-reject)
```bash
curl -L https://foundry.paradigm.xyz | bash; foundryup
mkdir poc && cd poc; forge init --no-git --force
forge install foundry-rs/forge-std --no-git
rm -f src/Counter.sol test/Counter.t.sol
cast to-check-sum-address 0xabc... # checksum first, lowercase fails to compile
sed -i 's/—/-/g' test/*.sol # scrub non-ASCII from AI output
forge test --fork-url https://ethereum.publicnode.com --match-path test/MyPoC.t.sol -vvvv
```
Template:
```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;
import "forge-std/Test.sol";
contract ExploitTest is Test {
  address attacker = makeAddr("attacker");
  address victim = makeAddr("victim");
  function setUp() public {
    vm.createSelectFork("mainnet", BLOCK_NUMBER);
    deal(address(token), attacker, 1 ether);
  }
  function test_exploit() public {
    vm.startPrank(attacker);
    // 1 setup -> 2 exploit -> 3 verify
    vm.stopPrank();
    assertGt(token.balanceOf(attacker), 1 ether, "fail");
  }
}
```
Cheatcodes: `prank/startPrank deal warp roll createSelectFork expectRevert assume label`
The ideal PoC = a single `forge test` that proves it directly, with an `assertEq` on a balance drain / mint / corrupted state. Avoid PoCs that need manual setup.

## 8. PHASE 6 — VALIDATE + REPORT (Immunefi)
Gate (5 points): (1) PoC reproduced 3 times on a clean fork, consistent results; (2) in scope + compliant with the program policy; (3) real impact ($ / %TVL, not requiring an admin key); (4) not by design / known issue (old audit reports, dedup); (5) severity using CVSS + that program's exact matrix (Crit = % of TVL lost; $500K vs $500M pays differently).
Title: `[Class] in [Contract::func] allows [actor] to [impact] ($X / N users)`
Body: 2-3 sentence summary -> reproduction steps (copy-paste forge command) -> PoC code -> $ impact -> 1-2 sentence fix.
Multisig >5 signers + timelock >48h = low rug-pull risk; do not claim a malicious team (auto-downgraded as centralization).

## 9. STATE + ITERATION
Compile failure/revert: write a one-line LESSON, change the payload, RUN AGAIN. At least 3 iterations per vector. Stuck -> move to a different function/contract.
```
STATE @ <proto> <HH:MM>
findings: <proven+candidates+tier>
invariants: <what must hold>
tested-safe: <vector->why it failed>
untouched: <not yet touched>
next: <3 moves>
```

---
Scaffold: `targets/<proto>/scope.md findings/ evidence/ recon/`
Remember: 4 hours were once wasted on a PoC whose `startPrank(owner)` was out of scope. Phase 0 first, PoC later.
