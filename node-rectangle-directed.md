<!-- breadcrumb -->
[Home](Home) › [Primitives](nodes-primitives) › Rectangle: Directed

‹ Previous: [Rectangle: XY-Aligned](node-rectangle-xy-aligned) | Next: [Square](node-square) ›

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-rectangle-directed.png" width="60" alt="Rectangle: Directed node icon">&nbsp;&nbsp;&nbsp;Rectangle: Directed (node)</h1>

*A rectangle from one edge and a perpendicular width — at any angle.*

<p align="center"><a href="images/diagrams/node-rectangle-directed.png"><img src="images/diagrams/node-rectangle-directed.png" width="334" alt="Rectangle: Directed node diagram"></a></p>

**Category:** [Primitives](nodes-primitives) · **Add menu:** Primitives ▸ Rectangle: Directed

**Corner 1** and **Corner 2** set one edge — the baseline — and the rectangle is built out perpendicular to it, so tilting that edge tilts the whole rectangle. How far the opposite edge sits from the baseline is the **width**. It pairs the corner lists index-for-index, one rectangle per pair. For an upright rectangle that never tilts, use [Rectangle: XY-Aligned](node-rectangle-xy-aligned).

## Setting the width

There are three ways to set the width, checked in order: a wired **Through** point wins; otherwise the **Width** input is read — as a number, or as a value field.

### Through a point

<p align="center"><a href="images/diagrams/node-rectangle-directed-through.png"><img src="images/diagrams/node-rectangle-directed-through.png" width="380" alt="Width from a Through point"></a></p>

Wire a point into **Through** and the far edge's line is placed to pass through it — the width becomes the perpendicular distance from the baseline to that point. Reach for this when the rectangle needs to reach a specific point. A wired Through point overrides whatever is on **Width**.

### A number

<p align="center"><a href="images/diagrams/node-rectangle-directed-width-number.png"><img src="images/diagrams/node-rectangle-directed-width-number.png" width="380" alt="Width from a number"></a></p>

With no Through point wired, wire a number into **Width** — typed, or from a [Slider](node-slider) or [Number](node-number). Every rectangle gets that fixed perpendicular width; a negative value builds it on the other side of the baseline.

### A value field

<p align="center"><a href="images/diagrams/node-rectangle-directed-width-field.png"><img src="images/diagrams/node-rectangle-directed-width-field.png" width="380" alt="Width from a value field"></a></p>

Wire a value field into **Width** (for example [Image Sample](node-image-sample) → [Graph Mapper](node-graph-mapper)). Each rectangle's width is sampled from the field at the midpoint of its baseline, so a row of baselines becomes bars whose heights read off the image.

## Inputs

- **Corner 1** (point) / **Corner 2** (point) — the baseline edge.
- **Through** (point) — optional; the far edge passes through this point. When wired, it overrides Width.
- **Width** (any) — a number (in **mm**), a value field, or a **list** (one width per rectangle); the perpendicular distance to the far edge when no Through point is wired.

## Outputs

- **Geometry** (region) — one rectangle per pair of corners.

## Related

- **In the modeling view:** [Rectangle (directed)](draw-rect-directed) — draw the same rectangle directly on the canvas.
- [Image Sample](node-image-sample) · [Graph Mapper](node-graph-mapper) — value-field sources for the **Width** input (image-driven bars).
- [Field-aware nodes](field-nodes) — which inputs can read a field · [The halftone pipeline](pipeline)
