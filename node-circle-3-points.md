<!-- breadcrumb -->
[Home](Home) > [Primitives](nodes-primitives) > Circle: 3 Points

< Previous: [Circle Tangent to...](node-circle-tangent-to) | Next: [Arc](node-arc) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-circle-3-points.png" width="60" alt="Circle: 3 Points node icon">&nbsp;&nbsp;&nbsp;Circle: 3 Points (node)</h1>

*The circle through three points - the circumcircle.*

<p align="center"><a href="images/diagrams/node-circle-3-points-effect.png"><img src="images/diagrams/node-circle-3-points-effect.png" width="340" alt="The unique circle through three input points, drawn in accent."></a></p>

<p align="center"><a href="images/diagrams/node-circle-3-points.png"><img src="images/diagrams/node-circle-3-points.png" width="334" alt="Circle: 3 Points node diagram"></a></p>

**Category:** [Primitives](nodes-primitives) | **Add menu:** Primitives > Circle: 3 Points

Feed it three points and it finds the one circle that passes through all three - the circumcircle of the triangle they form. It pairs the three point lists index-for-index, so a triple of point lists yields one circle per index. Three points on a straight line have no circle through them, so a collinear triple produces nothing at that index.

## Inputs

- **Point 1** (point): the first point the circle passes through.
- **Point 2** (point): the second point the circle passes through.
- **Point 3** (point): the third point the circle passes through.

## Outputs

- **Geometry** (region): the circle through each triple of points.

< Previous: [Circle Tangent to...](node-circle-tangent-to) | Next: [Arc](node-arc) >

## Related

- **In the modeling view:** [Circle through 3 Points](draw-circle-3) - draw the same circle directly on the canvas.
