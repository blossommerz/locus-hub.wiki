<!-- breadcrumb -->
[Home](Home) › [Transform](nodes-transform) › Rotate

‹ Previous: [Translate XY](node-translate-xy) | Next: [Scale](node-scale) ›

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-rotate.png" width="60" alt="Rotate node icon">&nbsp;&nbsp;&nbsp;Rotate (node)</h1>

*N rotated copies of geometry about a centre point; or wire a value Field into Angle to rotate each item in place by the image (a flow/orientation field).*

<p align="center"><img src="images/diagrams/node-rotate-effect.png" width="420" alt="An L-shape at 9 o'clock rotated clockwise about a center through 90-degree steps."></p>

<p align="center"><img src="images/diagrams/node-rotate.png" width="334" alt="Rotate node diagram"></p>

**Category:** [Transform](nodes-transform) · **Add menu:** Transform ▸ Rotate


## Inputs

- **Geometry** (any)
- **Center** (point)
- **Angle°** (any)
- **Repeat** (number)
- **Add OG** (on/off)

## Outputs

- **Geometry** (any)

## The Angle° input — number vs field

**Angle°** is typed *any*, and the whole node changes behaviour with it:

- **A number** — the rotational array: **Repeat** copies of the geometry, each turned a further Angle° about the **Center** point (**Add OG** keeps the original alongside them).
- **A value field** — each item is instead rotated **in place**, about its own centroid, by the field's value there. **Repeat**, **Center**, and **Add OG** are ignored — this is a flow/orientation field off an image. (A rotationally symmetric item like a circle shows no change.)
