<!-- breadcrumb -->
[Home](Home) > [Image & Fields](nodes-image-fields) > Graph Mapper

< Previous: [Image Sample](node-image-sample) | Next: [Blur](node-blur) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-graph-mapper.png" width="60" alt="Graph Mapper node icon">&nbsp;&nbsp;&nbsp;Graph Mapper (node)</h1>

*Remap a value (or a field) through an editable Photoshop-Curves-style curve; drag points on the node, scale into Out Min/Max.*

<p align="center"><a href="images/diagrams/node-graph-mapper-effect.png"><img src="images/diagrams/node-graph-mapper-effect.png" width="360" alt="A remapping curve in a graph box: the in axis runs 0 to 1, the out axis from Out Min to Out Max, with draggable control points on an S-curve."></a></p>

<p align="center"><a href="images/diagrams/node-graph-mapper.png"><img src="images/diagrams/node-graph-mapper.png" width="334" alt="Graph Mapper node diagram"></a></p>

**Category:** [Image & Fields](nodes-image-fields) | **Add menu:** Image & Fields > Graph Mapper


## Inputs

- **In** (any): the number or field to remap through the curve.
- **Out Min** (number): the low end of the output range.
- **Out Max** (number): the high end of the output range.
- **Preview** (on/off): toggles the in-place curve preview.

## Outputs

- **Out** (any): the remapped value or field.
- **Preview** (any): for fields, a field with the curve applied; if the input had no image preview (e.g. Noise Field, Random's Per-Point field), the output carries a synthetic LUT marked `lutOnly: true` so downstream nodes like Polar Warp can use the curve without inventing a fake sampling window.

## LUT-only output

When the input is a field without a real image preview (e.g. a Noise Field, which previews only through a sampling window), the Graph Mapper still carries the curve as a 256-entry LUT. This LUT is marked `lutOnly: true` in the output field's preview, meaning it exists only to carry the curve value and is not treated as a real image window. Downstream nodes like [Polar Warp](node-polar-warp) can read the LUT and apply the curve, while nodes that derive sampling windows from `ll`/`lr`/`naturalW`/`naturalH` are unaffected by the `lutOnly` flag, so no fake window is invented.

## The In input - a value or a field

**In** is typed *any*:

- **A single number**: remapped through the curve and returned as one number (scaled into Out Min / Out Max).
- **A value field**: the curve is composed into the field, so a whole image-driven field comes out remapped, ready for a field-aware input like a Circle's Radius or Rotate's Angle.
- **A list of numbers**: remapped **item for item**, the way Math and
  [Normalize](node-normalize) read a list, so the result still pairs index for
  index with whatever the values came from.

< Previous: [Image Sample](node-image-sample) | Next: [Blur](node-blur) >

## Related

- [Image Sample](node-image-sample): the image field this remaps | [Random](node-random) - another value-field source.
- [Field-aware nodes](field-nodes): which inputs can read a field | [The halftone pipeline](pipeline)
