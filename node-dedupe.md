<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Dedupe

< Previous: [Group by Shape](node-group-by-shape) | Next: [Weld Vertices](node-weld-vertices) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-dedupe.png" width="60" alt="Dedupe node icon">&nbsp;&nbsp;&nbsp;Dedupe (node)</h1>

*Remove functionally-identical duplicate shapes (same shape, same place, within a tolerance), keeping the first; e.g.*

<p align="center"><a href="images/diagrams/node-dedupe-effect.png"><img src="images/diagrams/node-dedupe-effect.png" width="440" alt="An L-shape with a ghosted duplicate on top being removed, plus a distinct kept shape - identical copies are dropped, the first kept."></a></p>

<p align="center"><a href="images/diagrams/node-dedupe.png"><img src="images/diagrams/node-dedupe.png" width="334" alt="Dedupe node diagram"></a></p>

the coincident copies a Rotate leaves at a pattern's symmetry

**Category:** [Data](nodes-data) | **Add menu:** Data > Dedupe


## Inputs

- **Geometry** (any): the stream to drop duplicate shapes from.
- **Tolerance** (number): how close two shapes count as identical, in **mm**.

## Outputs

- **Geometry** (any): the geometry with duplicates removed.

## What counts as a duplicate

Dedupe matches **shapes**, not the pieces an outline is made of. Two copies of the same tile are caught even when a boolean has cut one of their outlines into more arcs than the other. Circles drawn from different start angles, wound the opposite way, or arriving split into two arcs all count as the same circle.

The tolerance is the only knob: how far apart two copies can sit and still count as the same one.

< Previous: [Group by Shape](node-group-by-shape) | Next: [Weld Vertices](node-weld-vertices) >
