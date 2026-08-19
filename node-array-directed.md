<!-- breadcrumb -->
[Home](Home) › [Transform](nodes-transform) › Array: Directed

‹ Previous: [Array](node-array) | Next: [Place](node-place) ›

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-array-directed.png" width="60" alt="Array: Directed node icon">&nbsp;&nbsp;&nbsp;Array: Directed (node)</h1>

*Lattice array along two basis vectors; Vector 1/2 as a segment (a→b) or a point tip + Base point (tip − base); for sheared / oblique / hex lattices; Upright (0/1/2) keeps it from leaning.*

<p align="center"><img src="images/diagrams/node-array-directed-effect.png" width="540" alt="Array: Directed effect: an L-shape tiled along two direction vectors (Vector 1 and Vector 2) into a sheared grid."></p>

<p align="center"><img src="images/diagrams/node-array-directed.png" width="334" alt="Array: Directed node diagram"></p>

**Category:** [Transform](nodes-transform) · **Add menu:** Transform ▸ Array: Directed


## Inputs

- **Geometry** (any)
- **Count X** (number)
- **Count Y** (number)
- **Upright** (number)
- **Vector 1** (any)
- **Vector 2** (any)
- **Base** (point)
- **Weld** (on/off)
- **Weld Tol** (number)

## Outputs

- **Geometry** (any)

## Vector 1 & Vector 2 — a segment, or a point + Base

Each basis vector is typed *any* and can be given two geometry-native ways:

- **A segment** — its a→b displacement is the vector (direction and length built in).
- **A point, paired with the node's Base point** — the vector is *tip − base*. A point on its own is a *location*, not a vector, so without a Base point it produces nothing (there is no from-origin guess).
