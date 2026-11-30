# DLMM — Fee & Reward Collection

SDK and Move examples for collecting LP fees and reward tokens. Parameter tables are in [SKILL.md](../SKILL.md).

## Contents

- [collect_position_fee](#collect_position_fee)
- [collect_position_reward](#collect_position_reward)
- [Bundling fee + rewards in one call](#bundling-fee--rewards-in-one-call)

## collect_position_fee

```typescript
const position = await sdk.Position.getPosition(positionAddress)
const pool = await sdk.Pool.getPool(position.pool_id)

const collect_fee_payload = await sdk.Position.collectFeePayload({
  pool_id: pool.id,
  position_id: positionAddress,
  coin_type_a: pool.coin_type_a,
  coin_type_b: pool.coin_type_b,
})

const txn = await sdk.FullClient.sendTransaction(signer, collect_fee_payload)
```

**Move (`cetusdlmm::pool`)**:

```move
let (coin_a, coin_b) = pool::collect_position_fee<SUI, USDC>(
    pool, position, config, versioned, ctx,
);
transfer::public_transfer(coin::from_balance(coin_a, ctx), ctx.sender());
transfer::public_transfer(coin::from_balance(coin_b, ctx), ctx.sender());
```

## collect_position_reward

**Move (`cetusdlmm::pool`)** — per reward coin type:

```move
let reward_coin = pool::collect_position_reward<SUI, USDC, CETUS>(
    pool, position, config, versioned, ctx,
);
transfer::public_transfer(coin::from_balance(reward_coin, ctx), ctx.sender());
```

Call `pool::update_position_fee_and_rewards(pool, position_id, versioned, clock)` first if you want freshly-accrued fees and rewards to settle on the position before collection.

## Bundling fee + rewards in one call

`sdk.Position.collectRewardAndFeePayload` accepts an array of positions and collects every reward coin plus LP fees in a single transaction:

```typescript
const pool = await sdk.Pool.getPool(pool_id)
const reward_coins = pool.reward_manager.rewards.map((r) => r.reward_coin)

const collect_payload = await sdk.Position.collectRewardAndFeePayload([
  {
    pool_id: pool.id,
    position_id: positionAddress,
    reward_coins,
    coin_type_a: pool.coin_type_a,
    coin_type_b: pool.coin_type_b,
  },
])

const txn = await sdk.FullClient.sendTransaction(signer, collect_payload)
```

For v11, use full-width V2 growth/checkpoint views for exact fee/reward calculations; legacy projections and raw packed arrays are not complete u256 values. See [v11 integration](upgrade-v11.md).
