# Balance Star Invariant Library

A public reference of invariants for on-chain systems, from [Balance Star](https://balance-star.com).

Balance Star is an independent security and protocol engineering firm for on-chain systems. Our review process starts the same way every time: understand the system, define what must remain true, then test it and formally verify the critical parts. This library collects the "what must remain true" step for the four areas we start from.

## Contents

| File | Area | What it covers |
| --- | --- | --- |
| [exchanges.md](exchanges.md) | Exchanges (AMMs) | Swap accounting, reserves and balances, liquidity shares, fees, cumulative prices |
| [vaults.md](vaults.md) | Vaults (ERC-4626 style) | Share and asset accounting, rounding direction, previews, limits, donations |
| [lending.md](lending.md) | Lending | Supply and debt accounting, interest indexes, collateral, solvency, liquidations |
| [oracles.md](oracles.md) | Oracles | Freshness, validity, decimals, bounds, L2 sequencer status, configuration |

Each invariant has:

- an **id**,
- the **property**, stated precisely,
- **why it matters**,
- **how to check it defensively**, as a short Foundry-style sketch.

## How to use it

1. Read the design of the system under review and write down which invariants apply, and which ones the design deliberately changes.
2. Adapt each sketch to the system's own accounting. The sketches use generic names and assume nothing about a specific implementation.
3. Run the properties as stateful invariant tests over handlers that exercise every state-changing path, including donations, fee changes, pauses, and time passing.
4. Treat a failing invariant as a question, not a verdict. Either the code breaks the property, or the property was stated too strongly for this design. Both are worth knowing.

Some properties are about a transition, not a state: "a swap must not decrease k", "a round trip must not return more than was put in". A Foundry `invariant_*` function sees only the state after each call, so those sketches record the result in a ghost variable inside the handler and assert on the ghost.

## Scope and disclaimer

This library is a starting point for writing and checking invariants. It is not exhaustive, it is not tailored to any specific protocol, and it is not a substitute for an audit. Every sketch is labeled as a sketch: it shows the shape of a check, not a finished test. Designs differ, and an invariant that holds for one design may need to be restated for another.

The library is strictly defensive. It describes properties and how to check them. It does not describe how to break them.

## Balance Star

- Website: https://balance-star.com
- Careers (fully remote Protocol Engineer and Security Researcher roles): https://balance-star.com/careers

## License

[MIT](LICENSE)
