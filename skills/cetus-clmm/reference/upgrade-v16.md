# CLMM v16 user integration

## Source and deployment boundary

Integration notes updated 2026-11-30. Deployment addresses and SDK compatibility require independent verification before execution.

`cetus_clmm/Published.toml` records mainnet version 16 at `0x276cc3060ce52f746c711627dcc72fb859d75f0f31f6a0ed4cfe0ff32c7fdacd`. Original type package remains `0x1eabed72c53feb3805120a081dc15963c204dc8d091542592abaf7a35689b2fb`. Integrate remains recorded at v17 (`0x9ee0534b703b14457aee7698ea3a07a5080f954ed2b7e9910fbb7a55506824fa`). The changelog still says planned/unreleased; use the publication record as a publication snapshot, not proof of the live config gate or source/bytecode equality. No on-chain verification was performed for this update.

The existing SDK pins are the previous tested matrix, not a verified v16 SDK integration. Inspect the SDK's `clmm_pool.published_at` before use; do not assume a v15 target exposes v16 behavior. For raw calls use the v16 target above only after checking the intended deployment/config. The publication record alone does not establish the live stored version gate.

## Behavior affecting ordinary users and composed transactions

- Pool/tick storage layouts remain compatible. Existing and newly created pools may use different indexing implementations; do not infer pool capabilities from package version alone.
- A temporarily unavailable pool can reject position opening, liquidity changes, swaps/loans and fee/reward collection. Read the operation-specific `is_allow_*` predicates and refresh pool state rather than repeatedly retrying a rejected transaction.
- Repay any outstanding `AddLiquidityReceipt` before a flash swap or flash loan against that same pool. Borrowing before add-liquidity repayment now aborts; finish the add/repay pair first in the PTB.
- Flash-loan fees with zero active liquidity go to the protocol; partner referral accounting follows that allocation. Do not estimate LP fee accrual from the old zero-liquidity behavior.

