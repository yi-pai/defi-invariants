# Vaults (ERC-4626 style)

Invariants for tokenized vaults that follow ERC-4626: one underlying asset, shares represented as an ERC-20 token, and the `deposit`, `mint`, `withdraw`, and `redeem` entry points with their `preview`, `convertTo`, and `max` views. Where a vault charges fees, read "the vault" as including its fee logic, and restate the preview properties with fees included, as the standard requires previews to include them.

Names such as `vault`, `asset`, `handler`, and `ghost_*` are generic.

---

## VLT-01 — Rounding favors the vault on every conversion

**Property.** For the same state:

- `deposit(assets)` mints no more shares than the exact (unrounded) conversion of `assets`.
- `redeem(shares)` pays no more assets than the exact conversion of `shares`.
- `mint(shares)` charges no fewer assets than the exact conversion of `shares`.
- `withdraw(assets)` burns no fewer shares than the exact conversion of `assets`.

In short: amounts paid out to the user round down, and amounts charged to the user round up. ERC-4626 states this as the direction "considered most secure", because it favors the vault over its users.

**Why it matters.** Rounding in the user's favor, even by one unit, can be repeated. Over many calls it moves value from existing shareholders to whoever repeats it.

**How to check it defensively (sketch).**

```solidity
// Sketch only. Compare against an independent, higher-precision reference conversion
// computed in the handler from totalAssets and totalSupply (including any virtual offsets).
// ghost_* flags are set by the handler after each successful call.
function invariant_roundingFavorsVault() public view {
    assertFalse(handler.ghost_depositRoundedUp());
    assertFalse(handler.ghost_redeemRoundedUp());
    assertFalse(handler.ghost_mintRoundedDown());
    assertFalse(handler.ghost_withdrawRoundedDown());
}
```

---

## VLT-02 — `convertToShares` and `convertToAssets` round down

**Property.** `convertToShares` and `convertToAssets` both round down toward zero, exclude fees, do not vary with the caller, and do not revert except on integer overflow from an unreasonably large input.

**Why it matters.** The standard fixes this direction so integrators can rely on it. An integrator that assumes round-down and receives a round-up value can overstate what a position is worth.

**How to check it defensively (sketch).**

```solidity
// Sketch only. refSharesDown and refAssetsDown are independent floor conversions.
function invariant_convertRoundsDown(uint256 x) public view {
    x = bound(x, 0, type(uint128).max);
    assertEq(vault.convertToShares(x), refSharesDown(x));
    assertEq(vault.convertToAssets(x), refAssetsDown(x));
}

function invariant_convertIndependentOfCaller(uint256 x, address a, address b) public {
    x = bound(x, 0, type(uint128).max);
    vm.prank(a);
    uint256 fromA = vault.convertToShares(x);
    vm.prank(b);
    uint256 fromB = vault.convertToShares(x);
    assertEq(fromA, fromB);
}
```

---

## VLT-03 — Previews bound the actual result, in the direction the standard requires

**Property.** When a preview and the matching operation run in the same transaction, with no state change between them:

- `deposit` returns the same or more shares than `previewDeposit`.
- `redeem` returns the same or more assets than `previewRedeem`.
- `mint` returns the same or fewer assets than `previewMint`.
- `withdraw` returns the same or fewer shares than `previewWithdraw`.

**Why it matters.** Integrators use previews to quote and to set slippage limits. A preview that is optimistic relative to the actual result makes those limits wrong.

**How to check it defensively (sketch).**

```solidity
// Sketch only. The handler calls preview and the operation back to back and compares the results.
function invariant_previewsBoundResults() public view {
    assertFalse(handler.ghost_depositBelowPreview());
    assertFalse(handler.ghost_redeemBelowPreview());
    assertFalse(handler.ghost_mintAbovePreview());
    assertFalse(handler.ghost_withdrawAbovePreview());
}
```

---

## VLT-04 — A deposit followed by a redeem of the minted shares never returns more than was deposited

**Property.** If an actor deposits `assets` and then redeems exactly the shares that deposit minted, with no yield, loss, donation, or other state change in between, the assets returned are at most `assets`. The same holds for `mint` followed by `redeem`, and for `withdraw` followed by the matching entry.

**Why it matters.** This is the user-facing form of VLT-01. If a round trip can return more than it put in, the difference comes from the other shareholders.

**How to check it defensively (sketch).**

```solidity
// Sketch only. The handler performs the round trip in a single call and records both amounts.
function invariant_roundTripNoProfit() public view {
    assertLe(handler.ghost_lastRoundTripAssetsOut(), handler.ghost_lastRoundTripAssetsIn());
}
```

---

## VLT-05 — The vault can cover the redemption value of all shares

**Property.** Redeeming the entire share supply, computed at the current rate and rounded as `redeem` rounds, returns no more assets than `totalAssets()`. Equivalently, for every holder, `previewRedeem(balanceOf(holder))` is at most that holder's proportional share of `totalAssets()`, rounded down.

**Why it matters.** Shares are claims on the assets the vault manages. If the claims, valued together, exceed the assets, the last holders to exit cannot be paid in full.

**How to check it defensively (sketch).**

```solidity
// Sketch only. previewRedeem must not revert for this check; if the vault can make it revert
// (for example while paused), guard the call and record the state instead.
function invariant_sharesBackedByAssets() public view {
    uint256 supply = vault.totalSupply();
    if (supply == 0) return;
    assertLe(vault.previewRedeem(supply), vault.totalAssets());
}
```

Note: `previewRedeem(totalSupply())` may include rounding in the vault's favor, so it can be slightly below `totalAssets()`. It must never be above.

---

## VLT-06 — Share supply equals the sum of share balances

**Property.** `vault.totalSupply()` equals the sum of `vault.balanceOf` over every address that can hold shares, including the vault itself if it can hold its own shares.

**Why it matters.** The share price is computed from `totalSupply`. Shares that exist in balances but not in supply, or the reverse, change the rate for everyone.

**How to check it defensively (sketch).**

```solidity
// Sketch only. handler.holders() returns every address that has ever received shares.
function invariant_shareSupplyMatchesBalances() public view {
    uint256 sum = 0;
    address[] memory holders = handler.holders();
    for (uint256 i = 0; i < holders.length; i++) sum += vault.balanceOf(holders[i]);
    assertEq(sum, vault.totalSupply());
}
```

---

## VLT-07 — Shares are burned only from an owner that authorized the caller

**Property.** `withdraw` and `redeem` burn shares of `owner` only if `msg.sender == owner`, or `msg.sender` has an allowance from `owner` of at least the shares burned, or the design defines another explicit authorization. The allowance decreases by the shares burned unless it is unlimited.

**Why it matters.** Shares are bearer claims. If they can be burned without the owner's authorization, the assets behind them can be redirected.

**How to check it defensively (sketch).**

```solidity
// Sketch only. The handler attempts withdraw/redeem from callers with and without allowance
// and records any success that lacked authorization.
function invariant_withdrawRequiresAuthorization() public view {
    assertFalse(handler.ghost_unauthorizedBurn());
}
```

---

## VLT-08 — `max*` functions never overstate what the matching operation accepts

**Property.** `maxDeposit(receiver)` is no more than the largest amount `deposit` would accept for `receiver` without reverting, and is 0 when deposits are disabled. The same holds for `maxMint`, `maxWithdraw`, and `maxRedeem`. `maxDeposit` and `maxMint` do not depend on the caller's asset balance. None of the four reverts.

**Why it matters.** Integrators and routers call `max*` to size operations. A value that is too high sends them into a revert; for `maxWithdraw` and `maxRedeem`, it can also mislead a user about what they can exit.

**How to check it defensively (sketch).**

```solidity
// Sketch only. Use a state snapshot so the trial call does not change the state under test.
function invariant_maxDepositNotOverstated(address receiver, address caller) public {
    uint256 m = vault.maxDeposit(receiver); // must not revert
    if (m == type(uint256).max) return;     // no limit; nothing to exceed
    uint256 snap = vm.snapshotState();
    deal(address(asset), caller, m + 1);    // test helper funding, not part of the vault
    vm.startPrank(caller);
    asset.approve(address(vault), type(uint256).max);
    try vault.deposit(m + 1, receiver) { fail(); } catch {}
    vm.stopPrank();
    vm.revertToState(snap);
}
```

---

## VLT-09 — A direct transfer of assets to the vault cannot push a reasonable deposit down to zero shares

**Property.** If assets are transferred directly to the vault and `totalAssets()` counts them, the share price rises, so a later depositor receives fewer shares for the same deposit. The design must bound that effect: a deposit at or above the documented minimum deposit size must mint a nonzero number of shares, and the depositor's loss to rounding must stay within the bound the design claims (for example, the bound implied by its virtual shares and decimals offset). If the design excludes direct transfers from `totalAssets()`, the share price must not change because of them at all.

**Why it matters.** ERC-4626 implementations commonly compute `totalAssets()` from the vault's token balance. OpenZeppelin documents that in empty or nearly empty vaults, a direct transfer ("donation") can raise the share price so far that a later depositor's shares round down sharply, in the worst case to zero. The property states what the defense must preserve; it does not describe the scenario.

**How to check it defensively (sketch).**

```solidity
// Sketch only. The handler donates bounded amounts and deposits bounded amounts,
// and records the shares quoted before and after each donation.
function invariant_donationBounded() public view {
    assertFalse(handler.ghost_roundingLossAboveDesignBound());
    assertFalse(handler.ghost_sharePriceChangedByExcludedTransfer());
    assertFalse(handler.ghost_depositMintedZeroShares());
}
```

Defenses to look for in the design: virtual shares and virtual assets in the conversion (OpenZeppelin adds `10 ** _decimalsOffset()` virtual shares and 1 virtual asset), a decimals offset that gives shares more precision than assets, a minimum initial deposit, or internal accounting of `totalAssets()` that ignores direct transfers.

---

## VLT-10 — `totalAssets` matches the assets the vault actually manages

**Property.** `totalAssets()` equals the assets the vault holds plus the assets it has deployed to strategies, minus any losses already realized and any fees already charged against assets, according to the vault's documented accounting. It never reverts. It is inclusive of fees charged against assets in the vault, as ERC-4626 requires.

**Why it matters.** Every conversion reads `totalAssets()`. If it overstates assets, new depositors pay too much per share and exiting holders are paid from later depositors. If it understates assets, the reverse happens.

**How to check it defensively (sketch).**

```solidity
// Sketch only. expectedManagedAssets is computed independently by the handler
// from token balances, strategy positions, and recorded fees and losses.
function invariant_totalAssetsMatchesManaged() public view {
    assertEq(vault.totalAssets(), handler.expectedManagedAssets());
}
```
