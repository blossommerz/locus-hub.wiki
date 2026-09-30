<!-- breadcrumb -->
[Home](Home) > [Transform](nodes-transform) > Move

< Previous: [Transform](nodes-transform) | Next: [Reverse Direction](node-reverse-direction) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-move.png" width="60" alt="Move node icon">&nbsp;&nbsp;&nbsp;Move (node)</h1>

*Copy geometry stepped along a from->to vector (n copies); the geometry-vector twin of Translate XY.*

<p align="center"><a href="images/diagrams/node-move-effect.png"><img src="images/diagrams/node-move-effect.png" width="520" alt="Move effect: an L-shape stepped along a From-to-To vector into repeated copies, the original in neutral ink and the moved copies in accent."></a></p>

<p align="center"><a href="images/diagrams/node-move.png"><img src="images/diagrams/node-move.png" width="334" alt="Move node diagram"></a></p>

**Category:** [Transform](nodes-transform) | **Add menu:** Transform > Move


## Inputs

- **Geometry** (any): the shape to step into copies.
- **From** (point): the start of the step vector.
- **To** (point): the end of the step vector; the step is To - From.
- **Vector** (any): the step given as one object instead of two points. Wire a **segment** in and its own start-to-end is the displacement, so where the segment sits is irrelevant and only its direction and length count.
- **Count** (number): how many copies to make; copy k is offset by k x the step.
- **Add OG** (on/off): also keep the original alongside the copies.

## A segment is a displacement

Two points say where the step starts and ends. A **segment** says the same thing in one
object, with its base and tip built in, so you can build the step geometrically and wire
it straight in. [Reverse Direction](node-reverse-direction) then turns a segment around,
and the move goes the other way with no wires to swap.

## Outputs

- **Geometry** (any): the copies as a list, each its own group.

## What it is for

Steps geometry along a vector, making a row of copies rather than shifting one thing. From and To set the direction and the distance of a single step; Count says how many steps to take.

Two points define the vector, so the step can be measured off geometry you already drew instead of typed. [Translate XY](node-translate-xy) is the same idea with numbers instead of points. Add OG keeps the original alongside the copies.


< Previous: [Transform](nodes-transform) | Next: [Reverse Direction](node-reverse-direction) >

## Related

- **In the modeling view:** [Move](transform-move) - apply the same move directly on the canvas.
