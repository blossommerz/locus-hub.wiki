<!-- breadcrumb -->
[Home](Home) › [Transform](nodes-transform) › Mirror

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-mirror.png" width="60" alt="Mirror node icon">&nbsp;&nbsp;&nbsp;Mirror (node)</h1>

*Reflect geometry across an axis line through Axis Start → Axis End; Add OG keeps the original alongside the mirror.*

<p align="center"><img src="images/diagrams/node-mirror.png" width="334" alt="Mirror node diagram"></p>

**Category:** [Transform](nodes-transform) · **Add menu:** Transform ▸ Mirror


## Inputs

- **Geometry** (any)
- **Axis Start** (point)
- **Axis End** (point)
- **Add OG** (on/off)

## Outputs

- **Geometry** (any)

## What it does

<p align="center"><img src="images/diagrams/node-mirror-effect.png" width="520" alt="Mirror effect: an input shape reflected across the axis into its handed twin"></p>

The input geometry is reflected across the line running from **Axis Start** to **Axis End** — the mirror image is handed (left becomes right). With **Add OG** on, the original is kept alongside the reflection.
