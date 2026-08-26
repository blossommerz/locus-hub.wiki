<!-- breadcrumb -->
[Home](Home) › [Display](nodes-display) › Preview

‹ Previous: [Style](node-style) | Next: [Realize](node-realize) ›

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-preview.png" width="60" alt="Preview node icon">&nbsp;&nbsp;&nbsp;Preview (node)</h1>

*Show a live ghost of the input in the Modeling window without realizing it (passes through).*

<p align="center"><a href="images/diagrams/node-preview.png"><img src="images/diagrams/node-preview.png" width="334" alt="Preview node diagram"></a></p>

**Category:** [Display](nodes-display) · **Add menu:** Display ▸ Preview


## Inputs

- **Geometry** (any) — the shape to show as a ghost.
- **Visible** (on/off) — enables the ghost; off draws nothing (the input still passes through).
- **Numbers** (on/off) — shows the per-item number badges.

To tint the ghost, style the geometry *before* it reaches Preview with a [Style](node-style) node — Preview itself no longer carries Fill / Stroke inputs.

## Outputs

- **Geometry** (any) — the input passed straight through.
