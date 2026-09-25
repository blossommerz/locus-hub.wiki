<!-- breadcrumb -->
[Home](Home) > [Construct](nodes-construct) > Dimension: Angle

< Previous: [Dimension: Linear](node-dimension-linear) | Next: [Dimension: Radial](node-dimension-radial) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-dimension-angle.png" width="60" alt="Dimension: Angle node icon">&nbsp;&nbsp;&nbsp;Dimension: Angle (node)</h1>

*An angular dimension from three points - vertex plus two arms.*

<p align="center"><img src="images/diagrams/node-dimension-angle.png" width="334" alt="Dimension: Angle node diagram"></p>

**Category:** [Construct](nodes-construct) | **Add menu:** Construct > Dimension: Angle

## Inputs

- **Vertex** (point): the corner the angle opens from.
- **Arm 1** (point) / **Arm 2** (point): a point on each arm.
- **Radius** (any, editable): the arc radius (how far out the dimension arc draws). Wire a **point** and the radius is its distance from the vertex, or give a **number** or a value **field**.
- **Reflex** (boolean): wire a [Toggle](node-toggle) to measure the **reflex** angle (> 180 degrees) instead of the minor one.

## Outputs

- **Dimension** (any): a **dimension** payload, materialized by [Realize](node-realize). It's a **list**, so [Collect](node-collect) gathers many.

## What it is for

Builds an angular dimension from three points instead of drawing one by hand, so the annotation tracks whatever the graph produces.

Nothing appears in the model until the output runs into [Realize](node-realize). The output is a list, so use [Collect](node-collect) to gather several into one stream.


< Previous: [Dimension: Linear](node-dimension-linear) | Next: [Dimension: Radial](node-dimension-radial) >

## Related

- **In the modeling view:** [Dimension: Angle](draw-dimension-angle) - draw the same dimension by hand.
- [Arrow Style](node-arrow-style): set the arc's arrowheads.
- [Dimensions](dimensions): measuring, styling, and export.
