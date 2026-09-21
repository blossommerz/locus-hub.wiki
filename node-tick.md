<!-- breadcrumb -->
[Home](Home) > [Construct](nodes-construct) > Tick

< Previous: [Perpendicular Offset](node-perpendicular-offset) | Next: [Dimension: Linear](node-dimension-linear) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-tick.png" width="60" alt="Tick node icon">&nbsp;&nbsp;&nbsp;Tick (node)</h1>

*A tick mark centred on a point that sits on a line or circle - a short segment on a line, a short arc on a circle.*

<p align="center"><img src="images/diagrams/node-tick.png" width="334" alt="Tick node diagram"></p>

**Category:** [Construct](nodes-construct) | **Add menu:** Construct > Tick

## Inputs

- **Anchor** (point): the basis point on the host where the mark is centred.
- **Host** (any): the line or circle the mark rides.
- **Length** (number, editable): the whole mark's length.

## Outputs

- **Tick** (curve): the mark:
  - on a **line** host, a short **segment** along the line's direction, centred on the anchor;
  - on a **circle** host, a short **arc** of that circle centred on the anchor's angle (its angular half-span is Length / 2 / radius).

< Previous: [Perpendicular Offset](node-perpendicular-offset) | Next: [Dimension: Linear](node-dimension-linear) >

## Related

- **In the modeling view:** the tick marks made with [Straightedge](draw-straightedge) and [Compass](draw-compass).
- [Convert to Nodes](convert-to-nodes) emits this for a converted tick; **Length** comes out as an outside **Slider**: the same size the arrow keys nudge on the canvas.
