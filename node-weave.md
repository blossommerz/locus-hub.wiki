<!-- breadcrumb -->
[Home](Home) › [Combine](nodes-combine) › Weave

# Node Library

<!-- /breadcrumb -->

<!-- assets pending: images/icons/node-weave.png, images/diagrams/node-weave.png -->
<h1><img src="images/icons/node-weave.png" width="60" alt="Weave node icon">&nbsp;&nbsp;&nbsp;Weave (node)</h1>

*Solve an over/under weave across seam contours and draw the shadow shapes. Press Calculate to run.*

<p align="center"><img src="images/diagrams/node-weave.png" width="334" alt="Weave node diagram"></p>

**Category:** [Combine](nodes-combine) · **Add menu:** Combine ▸ Weave

The Weave node takes a set of **seam contours** — closed loops that share edges where they meet — works out an over/under weave across every crossing, and draws the woven **shadow** strips that sit beneath each pass. It's the node form of the Grasshopper weave pipeline, running on a compiled solver, with **exact arcs carried end to end**: a seam that curves stays curved all the way through to SVG/DXF export.

## Calculate — why there's a button

Solving a weave is deliberately expensive, so it does **not** re-run on every upstream nudge the way an ordinary node does. The **Calculate** input triggers a solve on demand: press it — or wire a [Button](node-button) into it — and the node solves once, parks the result, and passes it downstream. Move an input afterward and the button reads **Recalculate** (amber) while the previous result still shows, until you press again. One [Button](node-button) can drive several Weave nodes from a single press.

## Inputs

- **Calculate** (trigger) — run the solve; an inline button when unwired, or driven by a [Button](node-button).
- **Geometry** (any) — the seam contours to weave (tile them so neighbours share seams — that shared edge is what the solver reads).
- **Boundary** (any) — an optional clip boundary for the pattern.
- **Tol** (number) — point-clustering tolerance for finding crossings.
- **Inset** (number) — how far the strands pull back from each crossing.
- **Shadow Width** (number) — the width of each drawn shadow strip.
- **Overshoot TL / TR / BL / BR** (number) — how far the shadow end extends past its crossing, per corner, so the under-strand tucks under cleanly.
- **Tangent Tol** (number) — the angle tolerance for detecting tangent-pair crossings.
- **Edge Cleanup** (number) — trims tiny stray edges left at the boundary.
- **Flip** (boolean) — swap which strand goes over at every crossing.

## Outputs

- **Shadows** (region) — the woven shadow shapes.
- **Crossings** (point) — a point at each detected crossing.
- **Report** (string) — a text summary (crossings, shadows, defects, fallbacks).

## Related

- [Crossing Census](node-crossing-census) · [Stability Sweep](node-stability-sweep) — the two weave diagnostics.
- [Button](node-button) — drive Calculate.
- [Combine nodes](nodes-combine)
