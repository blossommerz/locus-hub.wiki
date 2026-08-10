<h1><img src="images/icons/node-circle-center-radius.png" width="60" alt="Circle: Center Radius node icon">&nbsp;&nbsp;&nbsp;Circle: Center Radius (node)</h1>

*A circle at each centre; radius from a number, an arc/circle's radius, or a segment's length; or wire a value Field into Radius for per-circle image-driven halftones.*

**Category:** [Primitives](nodes-primitives) · **Add menu:** Primitives ▸ Circle: Center Radius


## Inputs

- **Center** (point)
- **Radius** (any)

## Outputs

- **Geometry** (region)

## The Radius input

The **Radius** socket is typed *any* — it adapts to whatever you wire in:

- **A number** — every circle uses that radius.
- **A circle or arc** — its exact radius is reused (read directly, not sampled).
- **A segment, or two points** — the distance between the ends becomes the radius.
- **Three or more points** — their average distance from the centroid, a mean radius.
- **A value field** (Image Sample → Graph Mapper) — each circle's radius is sampled at its own centre, so a grid of centres becomes a halftone of dots sized by tone.
