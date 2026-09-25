<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Explode Segment

< Previous: [Data](nodes-data) | Next: [Explode Line](node-explode-line) >

# Node Library

<!-- /breadcrumb -->

> [!IMPORTANT]
> **Retired.** This node is no longer in the menus. Use **[Explode](node-explode)**, which answers for every shape and takes a group apart a layer at a time. Documents built with this node still open and still work.


<h1>Explode Segment (node)</h1>
<!-- icon pending: images/icons/node-explode-segment.png - Blossom to design + upload -->

*A segment's two endpoints (Start, End).*

<p align="center"><a href="images/diagrams/node-explode-segment-effect.png"><img src="images/diagrams/node-explode-segment-effect.png" width="460" alt="A neutral segment with its two endpoints extracted as accent points, Start and End."></a></p>

<p align="center"><a href="images/diagrams/node-explode-segment.png"><img src="images/diagrams/node-explode-segment.png" width="334" alt="Explode Segment node diagram"></a></p>

**Category:** [Data](nodes-data) | **Add menu:** Data > Explode Segment

> [!NOTE]
> **The input is a wildcard.** Its socket is typed `any` (grey), not segment/curve (green). Every Explode node takes `any` geometry and pulls out the parts its name implies - a consequence of a node's output sockets being fixed when it's defined. So you can feed in mixed geometry and get just the segments' endpoints back. *(Whether Explode Segment should instead reject non-segment input is under review - [#162](https://github.com/blossommerz/locus-hub/issues/162).)*

## Inputs

- **Segment** (any): the segment to break apart.

## Outputs

- **Start** (point): the segment's first endpoint.
- **End** (point): the segment's other endpoint.

## What it is for

Hands back a segment's two endpoints, so the graph can build from where a line already is rather than from typed coordinates: a circle centered on one end, a midpoint between two segments' ends, a measurement taken across them.

Start and End come out as matching lists, one entry per segment, so a whole set explodes at once.


< Previous: [Data](nodes-data) | Next: [Explode Line](node-explode-line) >
