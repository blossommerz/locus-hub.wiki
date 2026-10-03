<!-- breadcrumb -->
[Home](Home) > [Construct](nodes-construct) > Perpendicular

< Previous: [Construct](nodes-construct) | Next: [Parallel](node-parallel) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-perpendicular.png" width="60" alt="Perpendicular node icon">&nbsp;&nbsp;&nbsp;Perpendicular (node)</h1>

*An infinite line through a point, perpendicular to a line's direction.*

<p align="center"><a href="images/diagrams/node-perpendicular-effect.png"><img src="images/diagrams/node-perpendicular-effect.png" width="440" alt="A reference line and a Through point; the node draws an infinite line through the point at 90 degrees to the line's direction, with a right-angle mark where the two lines cross."></a></p>

<p align="center"><a href="images/diagrams/node-perpendicular.png"><img src="images/diagrams/node-perpendicular.png" width="334" alt="Perpendicular node diagram"></a></p>

**Category:** [Construct](nodes-construct) | **Add menu:** Construct > Perpendicular


## Inputs

_Inputs grow as you wire them in - this node adds sockets as you connect._

## Outputs

- **Line** (curve): the perpendicular line.

## The Line input

**Line** takes only its *direction* from the first **segment, line, or ray** in the geometry you wire in. The node emits a line at 90 degrees to that direction through each **Through** point. The input line's position doesn't matter - just its direction.

< Previous: [Construct](nodes-construct) | Next: [Parallel](node-parallel) >

## Related

- **In the modeling view:** [Line: Perpendicular Through Point](construct-perpendicular) - construct the same perpendicular directly on the canvas.
