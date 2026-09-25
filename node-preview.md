<!-- breadcrumb -->
[Home](Home) > [Display](nodes-display) > Preview

< Previous: [Style](node-style) | Next: [Realize](node-realize) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-preview.png" width="60" alt="Preview node icon">&nbsp;&nbsp;&nbsp;Preview (node)</h1>

*Show a live ghost of the input in the Modeling window without realizing it (passes through).*

<p align="center"><a href="images/diagrams/node-preview.png"><img src="images/diagrams/node-preview.png" width="334" alt="Preview node diagram"></a></p>

**Category:** [Display](nodes-display) | **Add menu:** Display > Preview


## Inputs

- **Geometry** (any): the shape to show as a ghost.
- **Visible** (on/off): enables the ghost; off draws nothing (the input still passes through).
- **Numbers** (on/off): shows the per-item number badges.

To tint the ghost, style the geometry *before* it reaches Preview with a [Style](node-style) node - Preview itself no longer carries Fill / Stroke inputs.

Preview is the one ghost that shows a style. A selected node's own ghost and an [Inspect](node-data-box) highlight keep their usual colors whatever style the geometry carries - they are there to say *which* geometry, while Preview shows what [Realize](node-realize) will produce. A styled stroke width is in mm, so the ghost draws at the same on-screen width the realized line would have at the current zoom, with the same minimum legible width; a width of 0 draws no stroke.

## Outputs

- **Geometry** (any): the input passed straight through.

## What it is for

Lets you see what you are working on without creating real geometry in the Modeling window. Select a node and its output lights up, but only while it is selected; wire it to Preview and it stays visible while you work.

Preview is the end of a branch: it takes geometry and shows it, and nothing carries on past it. What it draws is a ghost, so you can see it but cannot click, select or build on it. To make real geometry, use a [Realize](node-realize) node.


< Previous: [Style](node-style) | Next: [Realize](node-realize) >
