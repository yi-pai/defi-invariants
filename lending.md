# Lending

Invariants for pooled lending markets: suppliers deposit an asset and receive a claim, borrowers post collateral and take debt, interest accrues to both sides, and positions that fall below the required collateralization can be liquidated. Markets differ in how they represent claims (rebasing balances, scaled balances with an index, share tokens). The properties below are written so they can be restated in the market's own accounting.

Names such as `market`, `handler`, and `ghost_*` are generic.

---

## LND-01 — Recorded supply is backed by cash plus outstanding debt

**Property.** For each asset market, at every point:

`totalSupplied + protocolReserves == cash + totalBorrowed`

within rounding, where `cash` is the underlying the market holds, `totalBorrowed` is the outstanding debt including accrued interest, and `protocolReserves` is the portion of interest or fees owed to the protocol rather than to suppliers. If the market holds assets elsewhere (for example, deployed to another protocol), add those holdings to the right-hand side. Restate the equation for the market's own definition of reserves.

**Why it matters.** Suppliers' claims are only as good as the cash and the debt behind them. If recorded supply grows faster than its backing, the last suppliers to withdraw cannot be paid.

**How to check it defensively (sketch).**

```solidity
// Sketch only. Allow a small tolerance for documented rounding, in the market's favor.
function invariant_supplyBacked() public view {
    uint256 backing = asset.balanceOf(address(market)) + market.totalBorrowed() - market.protocolReserves();
    assertApproxEqAbs(market.totalSupplied(), backing, handler.roundingTolerance());
    assertGe(backing + handler.roundingTolerance(), market.totalSupplied());
}
```

---

## LND-02 — The sum of individual balances matches the recorded totals

**Property.** The sum of all suppliers' balances equals `totalSupplied`, and the sum of all borrowers' debts equals `totalBorrowed`, within rounding.

**Why it matters.** Totals drive interest rates, utilization, and caps. If totals and individual balances drift apart, the market prices and limits itself on numbers that no set of users actually holds.

**How to check it defensively (sketch).**

```solidity
// Sketch only. handler.users() returns every address that has supplied or borrowed.
function invariant_balancesMatchTotals() public view {
    uint256 supplied = 0;
    uint256 borrowed = 0;
    address[] memory users = handler.users();
    for (uint256 i = 0; i < users.length; i++) {
        supplied += market.supplyBalanceOf(users[i]);
        borrowed += market.debtBalanceOf(users[i]);
    }
    assertApproxEqAbs(supplied, market.totalSupplied(), handler.roundingTolerance());
    assertApproxEqAbs(borrowed, market.totalBorrowed(), handler.roundingTolerance());
}
```

---

## LND-03 — Interest indexes never decrease, and debt accrues at least as fast as supply

**Property.** The supply index and the borrow index are non-decreasing over time. Over any interval, the interest added to total debt is at least the interest added to total supply plus the interest added to protocol reserves, within rounding. Accrual uses the elapsed time and the rate the design defines, and does not accrue twice for the same interval.

**Why it matters.** Interest is how suppliers are paid and borrowers are charged. An index that can fall, or debt that accrues more slowly than the supply it funds, breaks the backing in LND-01 over time.

**How to check it defensively (sketch).**

```solidity
// Sketch only. The handler records indexes and totals before and after each call, including time warps.
function invariant_indexesMonotonic() public view {
    assertFalse(handler.ghost_supplyIndexDecreased());
    assertFalse(handler.ghost_borrowIndexDecreased());
    assertFalse(handler.ghost_supplyInterestExceededDebtInterest());
    assertFalse(handler.ghost_intervalAccruedTwice());
}
```

---

## LND-04 — Payouts never exceed available cash, and utilization stays at most 1

**Property.** A borrow or a withdrawal succeeds only if the amount paid out is at most the cash the market holds before the call. If the market tracks cash in its own storage, that tracked cash equals the underlying balance it holds, unless the design documents assets held elsewhere. Utilization, as the market computes it, is at most 1 (for example, `1e18` if returned in wad), except in a state the design documents, such as recognized bad debt.

**Why it matters.** A market cannot pay out more than it holds. Interest rate curves are functions of utilization, so a utilization computed above 1 means the inputs to the rate are not the balances they claim to be.

**How to check it defensively (sketch).**

```solidity
// Sketch only. The handler records any borrow or withdrawal that paid out more than available cash.
function invariant_payoutsWithinCash() public view {
    assertFalse(handler.ghost_paidOutMoreThanCash());
    if (market.tracksCash()) assertEq(market.trackedCash(), asset.balanceOf(address(market)));
    if (!handler.ghost_inDocumentedException()) assertLe(market.utilization(), 1e18);
}
```

---

## LND-05 — No account ends an action undercollateralized unless the action is a permitted liquidation or a price or interest change

**Property.** After any borrow or collateral withdrawal by an account, that account's collateral value, weighted by the liquidation thresholds the design defines, is at least its debt value, using the oracle prices the market reads. An account may become undercollateralized only through interest accrual, a price change, or another cause the design documents, and then only liquidation (or the design's equivalent) may act on it.

**Why it matters.** This is the condition that keeps borrows covered by collateral. If a user action can leave a position undercollateralized, the market takes on debt that the collateral does not support.

**How to check it defensively (sketch).**

```solidity
// Sketch only. The handler records, after each successful borrow or collateral withdrawal,
// whether the acting account was left undercollateralized.
function invariant_userActionsKeepPositionsHealthy() public view {
    assertFalse(handler.ghost_userLeftUndercollateralized());
}
```

---

## LND-06 — Collateral and debt can be moved only with the owner's authorization

**Property.** Borrowing against an account's collateral, withdrawing its supplied assets, or changing its collateral settings succeeds only if the caller is the account or has explicit authorization from it (delegation, allowance, or another mechanism the design defines). Authorization cannot be granted by the caller to itself.

**Why it matters.** Collateral backs debt, and supplied assets belong to the supplier. If either can be moved without authorization, the owner loses control of the position.

**How to check it defensively (sketch).**

```solidity
// Sketch only. The handler tries these actions from unauthorized callers and records any success.
function invariant_positionActionsAuthorized() public view {
    assertFalse(handler.ghost_unauthorizedBorrow());
    assertFalse(handler.ghost_unauthorizedWithdraw());
    assertFalse(handler.ghost_selfGrantedAuthorization());
}
```

---

## LND-07 — A liquidation repays debt and seizes collateral only within the design's limits

**Property.** A liquidation succeeds only if the borrower is liquidatable under the design's rule. It reduces the borrower's debt by the amount repaid, reduces the borrower's collateral by the amount seized, and gives the liquidator no more collateral than the repaid debt plus the documented liquidation bonus. It respects any close factor or other cap the design defines. It never seizes more collateral than the borrower has.

**Why it matters.** Liquidation moves value between a borrower and a liquidator by rule. If the rule can be exceeded, borrowers lose more than the design allows, and if it can run on healthy positions, it takes collateral from borrowers who owe nothing extra.

**How to check it defensively (sketch).**

```solidity
// Sketch only. The handler records the borrower's debt and collateral, and the liquidator's
// collateral, before and after each liquidation attempt.
function invariant_liquidationsWithinLimits() public view {
    assertFalse(handler.ghost_liquidatedHealthyPosition());
    assertFalse(handler.ghost_seizedAboveBonus());
    assertFalse(handler.ghost_exceededCloseFactor());
    assertFalse(handler.ghost_seizedMoreThanCollateral());
}
```

---

## LND-08 — Repaying debt never increases it, and cannot repay more than is owed

**Property.** A repayment reduces the borrower's debt by the amount repaid, up to the outstanding debt. It never increases any debt balance. If the design caps repayment at the outstanding debt, the payer is charged no more than that debt; if it refunds the excess, the refund equals the excess.

**Why it matters.** Repayment is how debt leaves the system. A repayment that is misaccounted can leave debt behind, charge a payer for debt that did not exist, or change another borrower's balance.

**How to check it defensively (sketch).**

```solidity
// Sketch only. Compare debt before and after, accounting for interest accrued in the same call.
function invariant_repayAccounting() public view {
    assertFalse(handler.ghost_repayIncreasedDebt());
    assertFalse(handler.ghost_repayChargedAboveDebt());
    assertFalse(handler.ghost_repayChangedOtherBorrower());
}
```

---

## LND-09 — Caps and pauses are enforced on every path that can increase exposure

**Property.** If the market defines a supply cap, a borrow cap, or a pause, then no successful call leaves total supply above the supply cap, total borrows above the borrow cap, or completes an action the pause disables. Lowering a cap below the current total does not by itself change balances; it only blocks further increases.

**Why it matters.** Caps and pauses are how a market limits exposure to an asset or stops during an incident. A path that skips them makes the limit advisory.

**How to check it defensively (sketch).**

```solidity
// Sketch only. Caps are read from the market; the handler changes them through the authorized role.
function invariant_capsAndPausesEnforced() public view {
    if (market.supplyCap() != 0) assertLe(market.totalSupplied(), market.supplyCap() + handler.capRoundingTolerance());
    if (market.borrowCap() != 0) assertLe(market.totalBorrowed(), market.borrowCap() + handler.capRoundingTolerance());
    assertFalse(handler.ghost_actionSucceededWhilePaused());
}
```

If the design lets totals exceed a cap through interest accrual alone, state that exception and check caps only after user actions that increase exposure.

---

## LND-10 — Bad debt is recognized, not hidden

**Property.** If a borrower's debt cannot be covered by its collateral and the design has a bad-debt mechanism, the uncovered amount is recorded or absorbed exactly as documented (for example, written off against suppliers or reserves), and is not left as debt that still counts toward backing in LND-01 without being marked.

**Why it matters.** LND-01 treats outstanding debt as backing. Debt that can never be repaid is not backing. If it stays counted, suppliers' claims look covered when they are not.

**How to check it defensively (sketch).**

```solidity
// Sketch only. The handler tracks positions whose collateral reached zero with debt remaining,
// and checks that the design's bad-debt accounting reflects them.
function invariant_badDebtRecognized() public view {
    assertEq(market.recordedBadDebt(), handler.expectedBadDebt());
    assertFalse(handler.ghost_unbackedDebtCountedAsBacking());
}
```
