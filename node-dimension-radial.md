<!-- breadcrumb -->
[Home](Home) > [Construct](nodes-construct) > Dimension: Radial

< Previous: [Dimension: Angle](node-dimension-angle) | Next: [Arrow Style](node-arrow-style) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-dimension-radial.png" width="60" alt="Dimension: Radial node icon">&nbsp;&nbsp;&nbsp;Dimension: Radial (node)</h1>

*A radius (or diameter) dimension from a center point and a rim point.*

<p align="center"><img src="images/diagrams/node-dimension-radial.png" width="334" alt="Dimension: Radial node diagram"></p>

**Category:** [Construct](nodes-construct) | **Add menu:** Construct > Dimension: Radial

## Inputs

- **Center** (point): the circle's center.
- **Rim** (point): a point on the circle; the radius is `|Rim - Center|` and the leader points at it. No target circle is needed - the two points define it.
- **Distance** (any, editable): the label's distance from the center, which picks **inside** (< radius) or **outside** placement. Wire a **point** (distance from the center), or give a **number** or **field**; the default sits the label at the rim.
- **Diameter** (boolean): wire a [Toggle](node-toggle) to label the **diameter** instead of the radius.

## Outputs

- **Dimension** (any): a **dimension** payload, materialized by [Realize](node-realize). A **list**, so [Collect](node-collect) gathers many.

## What it is for

Labels a circle's radius or diameter from two points, a center and a point on the rim. No actual circle needs to exist; the two points define the one being measured.

Distance decides more than spacing here: a value below the radius puts the label inside the circle, above it puts the label outside. Like the other dimension nodes, nothing shows until [Realize](node-realize).


< Previous: [Dimension: Angle](node-dimension-angle) | Next: [Arrow Style](node-arrow-style) >

## Related

- **In the modeling view:** [Dimension: Radial](draw-dimension-radial) - draw the same dimension by hand, with the same inside/outside placement.
- [Arrow Style](node-arrow-style): set the leader's arrowhead.
- [Dimensions](dimensions): measuring, styling, and export.
