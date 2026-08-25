<!-- breadcrumb -->
[Home](Home) › [Combine](nodes-combine) › Split

‹ Previous: [Difference](node-difference) | Next: [Split (Manual)](node-split-manual) ›

# Node Library

<!-- /breadcrumb -->

<!-- assets pending: images/icons/node-split.png (icon — Blossom to draw) -->
<h1><img src="images/icons/node-split.png" width="60" alt="Split node icon">&nbsp;&nbsp;&nbsp;Split (node)</h1>

*Shatter overlapping regions into every disjoint face — each piece its own group.*

<p align="center"><a href="images/diagrams/node-split-effect.png"><img src="images/diagrams/node-split-effect.png" width="620" alt="Two overlapping circles on the left; a Split arrow points right to the same pair now carved into three tinted faces — the left lune (1), the lens where they overlap (2), and the right lune (3), each outlined as its own region."></a></p>

<p align="center"><a href="images/diagrams/node-split.png"><img src="images/diagrams/node-split.png" width="334" alt="Split node diagram"></a></p>

**Category:** [Combine](nodes-combine) · **Add menu:** Combine ▸ Split

## Inputs

- **Regions** (region) — one or more regions to shatter. Wherever they overlap, the shared area is cut out as a face of its own.

## Outputs

- **Region** (region) — every disjoint face the inputs carve into, each returned as a **separate group** (a list) so you can style, keep, or transform the pieces individually.

## What Split does

Split is the boolean that keeps *everything*. Where Union, Intersect, and Difference each throw part of the overlap away, Split cuts the inputs along every crossing and hands back **each non-overlapping piece**. Two overlapping circles become three faces — the two outer lunes and the lens between them.

Because each face comes out as its own group, the output is a list you can act on piece by piece: wire it into a keep-family node to drop some faces, or into [Style](node-style) to colour them apart. The shatter runs in the Rust boolean kernel, so arcs stay arcs — no sampling.

The same operation is on the drawing canvas as **Combine ▸ Split** (see [Regions & booleans](regions-booleans)); this node is its parametric twin.

> [!TIP]
> A big shatter — hundreds of overlapping regions — is expensive to re-solve on every upstream nudge. Reach for [Split (Manual)](node-split-manual) when you want it to recompute only on a trigger.

## Related

- [Split (Manual)](node-split-manual) — the same shatter, run only when a trigger fires
- [Union](node-union) · [Intersect](node-intersect) · [Difference](node-difference) — the booleans that keep one part of the overlap
- [Regions & booleans](regions-booleans) — the overview, and the model-window Split tool
- [Keep by Area](node-filter-by-area) — drop the tiny sliver faces a shatter can leave
