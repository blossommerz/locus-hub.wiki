<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Keep Every Nth

< Previous: [Filter by Area](node-filter-by-area) | Next: [Keep by Pattern](node-keep-by-pattern) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-filter-by-index.png" width="60" alt="Keep Every Nth node icon">&nbsp;&nbsp;&nbsp;Keep Every Nth (node)</h1>
<!-- Renamed "Filter by Index" -> "Keep Every Nth" (v0.1.33x). Page slug/filename kept as node-filter-by-index to preserve inbound links; type id is still filterByIndex. Icon (Vera, 2026-08-25) reuses the filterByIndex glyph. -->

*Keep every Nth item and reject the rest - Every sets the step, Offset the phase. Both outputs are live.*

<p align="center"><a href="images/diagrams/node-filter-by-index-effect.png"><img src="images/diagrams/node-filter-by-index-effect.png" width="460" alt="A list of eight items indexed 0 to 7. With Every 2 and Offset 0, the Kept output holds items 0, 2, 4, 6 (shown in accent) and the Rejected output holds items 1, 3, 5, 7 (shown ghosted) - the two outputs partition the list by position, and neither is lost."></a></p>

<p align="center"><a href="images/diagrams/node-filter-by-index-grid-effect.png"><img src="images/diagrams/node-filter-by-index-grid-effect.png" width="520" alt="Two side-by-side 6 by 6 grids of 36 items, indexed 0 to 35 in reading order. With Every 4, the left grid highlights the Kept items (0, 4, 8, 12, ..., 32) in accent; the right grid highlights their exact complement, the Rejected items, in neutral. Ghosted cells in each grid show what that output drops."></a></p>

<p align="center"><a href="images/diagrams/node-filter-by-index.png"><img src="images/diagrams/node-filter-by-index.png" width="334" alt="Keep Every Nth node diagram"></a></p>

**Category:** [Data](nodes-data) | **Add menu:** Data > Keep Every Nth


Routes each item to **Kept** or **Rejected** by its position in the list. **Every** sets the step - Every 2 keeps every other item, Every 3 keeps one in three. **Offset** shifts the phase, so the pattern can start on a different item; it wraps, so a negative Offset still lands in range. Because **Rejected** is a live output too, you can style the dropped items differently instead of losing them.

Every and Offset are inline-editable on the node face - double-click and type, no wiring needed.

## Inputs

- **Geometry** (any): the list of items to filter by position.
- **Every** (number, editable: default 2)
- **Offset** (number, editable: default 0)

## Outputs

- **Kept** (any): the items at every Nth position
- **Rejected** (any): the items in between

## What it is for

The point is usually two treatments rather than one selection. Feed Kept and Rejected into different [Style](node-style) nodes and a plain grid becomes a checkerboard, or every third tile picks up an accent, without you drawing two patterns.

Offset is how you line that up: same step, different phase, so two of these on the same list can divide it between them.


< Previous: [Filter by Area](node-filter-by-area) | Next: [Keep by Pattern](node-keep-by-pattern) >
