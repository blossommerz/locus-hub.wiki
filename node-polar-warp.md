<!-- breadcrumb -->
[Home](Home) › [Transform](nodes-transform) › Polar Warp

‹ Previous: [RotateMirrorVariant](node-rotatemirrorvariant) | Next: [Image & Fields](nodes-image-fields) ›

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-polar-warp.png" width="60" alt="Polar Warp node icon">&nbsp;&nbsp;&nbsp;Polar Warp (node)</h1>

*Wrap a geometry's bounding-box domain onto an annulus (inner/outer radius); its X becomes angle (edges meet on +Y), its Y becomes radius.*

<p align="center"><img src="images/diagrams/node-polar-warp-effect.png" width="500" alt="Polar Warp effect: a flat grid of L-shapes bent into a ring around a Center, between Inner and Outer Radius, the L's fanning and curving as they warp."></p>

<p align="center"><img src="images/diagrams/node-polar-warp.png" width="334" alt="Polar Warp node diagram"></p>

Endpoints move, lines stay straight. Power eases the radial spacing; wire a Graph Mapper into Radial to shape it by hand

**Category:** [Transform](nodes-transform) · **Add menu:** Transform ▸ Polar Warp


## Inputs

- **Geometry** (any)
- **Center** (point)
- **Inner Radius** (number)
- **Outer Radius** (number)
- **Power** (number)
- **Start Angle°** (number)
- **Turns** (number)
- **Repeat** (number)
- **Clockwise** (on/off)
- **Weld Seams** (on/off)
- **Weld Tol** (number)
- **Radial** (any)

## Outputs

- **Geometry** (any)
