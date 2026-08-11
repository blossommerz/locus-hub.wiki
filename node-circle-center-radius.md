<h1><img src="images/icons/node-circle-center-radius.png" width="60" alt="Circle: Center Radius node icon">&nbsp;&nbsp;&nbsp;Circle: Center Radius (node)</h1>

*A circle at each centre; radius from a number, an arc/circle's radius, or a segment's length; or wire a value Field into Radius for per-circle image-driven halftones.*

<p align="center"><img src="images/diagrams/node-circle-center-radius.png" width="334" alt="Circle: Center Radius node diagram"></p>

**Category:** [Primitives](nodes-primitives) · **Add menu:** Primitives ▸ Circle: Center Radius


## Inputs

- **Center** (point)
- **Radius** (any)

## Outputs

- **Geometry** (region)

## What you wire into Radius

The **Radius** socket is typed *any*, so it takes on the colour and shape of whatever you connect. Each accepted input is shown below; the section that follows explains how each one sets the circle.

<p align="center"><img src="images/diagrams/node-circle-radius-number.png" width="380" alt="Radius from a number"></p>

<p align="center"><img src="images/diagrams/node-circle-radius-circle.png" width="380" alt="Radius from a circle"></p>

<p align="center"><img src="images/diagrams/node-circle-radius-curve.png" width="380" alt="Radius from an arc or segment"></p>

<p align="center"><img src="images/diagrams/node-circle-radius-points.png" width="380" alt="Radius from two or more points"></p>

<p align="center"><img src="images/diagrams/node-circle-radius-field.png" width="380" alt="Radius from a value field"></p>

## The Radius input

What each connected type does:

- **A number** — every circle uses that radius.
- **A circle or arc** — its exact radius is reused (read directly, not sampled).
- **A segment, or two points** — the distance between the ends becomes the radius.
- **Three or more points** — their average distance from the centroid, a mean radius.
- **A value field** (Image Sample → Graph Mapper) — each circle's radius is sampled at its own centre, so a grid of centres becomes a halftone of dots sized by tone.
