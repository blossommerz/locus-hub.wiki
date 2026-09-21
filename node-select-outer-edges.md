<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Select Outer Edges

< Previous: [Cleanup](node-cleanup) | Next: [Mark as Seam](node-mark-as-seam) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-select-outer-edges.png" width="60" alt="Select Outer Edges node icon">&nbsp;&nbsp;&nbsp;Select Outer Edges (node)</h1>

*The perimeter of the input: every edge with only one neighbour (interior/shared edges have two).*

<p align="center"><a href="images/diagrams/node-select-outer-edges-effect.png"><img src="images/diagrams/node-select-outer-edges-effect.png" width="420" alt="A rectangle split into four cells; the outer perimeter edges are accent, the shared interior edges greyed."></a></p>

<p align="center"><a href="images/diagrams/node-select-outer-edges.png"><img src="images/diagrams/node-select-outer-edges.png" width="334" alt="Select Outer Edges node diagram"></a></p>

Outputs the boundary edges; feed into Mark as Seam.

**Category:** [Data](nodes-data) | **Add menu:** Data > Select Outer Edges


## Inputs

- **Geometry** (any): the tiled input to find the perimeter of.

## Outputs

- **Edges** (curve): the boundary edges, each with only one neighbour.

< Previous: [Cleanup](node-cleanup) | Next: [Mark as Seam](node-mark-as-seam) >
