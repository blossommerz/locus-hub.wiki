<!-- breadcrumb -->
[Home](Home) › [Image & Fields](nodes-image-fields) › Graph Mapper

‹ Previous: [Image Sample](node-image-sample) | Next: [Combine](nodes-combine) ›

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-graph-mapper.png" width="60" alt="Graph Mapper node icon">&nbsp;&nbsp;&nbsp;Graph Mapper (node)</h1>

*Remap a value (or a field) through an editable Photoshop-Curves-style curve; drag points on the node, scale into Out Min/Max.*

<p align="center"><img src="images/diagrams/node-graph-mapper-effect.png" width="360" alt="A remapping curve in a graph box: the in axis runs 0 to 1, the out axis from Out Min to Out Max, with draggable control points on an S-curve."></p>

<p align="center"><img src="images/diagrams/node-graph-mapper.png" width="334" alt="Graph Mapper node diagram"></p>

**Category:** [Image & Fields](nodes-image-fields) · **Add menu:** Image & Fields ▸ Graph Mapper


## Inputs

- **In** (any)
- **Out Min** (number)
- **Out Max** (number)
- **Preview** (on/off)

## Outputs

- **Out** (any)

## The In input — a value or a field

**In** is typed *any*:

- **A single number** — remapped through the curve and returned as one number (scaled into Out Min / Out Max).
- **A value field** — the curve is composed into the field, so a whole image-driven field comes out remapped, ready for a field-aware input like a Circle's Radius or Rotate's Angle°.
