<!-- breadcrumb -->
[Home](Home) › [Display](nodes-display) › Style

‹ Previous: [Display](nodes-display) | Next: [Preview](node-preview) ›

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-style.png" width="60" alt="Style node icon">&nbsp;&nbsp;&nbsp;Style (node)</h1>

*Stamp Fill / Stroke / Stroke width onto geometry; it rides along through transforms and materializes with the shape in the model (Stroke width 0 = no stroke).*

<p align="center"><a href="images/diagrams/node-style-effect.png"><img src="images/diagrams/node-style-effect.png" width="560" alt="Style effect: a plain white-filled polygon becomes a gold-filled, terracotta-outlined shape, with the Fill, Stroke, and Stroke W inputs called out on the styled result."></a></p>

<p align="center"><a href="images/diagrams/node-style.png"><img src="images/diagrams/node-style.png" width="334" alt="Style node diagram"></a></p>

**Category:** [Display](nodes-display) · **Add menu:** Display ▸ Style


## Inputs

- **Geometry** (any) — the shape to stamp the style onto.
- **Fill** (colour) — tints the region's interior. A colour with less than full opacity (its Alpha in the [Color](node-color) node's picker) renders translucent.
- **Stroke** (colour) — colours the outline or open curve. Same alpha behaviour as Fill: a translucent stroke colour renders translucent.
- **Stroke W** (number) — the stroke width in mm; 0 = no stroke.
- **Dash** (number) — the dash length in mm; 0 leaves it undashed.
- **Gap** (number) — the gap length in mm between dashes.

## Outputs

- **Geometry** (any) — the same geometry with the style attached.
