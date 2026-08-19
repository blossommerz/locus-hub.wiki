<!-- breadcrumb -->
[Home](Home) › [Input](nodes-input) › Random

‹ Previous: [Color](node-color) | Next: [Button](node-button) ›

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-random.png" width="60" alt="Random node icon">&nbsp;&nbsp;&nbsp;Random (node)</h1>

*A seeded random number — the random cousin of the Slider.*

<p align="center"><img src="images/diagrams/node-random.png" width="334" alt="Random node diagram"></p>

**Random** produces a value drawn from the same kind of series a [Slider](node-slider) uses: it snaps to **Min + k·Step** within **[Min, Max]**. The **Seed** chooses *which* value comes out — change the seed to reroll — so the result is stable until one of its inputs changes rather than flickering on every recompute.

It has two outputs, and the difference is the key to random patterns:

- **Value** is a single number — one draw for the whole node graph.
- **Per-Point** is a *spatial field*: a fresh draw at every position it's sampled, one pick per lattice site. This is how a `_rand` scatter gives every cell of a pattern its own random tile.

**Category:** Input · **Add menu:** Input ▸ Random

## Inputs

- **Seed** (number) — which value to draw; change it to reroll.
- **Min** / **Max** (number) — the ends of the range.
- **Step** (number) — the increment the draw snaps to.

## Outputs

- **Value** (number) — one draw, shared everywhere it's wired.
- **Per-Point** (field) — a fresh draw at each position it's sampled.

> [!TIP]
> Wire **Per-Point** into an input that's sampled across space — a [Place](nodes-transform)/PlaceVariant **Index**, a [Rotate](nodes-transform) **Angle**, a [Circle](nodes-primitives) **Radius** — to vary each copy independently. Wire **Value** in for one shared random number.
