<!-- breadcrumb -->
[Home](Home) > [Transform](nodes-transform) > Offset

< Previous: [Mirror](node-mirror) | Next: [Fillet](node-fillet) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-offset.png" width="60" alt="Offset node icon">&nbsp;&nbsp;&nbsp;Offset (node)</h1>

*Grow or shrink an outline by a set distance, with a choice of what happens at the corners.*

<p align="center"><a href="images/diagrams/node-offset-effect.png"><img src="images/diagrams/node-offset-effect.png" width="470" alt="Offset effect: a pentagon and its outward offset outline, with the Distance between them marked at the center of the bottom edge."></a></p>

<p align="center"><a href="images/diagrams/node-offset.png"><img src="images/diagrams/node-offset.png" width="334" alt="Offset node diagram"></a></p>

**Category:** [Transform](nodes-transform) | **Add menu:** Transform > Offset


## Inputs

- **Geometry** (any): the shape(s) to grow or shrink.
- **Distance** (any): the signed offset distance in **mm** (a number, a value field, or a **list** - one per item).
- **Corner** (pulldown): how outer corners fill: **Sharp** (miter), **Round**, **Chamfer**, or **None**. Pick it from the pulldown when unwired, or wire an integer 0-3.

## Outputs

- **Geometry** (any): the offset geometry.

## What it is for

Grows or shrinks an outline, keeping it a set distance from the original all the way round.

The distance is signed: positive moves the outline in one direction, negative moves it in the other. If it goes the wrong way, put a minus in front. Zero passes the geometry through unchanged.

Corner decides what happens where the offset outline turns: Sharp carries the edges out to a point, Round arcs across, Chamfer cuts a flat, None leaves the two edges unmet. With None, an offset that happens to bring the two edges to the same point closes up and stays a single piece rather than breaking apart there.

Sharp has a limit worth knowing: on a very tight corner the point would run away to infinity, so beyond a certain sharpness it falls back to a chamfer.

**A curved boundary stays curved.** A face the offsetter will not grow is offset a
second way that works in curves the whole way through, so an eight-curve face comes
back as 28 curves rather than as thousands of straight pieces. Corner styles still
apply to it.

**An inset no longer drops curved faces.** An empty answer used to mean two things that
could not be told apart: a region the inset genuinely consumed, and a shape the
offsetter refuses to grow. The second was read as the first, so a face silently
vanished. A region too wide to have been consumed now comes back, and one that really
was consumed still disappears, which is correct. At an inset that used to lose faces, a
56-face pattern now returns all 56.


## The Distance input - number vs field

- **A number**: one offset distance for the whole geometry.
- **A value field**: each item is offset by the field's value at its own centroid, so different places in space get different offsets (image-driven).

< Previous: [Mirror](node-mirror) | Next: [Fillet](node-fillet) >

## Related

- [Image Sample](node-image-sample) | [Graph Mapper](node-graph-mapper): value-field sources for the **Distance** input.
- [Field-aware nodes](field-nodes): which inputs can read a field | [The halftone pipeline](pipeline)
