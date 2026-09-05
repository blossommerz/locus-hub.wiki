<!-- breadcrumb -->
[Home](Home) › [Combine](nodes-combine) › Auto Region

‹ Previous: [Region](node-region) | Next: [Union](node-union) ›

# Node Library

<!-- /breadcrumb -->

<!-- assets pending: images/icons/node-auto-region.png (icon — Blossom to draw) -->
<h1><img src="images/icons/node-auto-region.png" width="60" alt="Auto Region node icon">&nbsp;&nbsp;&nbsp;Auto Region (node)</h1>

*Turn a pile of crossing curves into every enclosed region at once — the automatic sibling of Region.*

<p align="center"><a href="images/diagrams/node-auto-region.png"><img src="images/diagrams/node-auto-region.png" width="334" alt="Auto Region node diagram"></a></p>

**Category:** [Combine](nodes-combine) · **Add menu:** Combine ▸ Auto Region

## Inputs

- **Geometry** (any) — the curves to close into regions. They needn't meet end to end: a realized tiling, a net of crossing lines, overlapping shapes — anything with enclosed areas.
- **Tolerance** (number, editable) — endpoints closer together than this are welded before the faces are found (default 0.001).

## Outputs

- **Regions** (region) — every enclosed face, each handed back as its own filled region.

## What Auto Region does

Where [Region](node-region) needs a single, tidy closed loop, **Auto Region** takes a messy pile of curves and finds *all* the regions in it automatically. It **nodes every crossing** (splitting curves where they meet), **welds** endpoints within Tolerance, and returns **every enclosed face** as its own filled region. Curves that dangle and bound nothing are ignored, and **arcs stay arcs** — no sampling.

It runs in the Rust boolean kernel — the same arrangement the modeling canvas's paint-bucket [Fill](regions-booleans) uses, except it hands back *all* the faces at once instead of just the one you click.

## Related

- [Region](node-region) — the manual sibling: one closed loop of edges → one region.
- [Group by Shape](node-group-by-shape) — sort the resulting regions into groups of the same shape.
- [Regions & booleans](regions-booleans) — the modeling-view Fill and the region model.
