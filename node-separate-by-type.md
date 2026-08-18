<!-- breadcrumb -->
[Home](Home) › [Data](nodes-data) › Separate by Type

# Node Library

<!-- /breadcrumb -->

<h1>Separate by Type (node)</h1>
<!-- icon pending: images/icons/node-separate-by-type.png — Blossom to design + upload -->

*Split geometry into its loose points, open curves, and closed regions.*

<p align="center"><img src="images/diagrams/node-separate-by-type.png" width="334" alt="Separate by Type node diagram"></p>

**Category:** [Data](nodes-data) · **Add menu:** Data ▸ Separate by Type


Sorts a mixed bundle of geometry into three clean streams by kind — so you can route each to a different downstream node (fill only the regions, say, or dedupe only the points).

## Inputs

- **Geometry** (any)

## Outputs

- **Points** (point)
- **Curves** (curve) — the open (unclosed) contours
- **Regions** (region) — the closed contours
