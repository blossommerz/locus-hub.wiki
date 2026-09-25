<!-- breadcrumb -->
[Home](Home) > [Construct](nodes-construct) > Dimension: Linear

< Previous: [Tick](node-tick) | Next: [Dimension: Angle](node-dimension-angle) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-dimension-linear.png" width="60" alt="Dimension: Linear node icon">&nbsp;&nbsp;&nbsp;Dimension: Linear (node)</h1>

*A linear dimension between two points - build a measurement annotation right in the graph.*

<p align="center"><img src="images/diagrams/node-dimension-linear.png" width="334" alt="Dimension: Linear node diagram"></p>

**Category:** [Construct](nodes-construct) | **Add menu:** Construct > Dimension: Linear

## Inputs

- **Point 1** (point) / **Point 2** (point): the span to measure.
- **Distance** (any, editable): how far the dimension line floats off the span. Wire a **point** and the line passes through it (the distance socket, like the [Directed Rectangle](node-rectangle-directed)'s Width), or give a **number** or a value **field**.
- **Type**: a dropdown: **Aligned** (distance along a->b), **Horizontal** (|Δx|), or **Vertical** (|Δy|). A wired integer overrides it by index (0/1/2).

## Outputs

- **Dimension** (any): a **dimension** payload, materialized into a real model dimension by [Realize](node-realize). The output is a **list** (each entry indexes its own points), so wire it through [Collect](node-collect) to gather many dimensions at once.

## What it is for

The same idea across a span rather than around a corner. Point 1 and Point 2 set what is measured, Distance sets how far the dimension line floats off it, and Type chooses whether that reads along the span or as pure horizontal or vertical.

Like the other dimension nodes it produces an annotation, not geometry, and stays invisible until [Realize](node-realize).


< Previous: [Tick](node-tick) | Next: [Dimension: Angle](node-dimension-angle) >

## Related

- **In the modeling view:** [Dimension: Linear](draw-dimension) - draw the same dimension by hand.
- [Arrow Style](node-arrow-style): set the arrowheads before you realize it.
- [Dimensions](dimensions): what dimensions measure, how they're styled, and how they export.
- A node-made dimension behaves and **exports** exactly like a hand-drawn one, on the same Annotations layer.
