<!-- breadcrumb -->
[Home](Home) > [Primitives](nodes-primitives) > Ellipse

< Previous: [Arc](node-arc) | Next: [Elliptical Arc](node-elliptical-arc) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-ellipse.png" width="60" alt="Ellipse node icon">&nbsp;&nbsp;&nbsp;Ellipse (node)</h1>

*A filled ellipse from a centre and two axis points.*

<p align="center"><a href="images/diagrams/node-ellipse-effect.png"><img src="images/diagrams/node-ellipse-effect.png" width="420" alt="An ellipse from Center, Major-axis and Minor-axis points; accent, with dashed axes."></a></p>

<p align="center"><a href="images/diagrams/node-ellipse.png"><img src="images/diagrams/node-ellipse.png" width="334" alt="Ellipse node diagram"></a></p>

**Category:** [Primitives](nodes-primitives) | **Add menu:** Primitives > Ellipse

A centre plus a point on the long axis and a point on the short axis define the ellipse - the two axis points give its two radii, and the direction of the major-axis point sets the tilt, so an ellipse can lean at any angle. It pairs the three point lists index-for-index, one ellipse per triple. For an open piece of an ellipse rather than the whole closed shape, use [Elliptical Arc](node-elliptical-arc).

## Inputs

- **Center** (point): the centre of the ellipse.
- **Major Axis** (point): a point on the long axis; its distance from the centre is the major radius, and its direction sets the tilt.
- **Minor Axis** (point): a point on the short axis; its distance from the centre is the minor radius.

## Outputs

- **Geometry** (region): one ellipse per triple of points.

< Previous: [Arc](node-arc) | Next: [Elliptical Arc](node-elliptical-arc) >

## Related

- **In the modeling view:** [Ellipse](draw-ellipse) - draw the same ellipse directly on the canvas.
