# Oracles

Invariants for price oracles and for the consumers that read them. The properties cover the path from an oracle read to a protocol action: the answer must be valid, recent enough, scaled correctly, and used only when the surrounding conditions the design relies on hold. Several properties are stated for the consumer, because a correct feed can still be used incorrectly.

Chainlink Data Feeds are used as a reference for terminology: each feed has a heartbeat and a deviation threshold, `latestRoundData()` returns `updatedAt`, and on L2 networks consumers are told to check the sequencer uptime feed. Other oracle designs use other interfaces; restate the properties for the interface under review.

Names such as `feed`, `consumer`, `handler`, and `ghost_*` are generic.

---

## ORC-01 — A consumer acts on an answer only if it is recent enough

**Property.** Every protocol action that depends on a price uses an answer whose `updatedAt` is nonzero and satisfies `block.timestamp - updatedAt <= maxAge`, where `maxAge` is the consumer's documented staleness bound for that feed. If the answer is older, the action reverts or follows the documented fallback. It does not proceed on the stale answer.

**Why it matters.** A price that was correct when it was written can be wrong by the time it is read. Chainlink's consumer guidance says to check that `updatedAt` is recent enough before relying on an answer, and to pause or fall back when it is not.

**How to check it defensively (sketch).**

```solidity
// Sketch only. The handler warps time and updates the mock feed independently,
// and records any price-dependent action that succeeded on an answer older than maxAge.
function invariant_noActionOnStalePrice() public view {
    assertFalse(handler.ghost_actedOnStalePrice());
}
```

Set `maxAge` from the feed's heartbeat plus a margin the design documents. A bound shorter than the heartbeat will reject valid answers; a bound much longer than it will accept stale ones.

---

## ORC-02 — A consumer acts only on a valid, positive answer

**Property.** A price-dependent action proceeds only if the oracle read succeeded and the answer is strictly positive, unless the asset's documented price domain includes zero or negative values (some rate feeds do). A failed read, a zero answer, or a negative answer outside that domain causes a revert or the documented fallback.

**Why it matters.** Zero or negative prices make collateral values, health checks, and swap quotes meaningless, and can make a position look healthy or worthless regardless of its real state.

**How to check it defensively (sketch).**

```solidity
// Sketch only. The mock feed can be set by the handler to revert, return 0, or return a negative value.
function invariant_noActionOnInvalidPrice() public view {
    assertFalse(handler.ghost_actedOnInvalidPrice());
}
```

---

## ORC-03 — Prices are scaled to one unit before they are compared or combined

**Property.** Before two prices are compared, multiplied, or divided, both are expressed in the same decimals and the same quote currency. A conversion from a feed with `d` decimals to a target of `t` decimals multiplies by `10 ** (t - d)` when `t >= d` and divides by `10 ** (d - t)` otherwise, with the rounding direction the design documents.

**Why it matters.** Feeds report different decimals. Comparing an 8-decimal price with an 18-decimal price without scaling is off by a factor of 10^10, which turns every collateral or limit check into a different check.

**How to check it defensively (sketch).**

```solidity
// Sketch only. expectedScaled is an independent reference scaling in the test.
function invariant_priceScaling(int256 answer, uint8 d) public view {
    d = uint8(bound(d, 0, 36));
    vm.assume(answer > 0);
    assertEq(consumer.scalePrice(answer, d), expectedScaled(answer, d));
}
```

---

## ORC-04 — Answers outside the consumer's accepted bounds are not used

**Property.** If the consumer defines a minimum or maximum accepted price for a feed, no price-dependent action proceeds on an answer outside `[minPrice, maxPrice]`. The action reverts, pauses, or uses the documented fallback.

**Why it matters.** Chainlink recommends that consumers of single-source feeds enforce value bounds or caps and define fallback or pause behavior. A consumer that accepts any value the feed returns inherits whatever the feed reports, including values at a bound that no longer reflect the market.

**How to check it defensively (sketch).**

```solidity
// Sketch only. The handler sets mock answers across and beyond the bounds.
function invariant_boundsEnforced() public view {
    assertFalse(handler.ghost_actedOnOutOfBoundsPrice());
}
```

---

## ORC-05 — On an L2 with a sequencer uptime feed, price-dependent actions stop while the sequencer is down and during the grace period

**Property.** If the consumer is deployed on an L2 and the design uses a sequencer uptime feed, a price-dependent action proceeds only if the sequencer status is up (0) and the time since the sequencer came back up is at least the documented grace period. Chainlink's guidance: when the sequencer comes back after an outage, wait for the grace period before accepting answers, using `startedAt` as the time the status last changed.

**Why it matters.** During a sequencer outage, and just after it ends, prices and positions can be out of line with the market while only some participants can act. Acting on prices in that window applies them unfairly.

**How to check it defensively (sketch).**

```solidity
// Sketch only. The handler controls a mock sequencer uptime feed: status and startedAt.
function invariant_sequencerGuardEnforced() public view {
    assertFalse(handler.ghost_actedWhileSequencerDown());
    assertFalse(handler.ghost_actedDuringGracePeriod());
}
```

---

## ORC-06 — Round data is consistent: timestamps do not go backward and rounds do not skip ahead of the latest

**Property.** For successive rounds of a feed, `updatedAt` is non-decreasing as the round id increases. A consumer that reads a specific round does not read a round id greater than the latest round. If the consumer stores the last round it used, that stored round never decreases.

**Why it matters.** Consumers that compute changes over time, or that step through rounds to find a historical price, rely on rounds being ordered in time. Out-of-order timestamps make "older" and "newer" ambiguous.

**How to check it defensively (sketch).**

```solidity
// Sketch only. The handler records (roundId, updatedAt) after each feed update.
function invariant_roundsOrderedInTime() public view {
    assertFalse(handler.ghost_updatedAtWentBackward());
    assertFalse(handler.ghost_consumerUsedFutureRound());
    assertFalse(handler.ghost_storedRoundDecreased());
}
```

---

## ORC-07 — A derived price is computed from its inputs exactly as documented

**Property.** If the consumer derives a price (for example, a token priced through two feeds, or a quote converted through a base currency), the derived value equals the documented formula applied to inputs that each satisfy ORC-01 through ORC-04, within the documented rounding. If any input fails its checks, the derived price is not used.

**Why it matters.** A derived price is only as valid as its weakest input. Checking freshness on one leg and not the other lets a stale input through under a fresh label.

**How to check it defensively (sketch).**

```solidity
// Sketch only. expectedDerived recomputes the documented formula in the test.
function invariant_derivedPriceMatchesFormula() public view {
    if (!consumer.lastDerivedPriceValid()) return;
    assertApproxEqAbs(consumer.lastDerivedPrice(), handler.expectedDerived(), handler.roundingTolerance());
    assertFalse(handler.ghost_derivedFromUncheckedInput());
}
```

---

## ORC-08 — Only the authorized role can change oracle configuration, and changes do not bypass validation

**Property.** The feed address, staleness bound, price bounds, decimals, fallback source, and sequencer feed used by a consumer can be changed only by the role the design authorizes. After any change, the new configuration still applies ORC-01 through ORC-05; a configuration change cannot disable a check unless the design documents that the role may disable it, and then the change is observable.

**Why it matters.** Oracle configuration decides which prices the protocol believes. An unauthorized or silent change to it changes every decision that depends on price.

**How to check it defensively (sketch).**

```solidity
// Sketch only. The handler attempts configuration changes from authorized and unauthorized callers.
function invariant_oracleConfigAuthorized() public view {
    assertFalse(handler.ghost_unauthorizedOracleConfigChange());
    assertFalse(handler.ghost_checkDisabledSilently());
}
```

---

## ORC-09 — A failed or rejected oracle read never leaves partial state

**Property.** If a price-dependent action reverts because the oracle read failed or was rejected by a check, no state changes from that action persist: balances, debt, positions, and stored prices are the same as before the call.

**Why it matters.** A revert is the consumer's defense. If part of the action is applied before the check, the defense does not hold.

**How to check it defensively (sketch).**

```solidity
// Sketch only. The handler snapshots state before each price-dependent call and,
// when the call reverts, compares the state after the revert with the snapshot.
function invariant_rejectedReadLeavesNoState() public view {
    assertFalse(handler.ghost_stateChangedAfterRejectedRead());
}
```
