<!-- breadcrumb -->
[Home](Home) > [Combine](nodes-combine) > Intersection Points

< Previous: [Split Curves](node-split-curves) | Next: [Weave](node-weave) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-intersection-points.png" width="60" alt="Intersection Points node icon">&nbsp;&nbsp;&nbsp;Intersection Points (node)</h1>

*A point wherever the boundaries of the two inputs cross (lines, circles, arcs, regions).*

<p align="center"><a href="images/diagrams/node-intersection-points-effect.png"><img src="images/diagrams/node-intersection-points-effect.png" width="440" alt="Two overlapping circles with point blue dots at the two points where their boundaries cross, labeled intersection points - the node outputs the crossing points, not the shared area"></a></p>

<p align="center"><a href="images/diagrams/node-intersection-points.png"><img src="images/diagrams/node-intersection-points.png" width="334" alt="Intersection Points node diagram"></a></p>

Distinct from the boolean Intersect (which keeps the shared area).

**Category:** [Combine](nodes-combine) | **Add menu:** Combine > Intersection Points

## Inputs

- **A** (any): the first shape.
- **B** (any): the second shape.

## Outputs

- **Points** (point): the points where the two shapes cross.

## What it is for

Gives you a point wherever two shapes' boundaries cross. Not the shared area, which is what [Intersect](node-intersect) makes, but the crossings themselves, as points you can build on.

It reads boundaries, so it works on lines, circles, arcs and regions alike, and a region contributes its outline rather than its fill. The output is a list, since two shapes usually cross in more than one place.

**Drawn extent only.** Every curve of A is solved against every curve of B and a hit is kept only where both are actually drawn. Nothing is extended: two segments that miss each other produce no point here, and an arc answers only along its own sweep.

That is where this node and the modeling window part company. [Points: Intersection](construct-intersection-point) on the canvas reads a segment or a ray as the whole line it lies on, so it will name a crossing out beyond the ends. The node will not. If you want that crossing in the node graph, extend the geometry yourself.


< Previous: [Split Curves](node-split-curves) | Next: [Weave](node-weave) >

## A touch counts, and a shared stretch does not

- **A line exactly tangent to a curve reports the single touch it has.** It used
  to report no intersection at all.
- **Two curves that share a stretch report no crossing**, which is the right
  answer. They used to report thousands.

## Related

- **In the modeling view:** [Points: Intersection](construct-intersection-point) - the same crossings on the canvas, except that it extends segments and rays to their carrier lines and this node does not.
