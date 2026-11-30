# DLMM V2 effective prices and user integration

## Source snapshot

Integration notes updated 2026-11-30. Deployment addresses and SDK compatibility require independent verification before execution.

DLMM remains recorded at v10 (`0x6b989f9b05bd11a00f1c7779443d66802c5e71631f59e87be5d2a616991f151e`), matching the prior skills address. Recorded Router v7 is recorded at `0x7fc44c7ed805d52d8e40379f5a730125c97b8a5edc43744c121f1d2236da139e`, differing from the older SDK snapshot target `0x8937cf16447e9fd8f0db24f1e05364be0422585e0954b86afb18693510b6ca5b`. Original Router identity remains `0x8d389fa25cb08ebc5e520bc520ed394eed9e62b56b7868acb398bf298b8a76f3`. Do not resolve the discrepancy using the shared version number alone; verify the deployment and SDK call target before signing. The previous pinned SDK matrix has not been revalidated for this source snapshot.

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
