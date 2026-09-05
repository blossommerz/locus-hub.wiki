<!-- breadcrumb -->
[Home](Home) › [Data](nodes-data) › Sort

‹ Previous: [Shift](node-shift) | Next: [Group by Shape](node-group-by-shape) ›

# Node Library

<!-- /breadcrumb -->

<!-- assets pending: images/icons/node-sort.png (icon — Blossom to draw) -->
<h1><img src="images/icons/node-sort.png" width="60" alt="Sort node icon">&nbsp;&nbsp;&nbsp;Sort (node)</h1>

*Order items by a geometric key.*

<p align="center"><a href="images/diagrams/node-sort.png"><img src="images/diagrams/node-sort.png" width="334" alt="Sort node diagram"></a></p>

**Category:** [Data](nodes-data) · **Add menu:** Data ▸ Sort

## Inputs

- **Geometry** (any) — the list to sort.
- **By** (number, editable — default 0) — the sort key: **0** Area · **1** X · **2** Y · **3** Radius (distance from origin) · **4** Angle (about origin).
- **Descending** (boolean) — flip the order so the largest / last-by-key comes first.

## Outputs

- **Geometry** (any) — the same items, reordered by the key.

## What Sort is for

Reorders a list by a **measured property** rather than by position: area, position (X or Y), distance from the origin, or angle around it. Type the key's number into **By**; flip **Descending** to reverse the direction.

Sorting **by Angle** is the quick way to put a scattered set of points or tiles into a clean go-around order before wiring them into a [Polygon](node-polygon) or [Place](node-place) — the difference between a tidy ring and a tangle. Sorting **by Area** lets a downstream [Keep Range](node-keep-range) grab, say, the three biggest faces.

## Related

- [Reverse](node-reverse) · [Shift](node-shift) — the other list-order nodes
- [Area](node-area) — the measure behind the Area key
- [Keep Range](node-keep-range) — take the top-N after sorting
- [Lists & collections](lists-collections) — how a list travels one wire
