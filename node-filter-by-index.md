<!-- breadcrumb -->
[Home](Home) › [Data](nodes-data) › Filter by Index

# Node Library

<!-- /breadcrumb -->

<h1>Filter by Index (node)</h1>
<!-- icon pending: images/icons/node-filter-by-index.png — Blossom to design + upload -->

*Keep every Nth item and reject the rest — Every sets the step, Offset the phase. Both outputs are live.*

<p align="center"><img src="images/diagrams/node-filter-by-index.png" width="334" alt="Filter by Index node diagram"></p>

**Category:** [Data](nodes-data) · **Add menu:** Data ▸ Filter by Index


Routes each item to **Kept** or **Rejected** by its position in the list. **Every** sets the step — Every 2 keeps every other item, Every 3 keeps one in three. **Offset** shifts the phase, so the pattern can start on a different item; it wraps, so a negative Offset still lands in range. Because **Rejected** is a live output too, you can style the dropped items differently instead of losing them.

Every and Offset are inline-editable on the node face — double-click and type, no wiring needed.

## Inputs

- **Geometry** (any)
- **Every** (number, editable — default 2)
- **Offset** (number, editable — default 0)

## Outputs

- **Kept** (any) — the items at every Nth position
- **Rejected** (any) — the items in between
