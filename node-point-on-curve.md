<!-- breadcrumb -->
[Home](Home) › [Construct](nodes-construct) › Point on Curve

‹ Previous: [Divide](node-divide) | Next: [Point on Ellipse](node-point-on-ellipse) ›

# Node Library

<!-- /breadcrumb -->

<!-- assets pending: images/icons/node-point-on-curve.png (icon — Blossom to draw) -->
<h1><img src="images/icons/node-point-on-curve.png" width="60" alt="Point on Curve node icon">&nbsp;&nbsp;&nbsp;Point on Curve (node)</h1>

*A point that rides along a curve — `t` is a fraction (0–1) on a segment, an angle (radians) on a circle or arc, a distance along a ray, or a signed distance along an infinite line.*

<p align="center"><img src="images/diagrams/node-point-on-curve.png" width="334" alt="Point on Curve node diagram"></p>

**Category:** [Construct](nodes-construct) · **Add menu:** Construct ▸ Point on Curve

## Inputs

- **Curve** (curve) — the host the point rides on: a segment, ray, infinite line, circle, or arc.
- **t** (number, editable) — where along the host the point sits. What `t` *means* follows the host, matching the modeling-view glider exactly:
  - **Segment** — a **fraction** from 0 (start) to 1 (end).
  - **Circle** or **arc** — an **angle** in radians.
  - **Ray** — a **distance** from the ray's start.
  - **Infinite line** — a **signed distance** along the line from its anchor (either direction).

## Outputs

- **Point** (point) — the point at `t` on the curve. One point per curve; wire a list of curves, or drive `t` from a [Slider](node-slider), to sweep many.

## Related

- **In the modeling view:** [Point on Object](construct-point-on-object) — place the same gliding point directly on the canvas.
- [Convert to Nodes](convert-to-nodes) emits this node when it rebuilds a glider; the `t` value comes out as an outside **Slider**, so the point stays adjustable.
- For a point riding an **ellipse**, see [Point on Ellipse](node-point-on-ellipse) — an ellipse has no analytic curve to ride, so it takes the three axis points instead.
