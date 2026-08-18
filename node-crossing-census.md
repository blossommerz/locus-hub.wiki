<!-- breadcrumb -->
[Home](Home) › [Data](nodes-data) › Crossing Census

# Node Library

<!-- /breadcrumb -->

<!-- assets pending: images/icons/node-crossing-census.png, images/diagrams/node-crossing-census.png -->
<h1><img src="images/icons/node-crossing-census.png" width="60" alt="Crossing Census node icon">&nbsp;&nbsp;&nbsp;Crossing Census (node)</h1>

*Diagnostic: find the valence-4 crossings and report their opposite-pair angles. Press Calculate to run.*

<p align="center"><img src="images/diagrams/node-crossing-census.png" width="334" alt="Crossing Census node diagram"></p>

**Category:** [Data](nodes-data) · **Add menu:** Data ▸ Crossing Census

A diagnostic companion to [Weave](node-weave). It scans the same seam geometry, finds every point where four strand-ends meet (a true crossing), and reports the angles of the opposite pairs — so you can confirm crossings are landing where you expect before committing to a full solve. Like Weave, it runs on **Calculate** rather than live.

## Inputs

- **Calculate** (trigger) — run the census.
- **Geometry** (any) — the seam contours to inspect.
- **Tol** (number) — point-clustering tolerance.

## Outputs

- **Crossings** (point) — a point at each detected crossing.
- **Report** (string) — the per-crossing angle summary.

## Related

- [Weave](node-weave) · [Stability Sweep](node-stability-sweep)
- [Data nodes](nodes-data)
