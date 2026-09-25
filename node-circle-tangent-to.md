<!-- breadcrumb -->
[Home](Home) > [Primitives](nodes-primitives) > Circle Tangent to...

< Previous: [Circle: Apollonius](node-circle-tangent) | Next: [Circle: 3 Points](node-circle-3-points) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-circle-tangent-to.png" width="60" alt="Circle Tangent to... node icon">&nbsp;&nbsp;&nbsp;Circle Tangent to... (node)</h1>

*A circle at a center, sized to touch another object: a circle, arc, segment, ray or line.*

<p align="center"><a href="images/diagrams/node-circle-tangent-to.png"><img src="images/diagrams/node-circle-tangent-to.png" width="334" alt="Circle Tangent to... node diagram"></a></p>

**Category:** [Primitives](nodes-primitives) | **Add menu:** Primitives > Circle Tangent to...

The node twin of the modeling tool of the same name. **Center** fixes where the circle sits and **Target** fixes what it has to touch; the radius is whatever makes that true. Because the node exists, [Convert to Nodes](convert-to-nodes) can rebuild a tangent circle you drew by hand instead of reporting it unconvertible.

## Inputs

- **Center** (point): where the circle is centered.
- **Target** (any): the object to touch - a circle, an arc, a segment, a ray or a line.
- **Far** (on/off): which of the two answers to take when the target is round. Off by default.

## Outputs

- **Geometry** (region): the tangent circle.

## Near and far

A round target has two answers from the same center. **Far** off takes the **near** one, the circle that stops where the target begins. **Far** on takes the one that runs past the target, so the target is enclosed by the new circle or sits inside it.

A straight target has only one answer, the perpendicular distance to the line it lies on, and **Far** is ignored. A segment and a ray are read as the whole line they sit on.

## What comes back empty

The node returns nothing rather than a wrong circle when the answer does not exist: a center lying on a straight target, a center on a target circle's own center, a zero-radius target, or a zero-length one.

< Previous: [Circle: Apollonius](node-circle-tangent) | Next: [Circle: 3 Points](node-circle-3-points) >

## Related

- **In the modeling view:** [Circle Tangent to...](draw-circle-tangent-to) draws the same circle by clicking a center and a target.
- [Circle: Apollonius](node-circle-tangent) - the circle touching three things at once, where the center is found rather than given.
- [Circle: Center Radius](node-circle-center-radius) - when you already know the radius.
