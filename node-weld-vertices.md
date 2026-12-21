<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Weld Vertices

< Previous: [Dedupe Curves](node-dedupe-curves) | Next: [Weld Seams](node-weld-seams) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-weld-vertices.png" width="60" alt="Weld Vertices node icon">&nbsp;&nbsp;&nbsp;Weld Vertices (node)</h1>

*Merge coincident vertices within a contour and drop the zero-length edges they leave.*

<p align="center"><a href="images/diagrams/node-weld-vertices-effect.png"><img src="images/diagrams/node-weld-vertices-effect.png" width="620" alt="A corner where two coincident vertices sit a hair apart, joined by a zero-length edge; a Weld arrow points right to the same corner as a single clean vertex."></a></p>

<p align="center"><a href="images/diagrams/node-weld-vertices.png"><img src="images/diagrams/node-weld-vertices.png" width="334" alt="Weld Vertices node diagram"></a></p>

**Category:** [Data](nodes-data) | **Add menu:** Data > Weld Vertices

## Inputs

- **Geometry** (any): the geometry to clean.
- **Tolerance** (number, editable: default 0.02) - how close two vertices must be, in millimeters, to be merged into one.

## Outputs

- **Geometry** (any): the same geometry with each contour's coincident vertices merged and the zero-length edges between them removed.

## What Weld Vertices is for

This is the targeted fix for a contour carrying **duplicate points stacked on top of each other** - the defect that makes [Fillet](node-fillet), [Chamfer](node-chamfer), or a boolean fail at a corner. It walks each contour, merges any two vertices closer together than **Tolerance**, and drops the zero-length edges that merge leaves behind.

It's the vertex-merge pass on its own. For a broader clean-up - spikes, slivers, and sub-minimum-area contours as well - reach for [Cleanup](node-cleanup), which folds this in as one of its passes. Use [Vertices](node-vertices) first if you want to *see* the duplicates before welding them.

< Previous: [Dedupe Curves](node-dedupe-curves) | Next: [Weld Seams](node-weld-seams) >

## Related

- [Cleanup](node-cleanup): the full artifact sweep; Weld Vertices is its vertex-merge pass alone
- [Dedupe](node-dedupe): remove whole duplicate *shapes*, not duplicate vertices
- [Fillet](node-fillet): the operation that most often needs a weld first
- [Vertices](node-vertices): inspect a contour for the duplicates to weld
