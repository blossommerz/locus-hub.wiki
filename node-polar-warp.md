<!-- breadcrumb -->
[Home](Home) > [Transform](nodes-transform) > Polar Warp

< Previous: [RotateMirrorVariant](node-rotatemirrorvariant) | Next: [Image & Fields](nodes-image-fields) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-polar-warp.png" width="60" alt="Polar Warp node icon">&nbsp;&nbsp;&nbsp;Polar Warp (node)</h1>

*Wrap a geometry's bounding-box domain onto an annulus (inner/outer radius); its X becomes angle (edges meet on +Y), its Y becomes radius.*

<p align="center"><a href="images/diagrams/node-polar-warp-effect.png"><img src="images/diagrams/node-polar-warp-effect.png" width="500" alt="Polar Warp effect: a flat grid of L-shapes bent into a ring around a Center, between Inner and Outer Radius, the L's fanning and curving as they warp."></a></p>

<p align="center"><a href="images/diagrams/node-polar-warp.png"><img src="images/diagrams/node-polar-warp.png" width="334" alt="Polar Warp node diagram"></a></p>

Endpoints move, lines stay straight. Power eases the radial spacing.

**Category:** [Transform](nodes-transform) | **Add menu:** Transform > Polar Warp


## Inputs

- **Geometry** (any): the shape whose bounding box is the flat domain to warp.
- **Center** (point): the center the annulus is built around.
- **Inner Radius** (number): the radius at the domain's bottom edge, in **mm**.
- **Outer Radius** (number): the radius at the domain's top edge, in **mm**.
- **Power** (number): eases the radial spacing of rows.
- **Start Angle** (number): the angle where the seam is pinned.
- **Turns** (number): the angular span of one copy, in revolutions.
- **Repeat** (number): how many copies to wrap around the ring.
- **Bend Edges** (on/off): fits straight segments to arcs that follow the ring; off leaves them as straight chords.
- **Clockwise** (on/off): sweeps clockwise when on.
- **Weld Seams** (on/off): dissolves shared edges between copies.
- **Weld Tol** (number): the distance tolerance for welding seams.
- **Radial** (any): a Graph Mapper curve shaping radial spacing; it overrides **Power** when wired

## Outputs

- **Geometry** (any): the warped geometry on the annulus.

## What it is for

Bends a rectangular strip of drawing around a ring. The shape's bounding box sets what gets mapped: its left and right edges wrap round to meet each other, and its bottom and top edges land on the inner and outer radius.

That makes it the tool for turning a straight band of pattern into a ring of it, and Repeat sets how many times the band goes round.

Straight edges stay straight chords unless you turn on Bend Edges, which refits them as arcs that follow the ring. Power eases how the rows space out between the two radii.


< Previous: [RotateMirrorVariant](node-rotatemirrorvariant) | Next: [Image & Fields](nodes-image-fields) >

## Related

- [Graph Mapper](node-graph-mapper): the curve source for the Radial input
- [Field-aware nodes](field-nodes): which inputs can read a field
