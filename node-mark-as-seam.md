<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Mark as Seam

< Previous: [Select Outer Edges](node-select-outer-edges) | Next: [Display](nodes-display) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-mark-as-seam.png" width="60" alt="Mark as Seam node icon">&nbsp;&nbsp;&nbsp;Mark as Seam (node)</h1>

*Flag the given edges (e.g. from Select Outer Edges) as seams so Weld can dissolve tile/copy boundaries. Only straight lines can be seams.*

<p align="center"><a href="images/diagrams/node-mark-as-seam-effect.png"><img src="images/diagrams/node-mark-as-seam-effect.png" width="400" alt="Two adjacent tiles sharing an edge; the shared edge is flagged as a seam in green."></a></p>

<p align="center"><a href="images/diagrams/node-mark-as-seam.png"><img src="images/diagrams/node-mark-as-seam.png" width="334" alt="Mark as Seam node diagram"></a></p>

**Category:** [Data](nodes-data) | **Add menu:** Data > Mark as Seam


## Inputs

- **Geometry** (any): the geometry to tag seams on.
- **Edges** (curve): the edges (e.g. from Select Outer Edges) to mark as seams.

## Outputs

- **Geometry** (any): the geometry with matching straight edges flagged as seams.

< Previous: [Select Outer Edges](node-select-outer-edges) | Next: [Display](nodes-display) >
