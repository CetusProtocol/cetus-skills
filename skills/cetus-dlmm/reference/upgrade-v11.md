# DLMM v11 user integration

## Mainnet verification (2026-11-30)

Read the UpgradeCap objects through mainnet GraphQL (`https://graphql.mainnet.sui.io/graphql`), using `object(address: ...) { asMoveObject { contents { json } } }`. These capability fields establish the latest package/version in their upgrade lineage; SDK pins and historical publication files do not.

| Package | UpgradeCap | Latest package | Version |
|---|---|---|---|
| DLMM | `0x883a59d1e4d83e3628042d694087de8c1d252a387d02283766b7abc1d49ab985` | `0xd556a2571807fd67c1ad2aacd8f599db71da558edaef992caa64de96f5ce3cb5` | 11 |
| Router | `0x489f5be1fa69a07b6526dbde33e560084191a960e6e9a2e091a5eb2ae486b7cc` | `0x9a995ad6e55a9f31dbf78d1862afa4dcb7d05f1cbc9f3193ad36d5b4db0a8663` | 9 |

Original type identities remain unchanged. UpgradeCap publication version is distinct from the protocol gate and per-pool state. Resolve current deployment through [Move Registry](https://www.moveregistry.com/package/@cetuspackages/dlmm) or UpgradeCap before future releases. The previous pinned SDK matrix is historical; verify its call targets and V2 accounting support before using it for v11.

## Growth Accounting V2

Fees and rewards accumulate as checked `u256` values. Do not truncate growth/checkpoint values to u128 or JS numbers, and do not infer full-width values from legacy getter projections. Use `pool::fetch_bins_v2` (`BinInfoV2`) and `pool::position_growth_v2_page` for paginated checkpoints, with the V2 growth-view accessors. Preserve full integers as strings/BigInt. Legacy reward-list projections remain available; raw packed storage is not a plain reward array. `BinGrowthExpanded` and `PositionCheckpointExpanded` are storage transition events, not new user deposits.

Zero-payout partial withdrawals now abort; a full exit from a bin remains allowed. Refresh shares and simulate the actual requested withdrawal. A close certificate can return zero for an initialized reward type without a position-owned slot. Neighbor-bin lookup happens only if a swap is still unfilled; exact quote implementations must match the deployed traversal and accounting behavior.

## Bounded liquidity entrypoints (Router v9)

`add_liquidity::open_position_with_limits` and `add_liquidity::add_liquidity_with_limits` add per-bin minimum newly minted shares and separate composition-fee caps. Use these when the user specifies liquidity execution bounds; legacy wrappers do not imply equivalent protection. Bins must be strictly increasing in signed-bin order, with matching min-share entries. Encode signed IDs as the contract's u32 representation. `min_shares` is per-bin new shares, not final total shares; `max_fee_a` and `max_fee_b` are atomic token units. These are Move entrypoints, not SDK methods guaranteed by the historical pin.

```move
public fun open_position_with_limits<A, B>(
    pool: &mut Pool<A, B>, coin_a: &mut Coin<A>, coin_b: &mut Coin<B>,
    bins: vector<u32>, amounts_a: vector<u64>, amounts_b: vector<u64>,
    min_shares: vector<u128>, max_fee_a: u64, max_fee_b: u64,
    config: &GlobalConfig, versioned: &Versioned, clk: &Clock, ctx: &mut TxContext,
);

public fun add_liquidity_with_limits<A, B>(
    pool: &mut Pool<A, B>, position: &mut Position, coin_a: &mut Coin<A>, coin_b: &mut Coin<B>,
    bins: vector<u32>, amounts_a: vector<u64>, amounts_b: vector<u64>,
    min_shares: vector<u128>, max_fee_a: u64, max_fee_b: u64,
    config: &GlobalConfig, versioned: &Versioned, clk: &Clock, ctx: &mut TxContext,
);
```

Unavailable pool operations can reject swaps, liquidity actions and mutable bin operations. Refresh operation availability before retrying. No administrator workflow is part of this integration guide.

## Effective prices for quotes and liquidity

Existing groups retain their stored prices, including legacy groups. Missing groups are predicted using the exact checked V2 initialization algorithm: checked anchors and floored in-group recurrence. A single analytical bin-step exponent is not an authoritative accounting price across both cases. Read pool effective prices when quoting or calculating per-bin distributions; generic `BinUtils` price conversions remain useful for selecting an approximate range, not for reproducing exact pool accounting.

The read-only production APIs are:

```move
public fun effective_bin_price<CoinTypeA, CoinTypeB>(
    pool: &Pool<CoinTypeA, CoinTypeB>,
    bin_id: I32,
): u128;

public fun effective_bin_prices<CoinTypeA, CoinTypeB>(
    pool: &Pool<CoinTypeA, CoinTypeB>,
    min_bin_id: I32,
    max_bin_id: I32,
): vector<u128>;
```

They return Q64.64 raw-unit prices. The batch range is inclusive and requires min <= max; use bounded ranges to fit read/simulation limits. Missing groups are predicted without mutation. Human target-B-per-A price is `(price_x64 / 2^64) × 10^(decimals_a - decimals_b)`; preserve integer/decimal precision. These are Move calls, not methods guaranteed to exist in the pinned TypeScript SDK. Use a compatible SDK/read simulation implementation rather than inventing a TypeScript method.

New groups can reject ranges whose prices lose usable Q64.64 precision, overflow the tail, or fail strict ordering against neighboring legacy groups. A mathematically plausible bin ID does not prove that a liquidity transaction can initialize the group. Refresh effective prices and simulate the intended liquidity action before signing, especially across existing/missing group boundaries.

Router liquidity distributions now use stored or predicted pool prices. Verify that any custom off-chain distribution/quote implementation uses the same rounding and price source. Stale reward checkpoints are reset when recycled groups are rebuilt; use fresh position/reward state rather than cached pre-recycling snapshots. Liquidity operations preview volatility without updating market-activity timestamps, so adding/removing liquidity must not be treated as a fresh swap or a reset of variable-fee decay.

Ordinary swap wrapper argument order and `amount_limit` semantics remain as documented in [swaps](swaps.md). No administrator maintenance procedure is needed for user integration here.
