<!-- breadcrumb -->
[Home](Home) > [Construct](nodes-construct) > Midpoint

< Previous: [Tangent](node-tangent) | Next: [Divide](node-divide) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-midpoint.png" width="60" alt="Midpoint node icon">&nbsp;&nbsp;&nbsp;Midpoint (node)</h1>

*The point halfway between two points (pairs lists index-for-index).*

<p align="center"><a href="images/diagrams/node-midpoint-effect.png"><img src="images/diagrams/node-midpoint-effect.png" width="400" alt="Two points with the midpoint marked in point blue exactly halfway between them."></a></p>

<p align="center"><a href="images/diagrams/node-midpoint.png"><img src="images/diagrams/node-midpoint.png" width="334" alt="Midpoint node diagram"></a></p>

**Category:** [Construct](nodes-construct) | **Add menu:** Construct > Midpoint


## Inputs

- **Segment** (curve): wire a segment to use its two endpoints instead of Point A and Point B.
- **Point A** (point): one end of the span.
- **Point B** (point): the other end of the span.

## Outputs

- **Point** (point): the point halfway between A and B.

## What it is for

The point halfway along a span. Wire a Segment, or give it two points.

A wired Segment wins over Point A and Point B. The output is a list, one midpoint per segment, or per index-matched pair of points, so it drops straight into anything that takes a point list.


< Previous: [Tangent](node-tangent) | Next: [Divide](node-divide) >

## Related

- **In the modeling view:** [Point: Midpoint](construct-midpoint) - construct the same midpoint directly on the canvas.
