<!-- breadcrumb -->
[Home](Home) > [Construct](nodes-construct) > Point on Ellipse

< Previous: [Point on Curve](node-point-on-curve) | Next: [Nearest Point](node-nearest-point) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-point-on-ellipse.png" width="60" alt="Point on Ellipse node icon">&nbsp;&nbsp;&nbsp;Point on Ellipse (node)</h1>

*A point on an ellipse at a parametric angle - given the ellipse's center and its two axis points.*

<p align="center"><img src="images/diagrams/node-point-on-ellipse.png" width="334" alt="Point on Ellipse node diagram"></p>

**Category:** [Construct](nodes-construct) | **Add menu:** Construct > Point on Ellipse

## Inputs

- **Center** (point): the ellipse's center.
- **Major Axis** (point): the endpoint of the major axis; it sets one radius and the ellipse's rotation.
- **Minor Axis** (point): the endpoint of the minor axis; it sets the other radius.
- **Angle** (number, editable): the parametric angle in radians.

## Outputs

- **Point** (point): the point at that angle on the ellipse. Point lists pair index-for-index.

## Why the three points instead of a curve

An ellipse isn't carried as an analytic curve the way a segment or circle is, so a point can't simply *ride* it the way [Point on Curve](node-point-on-curve) rides the others. Instead this node rebuilds the ellipse from its center and two axis points and returns the point at `Angle` - the same math the modeling view uses for a glider on an ellipse.

< Previous: [Point on Curve](node-point-on-curve) | Next: [Nearest Point](node-nearest-point) >

## Related

- **In the modeling view:** [Point: On Object](construct-point-on-object) on an ellipse or elliptical arc.
- [Ellipse](node-ellipse): build the ellipse these axis points describe.
- [Convert to Nodes](convert-to-nodes) emits this for a glider on an ellipse or elliptical arc; `Angle` comes out as an outside **Slider**.
