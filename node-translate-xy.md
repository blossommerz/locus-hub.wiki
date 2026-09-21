<!-- breadcrumb -->
[Home](Home) > [Transform](nodes-transform) > Translate XY

< Previous: [Move](node-move) | Next: [Rotate](node-rotate) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-translate-xy.png" width="60" alt="Translate XY node icon">&nbsp;&nbsp;&nbsp;Translate XY (node)</h1>

*Copy geometry stepped by a typed X/Y offset (n copies), each a distinct group; the numeric twin of Move.*

<p align="center"><a href="images/diagrams/node-translate-xy-effect.png"><img src="images/diagrams/node-translate-xy-effect.png" width="520" alt="Translate XY effect: an L-shape stepped by a numeric X then Y offset into repeated copies, the offset shown as a right-angle dimension off the lower-right corner."></a></p>

<p align="center"><a href="images/diagrams/node-translate-xy.png"><img src="images/diagrams/node-translate-xy.png" width="334" alt="Translate XY node diagram"></a></p>

**Category:** [Transform](nodes-transform) | **Add menu:** Transform > Translate XY


## Inputs

- **Geometry** (any): the shape(s) to step into copies.
- **X** (number): the horizontal offset between successive copies, in **mm**.
- **Y** (number): the vertical offset between successive copies, in **mm**.
- **Count** (number): how many copies to make; copy k lands at k x (X, Y).
- **Add OG** (on/off): also keep the original in place alongside the copies.

## Outputs

- **Geometry** (any): the copies as a list, each a distinct group.

< Previous: [Move](node-move) | Next: [Rotate](node-rotate) >
