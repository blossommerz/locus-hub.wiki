<!-- breadcrumb -->
[Home](Home) › [Primitives](nodes-primitives) › Triangular Grid

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-triangular-grid.png" width="60" alt="Triangular Grid node icon">&nbsp;&nbsp;&nbsp;Triangular Grid (node)</h1>

*An equilateral triangular lattice of points. (Shown as **Tri Grid** on the canvas.)*

<p align="center"><img src="images/diagrams/node-triangular-grid.png" width="360" alt="Triangular Grid node diagram"></p>

**Category:** [Primitives](nodes-primitives) · **Add menu:** Primitives ▸ Tri Grid

Like [Grid](node-grid), but with a **single** spacing: each row is staggered by half a step and set at the equilateral height, so every cell is an equilateral triangle. Like Grid it has **two outputs**: **Points**, the bare lattice, and **Segments**, the mesh edges in all three directions.

## Inputs

- **Count X** (number) — points per row.
- **Count Y** (number) — number of rows.
- **Spacing** (number) — the single step; both the horizontal pitch and (via the equilateral height) the row spacing derive from it.

## Outputs

- **Points** (point) — the bare triangular lattice.
- **Segments** (curve) — the mesh edges, all three directions.

## What it does

<p align="center"><img src="images/diagrams/node-triangular-grid-effect.png" width="500" alt="The Triangular Grid node produces an equilateral triangular lattice: each row is staggered by half a step and set at the equilateral height, so every cell is an equilateral triangle. A single Spacing sets the whole lattice. The Segments output draws the mesh edges in all three directions."></p>

A **single Spacing** drives the whole lattice — rows staggered by half a step at the equilateral height, so every cell is an equilateral triangle. The **Segments** output draws the mesh edges in all three directions.
