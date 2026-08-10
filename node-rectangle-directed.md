<h1><img src="images/icons/node-rectangle-directed.png" width="60" alt="Rectangle: Directed node icon">&nbsp;&nbsp;&nbsp;Rectangle: Directed (node)</h1>

*A rectangle from two adjacent corners (one edge); width from a Through point (far edge passes through it) or a signed perpendicular Width; pairs point lists index-for-index; or wire a value Field into Width for image-driven bar heights (sampled at each base-edge midpoint).*

**Category:** [Primitives](nodes-primitives) · **Add menu:** Primitives ▸ Rectangle: Directed


## Inputs

- **Corner 1** (point)
- **Corner 2** (point)
- **Through** (point)
- **Width** (any)

## Outputs

- **Geometry** (region)

## Setting the width — Through point, number, or field

The far edge's distance from the a→b baseline can come from three places, in priority order:

- **A Through point** (wired) — the width is the signed perpendicular distance from the baseline to that point, so the far edge's line passes exactly through it. This always wins when present.
- **A number Width** — that width, perpendicular to the baseline.
- **A value field into Width** — each rectangle's width is sampled at the **midpoint of its base edge**, turning a row of baselines into bars whose height reads off an image.
