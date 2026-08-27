<!-- breadcrumb -->
[Home](Home) › [Combine](nodes-combine) › Split (Bake)

‹ Previous: [Difference](node-difference) | Next: [Split (Manual)](node-split-manual) ›

# Node Library

<!-- /breadcrumb -->

<!-- assets pending: images/icons/node-split.png (icon — Blossom to draw) -->
<h1><img src="images/icons/node-split.png" width="60" alt="Split node icon">&nbsp;&nbsp;&nbsp;Split (Bake)</h1>

*Shatter overlapping regions into a group of separate, independently editable regions.*

<p align="center"><a href="images/diagrams/node-split-effect.png"><img src="images/diagrams/node-split-effect.png" width="620" alt="Two overlapping circles on the left; a Split arrow points right to the same pair now carved into three tinted faces — the left lune (1), the lens where they overlap (2), and the right lune (3), each outlined as its own region."></a></p>

<p align="center"><a href="images/diagrams/node-split.png"><img src="images/diagrams/node-split.png" width="334" alt="Split node diagram"></a></p>

**Category:** [Combine](nodes-combine) · **Add menu:** Combine ▸ Split (Bake)

## Inputs

- **Regions** (region) — one or more regions to shatter. Wherever they overlap, the shared area is cut out as a face of its own.

## Outputs

- **Region** (region) — every disjoint face the inputs carve into, handed back as a group of **separate, independently editable regions** you can style, keep, or transform piece by piece.

## What Split (Bake) does

Split is the boolean that keeps *everything*. Where Union, Intersect, and Difference each throw part of the overlap away, Split cuts the inputs along every crossing and hands back **each non-overlapping piece**. Two overlapping circles become three faces — the two outer lunes and the lens between them.

It hands back a group of **independent regions** — each face as its own object rather than a single live boolean result — so you can style, keep, transform, or hand-edit the pieces individually. The shatter runs in the Rust boolean kernel, so arcs stay arcs — no sampling.

Each face is its own region, so the output is a list you can act on piece by piece: wire it into a keep-family node to drop some faces, or into [Style](node-style) to colour them apart. The same operation is on the drawing canvas as **Combine ▸ Split** (see [Regions & booleans](regions-booleans)).

> [!TIP]
> A big shatter — hundreds of overlapping regions — is expensive to solve. Reach for [Split (Manual)](node-split-manual) when you want it to run only on a trigger, parking the result between pulses.

## Related

- [Split (Manual)](node-split-manual) — the same shatter, run only when a trigger fires
- [Union](node-union) · [Intersect](node-intersect) · [Difference](node-difference) — the booleans that keep one part of the overlap
- [Regions & booleans](regions-booleans) — the overview, and the model-window Split tool
- [Keep by Area](node-filter-by-area) — drop the tiny sliver faces a shatter can leave
