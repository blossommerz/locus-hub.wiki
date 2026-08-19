<!-- breadcrumb -->
[Home](Home) › [Primitives](nodes-primitives) › Grid

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-grid.png" width="60" alt="Grid node icon">&nbsp;&nbsp;&nbsp;Grid (node)</h1>

*A parametric rectangular lattice of points.*

<p align="center"><img src="images/diagrams/node-grid.png" width="360" alt="Grid node diagram"></p>

**Category:** [Primitives](nodes-primitives) · **Add menu:** Primitives ▸ Grid

Four numbers — two counts and two spacings — define a rectangular lattice. Each is an input **port**: it shows an editable value when nothing is wired, or it can be driven by a [Slider](node-slider) so the grid resizes live. It has **two outputs**: **Points**, the bare lattice (feed it into a [Circle: Center Radius](node-circle-center-radius) as centres, into a rectangle's corners, or on to Realize), and **Segments**, the same lattice drawn with its row and column lines.

## Inputs

- **Count X** (number) — how many columns.
- **Count Y** (number) — how many rows.
- **Spacing X** (number) — horizontal gap between points.
- **Spacing Y** (number) — vertical gap between points.

## Outputs

- **Points** (point) — the bare lattice of points.
- **Segments** (curve) — the row and column lines through the lattice.

## What it does

<p align="center"><img src="images/diagrams/node-grid-effect.png" width="500" alt="The Rectangular Grid node produces a Count X by Count Y lattice of points spaced by Spacing X horizontally and Spacing Y vertically. The Segments output draws the row and column lines through the lattice."></p>

The four numbers lay out the lattice: **Count X × Count Y** points at **Spacing X / Spacing Y**. The **Points** output is the bare lattice; the **Segments** output adds the row and column lines shown here.
