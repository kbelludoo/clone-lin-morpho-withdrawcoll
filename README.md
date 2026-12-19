# clone-lin-morpho-withdrawcoll

Experimental **LIN** clone of Morpho Blue `withdrawCollateral` leftover
(uint64-scale created leftover of `lastUpdate!=0` `MARKET_NOT_CREATED`;
zero leftover of `assets!=0` `ZERO_ASSETS` unlike withdraw leftover of
`exactlyOneZero`;
receiver leftover of `receiver!=0` `ZERO_ADDRESS`;
auth leftover of `sender==onBehalf` or `isAuthorized` unlike
`supplyCollateral` anyone;
accrue leftover of CALL `_accrueInterest` unlike `supplyCollateral` skip;
shares leftover of no `toSharesUp`/`toAssetsDown`;
healthy leftover of remaining `coll.wMulDown(lltv)>=borrowed` after sub
`INSUFFICIENT_COLLATERAL`;
then `collateral -= assets`).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [morpho-org/morpho-blue](https://github.com/morpho-org/morpho-blue) `a4e7e59d1260200a3e40ada6de1a4414d151ac25`
  - `src/Morpho.sol` sha256 `bc0f0e49d54ccc94557b20b1a1d962f6b64bb3cd7c57c1e74f76e51a47ffa0f6` blob `ab064b646bf161b1510e2575a99412cdc2a43ebb` (GPL-2.0-or-later)
  - This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_morpho_withdrawcoll.lin`](src/lin_morpho_withdrawcoll.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/morpho_withdrawcoll_c11.c`](test/oracles/morpho_withdrawcoll_c11.c)
- **Transpilable kernel:** [`test/oracles/morpho_withdrawcoll_kernel.c`](test/oracles/morpho_withdrawcoll_kernel.c)
- **Proofs (lin-open only):** `examples/morpho_withdrawcoll/` and `make morpho-withdrawcoll-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet uint256/uint128/mapping/Yul/keccak/ecrecover/unchecked/address/onlyOwner/msg.sender/emit/IOracle/toAssetsUp/safeTransfer. Not a production Morpho Blue collateral path.

Named goldens (uint64-scale leftover of `withdrawCollateral`):

| id | leftover of | result |
|---|---|---|
| created(0) | MARKET_NOT_CREATED | **0** |
| created(1) | lastUpdate!=0 | **1** |
| zero(0) | ZERO_ASSETS | **1** |
| zero_ok(1000) | assets path | **1** |
| recv(0) | ZERO_ADDRESS | **0** |
| auth(1,1,0) | sender==onBehalf | **1** |
| auth(1,2,0) | UNAUTHORIZED | **0** |
| auth(1,2,1) | isAuthorized | **1** |
| anyone_ok() | isAuthorized required unlike supplyCollateral | **0** |
| accrue() | CALL _accrueInterest unlike supplyCollateral skip | **1** |
| uses_shares() | no share conversion | **0** |
| healthy(1000,860,8600) | 86% of 1000 | **1** |
| healthy(1000,861,8600) | INSUFFICIENT_COLLATERAL | **0** |
| ok(1000,400,1,1,2000,0,8600) | first withdrawCollateral | **1** |
| next(2000,1000,1000,1,1,0,8600) | coll 2000→1000 | **1000** |
| next(2000,2000,1000,1,1,0,8600) | full drain borrowed=0 | **0** |
| is_coll(1000) | remaining mapping write | **1** |
| host I64MIN / I64MAX*lltv | uint256/uint128 | **ok=0** |

lastUpdate, assets, receiver, auth, coll, borrowed and lltv are function arguments
(Solidity uses `mapping`, keccak `MarketParams.id`, `uint128` sub,
`_isSenderAuthorized`, `_accrueInterest`, `_isHealthy`/`IOracle`,
`safeTransfer`, and `emit`).
Distinct from `supplyCollateral` leftover of skip accrue + anyone + `coll+=assets`
(`clone-lin-morpho-supplycoll`),
`withdraw` leftover of `exactlyOneZero` + `toSharesUp`/`toAssetsDown`
(`clone-lin-morpho-withdraw`),
`supply` leftover, `borrow` leftover, `repay` leftover,
`createMarket` leftover, `setFee` leftover, `_accrueInterest` leftover,
liquidate leftover LIF/isHealthy/seize, liquidate leftover bad-debt,
MathLib leftover, AdaptiveCurveIRM leftover, and SharesMathLib leftover.

## Reproduce proofs (in lin-open)

```
make morpho-withdrawcoll-proof
```

## Not claimed

uint256 / uint128 / mapping / Yul / keccak256 / ecrecover / unchecked /
`address` / `onlyOwner` / `msg.sender` / `emit` / `IOracle` / `toAssetsUp` /
`safeTransfer`. LIN replacing Morpho or the EVM. TVL or dollar savings.
zk soundness.
