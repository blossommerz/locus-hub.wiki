<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Area

< Previous: [Closest Points](node-closest-points) | Next: [Angle](node-angle) >

# Node Library

<!-- /breadcrumb -->

<!-- diagrams DONE 2026-08-20: node-area-effect.png (build_node_effects.mjs 'area') + node-area.png card (build_batch.py; spec added to diagram_specs.json). Still pending: images/icons/node-area.png (icon - Blossom to draw). -->
<h1><img src="images/icons/node-area.png" width="60" alt="Area node icon">&nbsp;&nbsp;&nbsp;Area (node)</h1>

*The total enclosed area of the input regions - holes subtracted, arcs exact. The area twin of [Length](node-length).*

<p align="center"><a href="images/diagrams/node-area-effect.png"><img src="images/diagrams/node-area-effect.png" width="440" alt="A region in region orange with a cut-out, its enclosed area read out as a number purple value in square millimeters."></a></p>

<p align="center"><a href="images/diagrams/node-area.png"><img src="images/diagrams/node-area.png" width="334" alt="Area node diagram"></a></p>

**Category:** [Data](nodes-data) | **Add menu:** Data > Area


## Inputs

- **Geometry** (any): the region geometry to measure.

## Outputs

- **Area** (number): the total enclosed area of the input regions, in **square millimeters (mm2)**. (Node geometry is always in millimeters, so an area comes out in mm2.)

## What Area measures

**Area** sums the enclosed area of every **closed** contour in the geometry, with exact handling for curves:

- **Holes subtract.** A region with cut-outs reports its true material area: inner loops wind the opposite way and are removed from the total.
- **Arcs are exact.** Arc-edged regions use real arc area, not a polygon approximation.
- **Open contours and loose points contribute nothing**: only closed regions have an area.

< Previous: [Closest Points](node-closest-points) | Next: [Angle](node-angle) >
