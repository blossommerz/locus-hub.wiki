<!-- breadcrumb -->
[Home](Home) > [Construct](nodes-construct) > Parallel

< Previous: [Perpendicular](node-perpendicular) | Next: [Perpendicular Bisector](node-perpendicular-bisector) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-parallel.png" width="60" alt="Parallel node icon">&nbsp;&nbsp;&nbsp;Parallel (node)</h1>

*An infinite line through a point, parallel to a line's direction.*

<p align="center"><a href="images/diagrams/node-parallel-effect.png"><img src="images/diagrams/node-parallel-effect.png" width="480" alt="A reference line (direction only) and a Through point; the node draws an infinite line through the point in the same direction, marked parallel with matching chevrons."></a></p>

<p align="center"><a href="images/diagrams/node-parallel.png"><img src="images/diagrams/node-parallel.png" width="334" alt="Parallel node diagram"></a></p>

**Category:** [Construct](nodes-construct) | **Add menu:** Construct > Parallel


## Inputs

_Inputs grow as you wire them in - this node adds sockets as you connect._

## Outputs

- **Line** (curve): the parallel line.

## The Line input

**Line** takes only its *direction* from the first **segment, line, or ray** in the geometry you wire in. The node emits a line along that same direction through each **Through** point. The input line's position doesn't matter - just its direction.

< Previous: [Perpendicular](node-perpendicular) | Next: [Perpendicular Bisector](node-perpendicular-bisector) >

## Related

- **In the modeling view:** [Line: Parallel](construct-parallel) - construct the same parallel directly on the canvas.
