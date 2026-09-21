<!-- breadcrumb -->
[Home](Home) > [Transform](nodes-transform) > Rotate

< Previous: [Translate XY](node-translate-xy) | Next: [Scale](node-scale) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-rotate.png" width="60" alt="Rotate node icon">&nbsp;&nbsp;&nbsp;Rotate (node)</h1>

*N rotated copies of geometry about a centre point; or wire a value Field into Angle to rotate each item in place by the image (a flow/orientation field).*

<p align="center"><a href="images/diagrams/node-rotate-effect.png"><img src="images/diagrams/node-rotate-effect.png" width="420" alt="An L-shape at 9 o'clock rotated clockwise about a center through 90-degree steps."></a></p>

<p align="center"><a href="images/diagrams/node-rotate.png"><img src="images/diagrams/node-rotate.png" width="334" alt="Rotate node diagram"></a></p>

**Category:** [Transform](nodes-transform) | **Add menu:** Transform > Rotate


## Inputs

- **Geometry** (any): the shape to rotate.
- **Center** (point): the pivot the copies turn about.
- **Angle** (any): degrees per step (positive turns clockwise); a number for the array, a value field to spin each item in place, or a **list** (one angle per item).
- **Repeat** (number): how many rotated copies to make; copy k is turned k x Angle.
- **Add OG** (on/off): also keep the original alongside the copies.

## Outputs

- **Geometry** (any): the rotated copies as a list, each its own group.

## The Angle input - number vs field

**Angle** is typed *any*, and the whole node changes behaviour with it:

- **A number**: the rotational array: **Repeat** copies of the geometry, each turned a further Angle about the **Center** point (**Add OG** keeps the original alongside them).
- **A value field**: each item is instead rotated **in place**, about its own centroid, by the field's value there. **Repeat**, **Center**, and **Add OG** are ignored - this is a flow/orientation field off an image. (A rotationally symmetric item like a circle shows no change.)

< Previous: [Translate XY](node-translate-xy) | Next: [Scale](node-scale) >

## Related

- **In the modeling view:** [Rotate](transform-rotate) - apply the same rotation directly on the canvas.
- [RotateVariant](node-rotatevariant): turn a different member of a Collection into each rotation slot instead of one fixed shape.
- [Transform nodes](nodes-transform)
