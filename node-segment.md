<!-- breadcrumb -->
[Home](Home) > [Primitives](nodes-primitives) > Segment

< Previous: [Point: Polar](node-point-polar) | Next: [Line](node-line) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-segment.png" width="60" alt="Segment node icon">&nbsp;&nbsp;&nbsp;Segment (node)</h1>

*A finite edge between two points - wire a list of points against a single point for a list of segments.*

<p align="center"><a href="images/diagrams/node-segment-effect.png"><img src="images/diagrams/node-segment-effect.png" width="460" alt="A single shared point with a list of three points; a segment runs from the shared point to each list point - a fan of three segments."></a></p>

<p align="center"><a href="images/diagrams/node-segment.png"><img src="images/diagrams/node-segment.png" width="334" alt="Segment node diagram"></a></p>

**Category:** [Primitives](nodes-primitives) | **Add menu:** Primitives > Segment


## Inputs

- **Start** (point): the point the segment begins at.
- **End** (point): the point the segment ends at.

Point lists pair index-for-index. Wire a *list* of points into one side and a *single* point into the other, and that single point is shared with every point on the list - one segment per list entry.

## Outputs

- **Segment** (curve): the finite straight edge between the two points - a single segment, or a list of segments when a list is wired in.

## What it is for

A straight edge with two ends, the simplest thing in the graph that is a shape rather than a position.

Segments are the usual raw material: wire several into [Region: Curves](node-region) to make something fillable, into [Offset](node-offset) to thicken them, or into [Mark as Seam](node-mark-as-seam) to tag a boundary. The pairing rule above is what makes a fan or a star easy, one point shared against a list of others.

Unlike a [Line](node-line) or a [Ray](node-ray), a segment stops where you put it, so it can bound a region.


< Previous: [Point: Polar](node-point-polar) | Next: [Line](node-line) >

## Related

- **In the modeling view:** [Segment](draw-segment) - draw the same segment directly on the canvas.
