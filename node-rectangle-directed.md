<!-- breadcrumb -->
[Home](Home) > [Primitives](nodes-primitives) > Rectangle: Directed

< Previous: [Rectangle: XY-Aligned](node-rectangle-xy-aligned) | Next: [Square](node-square) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-rectangle-directed.png" width="60" alt="Rectangle: Directed node icon">&nbsp;&nbsp;&nbsp;Rectangle: Directed (node)</h1>

*A rectangle from one edge and a perpendicular width - at any angle.*

<p align="center"><a href="images/diagrams/node-rectangle-directed.png"><img src="images/diagrams/node-rectangle-directed.png" width="334" alt="Rectangle: Directed node diagram"></a></p>

**Category:** [Primitives](nodes-primitives) | **Add menu:** Primitives > Rectangle: Directed

**Corner 1** and **Corner 2** set one edge - the baseline - and the rectangle is built out perpendicular to it, so tilting that edge tilts the whole rectangle. How far the opposite edge sits from the baseline is the **width**. It pairs the corner lists index-for-index, one rectangle per pair. For an upright rectangle that never tilts, use [Rectangle: XY-Aligned](node-rectangle-xy-aligned).

## Setting the width

The single **Width** input sets the far edge, and *how* depends on what you wire in - a point, a number, or a value field.

### Through a point

<p align="center"><a href="images/diagrams/node-rectangle-directed-through.png"><img src="images/diagrams/node-rectangle-directed-through.png" width="380" alt="Width from a point wired into the Width input"></a></p>

Wire a **point** into **Width** and the far edge is placed to pass through it - the width becomes the perpendicular distance from the baseline to that point. Reach for this when the rectangle needs to reach a specific spot. A wired point takes priority; a number or field is read otherwise.

### A number

<p align="center"><a href="images/diagrams/node-rectangle-directed-width-number.png"><img src="images/diagrams/node-rectangle-directed-width-number.png" width="380" alt="Width from a number"></a></p>

Wire a number into **Width** - typed, or from a [Slider](node-slider) or [Number](node-number). Every rectangle gets that fixed perpendicular width; a negative value builds it on the other side of the baseline.

### A value field

<p align="center"><a href="images/diagrams/node-rectangle-directed-width-field.png"><img src="images/diagrams/node-rectangle-directed-width-field.png" width="380" alt="Width from a value field"></a></p>

Wire a value field into **Width** (for example [Image Sample](node-image-sample) -> [Graph Mapper](node-graph-mapper)). Each rectangle's width is sampled from the field at the midpoint of its baseline, so a row of baselines becomes bars whose heights read off the image.

## Inputs

- **Corner 1** (point) / **Corner 2** (point): the baseline edge.
- **Width** (any): sets the far edge four ways: a **point** (the edge passes through it), a **number** (in **mm**), a **value field**, or a **list** (one width per rectangle). Point and number lists pair with the corners index-for-index.

## Outputs

- **Region** (region): one rectangle per pair of corners.
- **Edges** (curve): its sides, as separate curves, grouped per shape.
- **Points** (point): its corners, grouped the same way.

The three are views of the same shape, so build on whichever suits. For what the shape was **built from**, rather than what it is, use [Explode](node-explode).

< Previous: [Rectangle: XY-Aligned](node-rectangle-xy-aligned) | Next: [Square](node-square) >

## Related

- **In the modeling view:** [Rectangle (directed)](draw-rect-directed) - draw the same rectangle directly on the canvas.
- [Image Sample](node-image-sample) | [Graph Mapper](node-graph-mapper): value-field sources for the **Width** input (image-driven bars).
- [Field-aware nodes](field-nodes): which inputs can read a field | [The halftone pipeline](pipeline)
