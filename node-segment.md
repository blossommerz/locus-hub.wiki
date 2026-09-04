<!-- breadcrumb -->
[Home](Home) › [Primitives](nodes-primitives) › Segment

‹ Previous: [Point: Polar](node-point-polar) | Next: [Line](node-line) ›

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-segment.png" width="60" alt="Segment node icon">&nbsp;&nbsp;&nbsp;Segment (node)</h1>

*A finite edge between two points.*

<p align="center"><a href="images/diagrams/node-segment-effect.png"><img src="images/diagrams/node-segment-effect.png" width="460" alt="A segment produced between two input points, A and B; the segment is accent."></a></p>

<p align="center"><a href="images/diagrams/node-segment.png"><img src="images/diagrams/node-segment.png" width="334" alt="Segment node diagram"></a></p>

**Category:** [Primitives](nodes-primitives) · **Add menu:** Primitives ▸ Segment


## Inputs

- **Start** (point) — the point the segment begins at.
- **End** (point) — the point the segment ends at.

Point lists pair index-for-index. Wire a *list* of points into one side and a *single* point into the other, and that single point is shared with every point on the list — one segment per list entry.

## Outputs

- **Segment** (curve) — the finite straight edge between the two points — a single segment, or a list of segments when a list is wired in.

## Related

- **In the modeling view:** [Segment](draw-segment) — draw the same segment directly on the canvas.
