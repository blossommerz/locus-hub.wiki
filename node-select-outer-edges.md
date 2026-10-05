<!-- breadcrumb -->
[Home](Home) > [Construct](nodes-construct) > Select Outer Edges

< Previous: [Control Points](node-control-points) | Next: [Transform](nodes-transform) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-select-outer-edges.png" width="60" alt="Select Outer Edges node icon">&nbsp;&nbsp;&nbsp;Select Outer Edges (node)</h1>

*The perimeter of the input: every edge with only one neighbor (interior/shared edges have two).*

<p align="center"><a href="images/diagrams/node-select-outer-edges-effect.png"><img src="images/diagrams/node-select-outer-edges-effect.png" width="420" alt="A rectangle split into four cells, each filled pale region orange with the shared interior edges in region orange; the outer perimeter edges, which are what the node hands back, are curve green."></a></p>

<p align="center"><a href="images/diagrams/node-select-outer-edges.png"><img src="images/diagrams/node-select-outer-edges.png" width="334" alt="Select Outer Edges node diagram"></a></p>

Outputs the boundary edges; feed into Mark as Seam.

**Category:** [Construct](nodes-construct) | **Add menu:** Construct > Select Outer Edges


## Inputs

- **Geometry** (any): the tiled input to find the perimeter of.

## Outputs

- **Edges** (curve): the boundary edges, each with only one neighbor.

## What it is for

Finds the outside of a shape or tile. An edge shared between two neighbors has a partner; an edge on the perimeter does not, and those are the ones this picks out.

It comes before tiling, not after. Select a tile's outer edges, mark them as seams, then tile it however you like: where two copies meet, seam lands on seam, and [Weld](weld-seams) can dissolve the doubled line. Mark the edges first and the boundaries disappear cleanly once the copies are in place.


< Previous: [Control Points](node-control-points) | Next: [Transform](nodes-transform) >
