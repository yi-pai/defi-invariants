# Exchanges (AMMs)

Invariants for automated market makers, written with constant-product pools in mind. Where a property depends on the pool design (fee rate, curve, concentrated liquidity), the statement says so. Names such as `pool`, `handler`, and `ghost_*` are generic.

Reference point: in Uniswap v2, a swap is accepted only if `(balance0 * 1000 - amount0In * 3) * (balance1 * 1000 - amount1In * 3) >= reserve0 * reserve1 * 1000**2`, reserves are stored as `uint112`, and the first mint locks `MINIMUM_LIQUIDITY` (1000) LP tokens at address(0). Other designs use other constants; restate the properties with the constants of the design under review.

---

## AMM-01 — Stored reserves match token balances after every pool operation

**Property.** After any successful `mint`, `burn`, `swap`, or `sync`, the pool's stored reserves equal its actual token balances: `reserve0 == token0.balanceOf(pool)` and `reserve1 == token1.balanceOf(pool)`. Between operations, a direct token transfer may make a balance larger than its reserve. That gap is removed by the next operation that updates reserves, or by `skim`/`sync` if the design provides them.

**Why it matters.** Pricing, LP minting, and LP burning all read the stored reserves. If reserves and balances drift apart without being reconciled, the pool prices trades and pays liquidity providers from accounting that does not match what it holds.

**How to check it defensively (sketch).**

```solidity
// Sketch only. Assumes the handler calls only pool operations that update reserves.
function invariant_reservesMatchBalances() public view {
    (uint112 r0, uint112 r1,) = pool.getReserves();
    assertEq(uint256(r0), token0.balanceOf(address(pool)));
    assertEq(uint256(r1), token1.balanceOf(address(pool)));
}
```

If the handler also transfers tokens directly to the pool, check the property inside the handler right after each reserve-updating call instead, and separately check that the next such call reconciles the gap.

---

## AMM-02 — A swap does not decrease the fee-adjusted constant product

**Property.** For a constant-product pool with fee rate `f = feeNum / feeDen` on the input, every successful swap satisfies

`(b0 * feeDen - in0 * feeNum) * (b1 * feeDen - in1 * feeNum) >= r0 * r1 * feeDen^2`

where `r0, r1` are the reserves before the swap, `b0, b1` are the balances after the output is sent and the input is received, and `in0, in1` are the amounts received. With no fee, this reduces to `b0 * b1 >= r0 * r1`.

**Why it matters.** This is the rule that makes a swap pay for what it takes out. If it can be bypassed on any path, the pool can give out more value than it receives.

**How to check it defensively (sketch).**

```solidity
// Sketch only. The handler records these values around each swap and sets ghost_kViolated if the check fails.
// Use a wider type (or mulDiv) so the products cannot overflow.
function invariant_swapPreservesK() public view {
    assertFalse(handler.ghost_kViolated());
}

// Inside the handler, after a successful swap:
// uint256 lhs = (b0 * FEE_DEN - in0 * FEE_NUM) * (b1 * FEE_DEN - in1 * FEE_NUM);
// uint256 rhs = uint256(r0Before) * uint256(r1Before) * FEE_DEN * FEE_DEN;
// if (lhs < rhs) ghost_kViolated = true;
```

---

## AMM-03 — Reserves stay within the range the pool can store and price

**Property.** Both stored reserves are always at most the maximum value of their storage type (in Uniswap v2, `uint112`). After the pool is initialized, a design that relies on both reserves being nonzero keeps both reserves nonzero, except where the design explicitly defines behavior for an empty side.

**Why it matters.** A reserve that overflows its storage type wraps or reverts, and either breaks accounting. A zero reserve makes the price ratio and the constant product undefined or degenerate, which affects swaps, LP valuation, and any oracle that reads the pool.

**How to check it defensively (sketch).**

```solidity
// Sketch only.
function invariant_reservesInRange() public view {
    (uint112 r0, uint112 r1,) = pool.getReserves();
    assertLe(uint256(r0), type(uint112).max);
    assertLe(uint256(r1), type(uint112).max);
    if (handler.ghost_initialized()) {
        assertGt(uint256(r0), 0);
        assertGt(uint256(r1), 0);
    }
}
```

---

## AMM-04 — LP supply equals the sum of LP balances, and the locked minimum stays locked

**Property.** `totalSupply` of the LP token equals the sum of `balanceOf` over every holder, including the address that holds permanently locked minimum liquidity (address(0) in Uniswap v2). After initialization, that locked balance never decreases, and `totalSupply` is at least the locked minimum.

**Why it matters.** Every LP payout is computed as a share of `totalSupply`. If supply and balances disagree, or if the locked minimum can be released, shares are mispriced relative to the reserves behind them.

**How to check it defensively (sketch).**

```solidity
// Sketch only. handler.actors() returns every address that can hold LP tokens, plus the pool itself.
function invariant_lpSupplyMatchesBalances() public view {
    uint256 sum = pool.balanceOf(address(0));
    address[] memory actors = handler.actors();
    for (uint256 i = 0; i < actors.length; i++) sum += pool.balanceOf(actors[i]);
    sum += pool.balanceOf(address(pool));
    assertEq(sum, pool.totalSupply());
    if (handler.ghost_initialized()) {
        assertGe(pool.balanceOf(address(0)), pool.MINIMUM_LIQUIDITY());
        assertGe(pool.totalSupply(), pool.MINIMUM_LIQUIDITY());
    }
}
```

---

## AMM-05 — Minting and burning liquidity pay out pro rata, rounded in the pool's favor

**Property.** When liquidity is added to an initialized pool, the LP tokens minted are no more than the proportional share of either deposited amount: `liquidity <= min(amount0 * supply / reserve0, amount1 * supply / reserve1)`, computed with the supply and reserves before the mint (after any protocol fee mint). When liquidity is removed, each amount paid out is no more than the burner's proportional share of the balance: `amount_i <= liquidity * balance_i / supply`.

**Why it matters.** Rounding up when minting, or paying out more than the pro-rata share when burning, moves value from existing liquidity providers to the caller.

**How to check it defensively (sketch).**

```solidity
// Sketch only. The handler snapshots supply, reserves, and balances before mint/burn,
// and sets the ghost flags if a payout exceeds the bound.
function invariant_liquidityIsProRata() public view {
    assertFalse(handler.ghost_mintAboveProRata());
    assertFalse(handler.ghost_burnAboveProRata());
}
```

---

## AMM-06 — Adding then removing liquidity does not return more than was added

**Property.** For any actor, minting LP tokens and then burning those same LP tokens, with no swap, donation, or fee accrual in between, returns no more of each token than the actor deposited: `amount0Out <= amount0In` and `amount1Out <= amount1In`.

**Why it matters.** A round trip that returns more than it took is value created from rounding or accounting, paid for by the other liquidity providers.

**How to check it defensively (sketch).**

```solidity
// Sketch only. The handler performs the round trip in one call on an initialized pool
// and records the deposited and returned amounts.
function invariant_liquidityRoundTripNoProfit() public view {
    assertLe(handler.ghost_lastRoundTripOut0(), handler.ghost_lastRoundTripIn0());
    assertLe(handler.ghost_lastRoundTripOut1(), handler.ghost_lastRoundTripIn1());
}
```

---

## AMM-07 — Cumulative prices only move forward, and only with time

**Property.** `price0CumulativeLast` and `price1CumulativeLast` never decrease. Within a single block, an update does not change them. When time has elapsed since the last update and both previous reserves were nonzero, each cumulative value increases by the previous price times the elapsed time, using the timestamp arithmetic the design defines (Uniswap v2 uses `uint32` timestamps, where subtraction overflow is intended).

**Why it matters.** Time-weighted average prices are computed from differences of these cumulative values. If a cumulative value can move backward, or move without time passing, any consumer that derives a TWAP from it can read a price the pool never sustained.

**How to check it defensively (sketch).**

```solidity
// Sketch only. The handler records the cumulative values and timestamp before and after each call.
function invariant_cumulativePricesMonotonic() public view {
    assertFalse(handler.ghost_cumulativeDecreased());
    assertFalse(handler.ghost_cumulativeChangedWithinBlock());
}
```

---

## AMM-08 — Protocol fees, when enabled, are minted only from growth in k and only to the fee recipient

**Property.** If the design charges a protocol fee, LP tokens minted as the fee go only to the configured fee recipient, are minted only on `mint` or `burn`, and only when `sqrt(k)` has grown since the last fee checkpoint. The fee mint increases `totalSupply` and no other balance.

**Why it matters.** A fee minted at the wrong time, in the wrong amount, or to the wrong address dilutes liquidity providers without the growth that is supposed to fund it.

**How to check it defensively (sketch).**

```solidity
// Sketch only. The handler records every change in the fee recipient's LP balance
// and the k values at each fee checkpoint.
function invariant_protocolFeeOnlyFromKGrowth() public view {
    assertFalse(handler.ghost_feeMintedWithoutKGrowth());
    assertFalse(handler.ghost_feeMintedToUnexpectedAddress());
}
```

---

## AMM-09 — Swaps respect the recipient and liquidity bounds of the design

**Property.** A successful swap sends output only to a permitted recipient (Uniswap v2 rejects `to` equal to either pool token), requires at least one nonzero output and at least one nonzero input, and leaves both reserves strictly positive (Uniswap v2 requires each output to be strictly less than the corresponding reserve).

**Why it matters.** These bounds keep the pool's own accounting consistent. Output sent to a pool token contract, or a swap with no input, can leave balances and reserves in states the pricing rule does not anticipate.

**How to check it defensively (sketch).**

```solidity
// Sketch only. The handler attempts swaps with boundary inputs and records any success that breaks a bound.
function invariant_swapBoundsRespected() public view {
    assertFalse(handler.ghost_swapBoundViolated());
    (uint112 r0, uint112 r1,) = pool.getReserves();
    if (handler.ghost_initialized()) {
        assertGt(uint256(r0), 0);
        assertGt(uint256(r1), 0);
    }
}
```
