<!-- breadcrumb -->
[Home](Home) › [Construct](nodes-construct) › Tangent

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-tangent.png" width="60" alt="Tangent node icon">&nbsp;&nbsp;&nbsp;Tangent (node)</h1>

*The tangent line from a point to a circle; the Side toggle picks which of the two.*

<p align="center"><img src="images/diagrams/node-tangent.png" width="334" alt="Tangent node diagram"></p>

**Category:** [Construct](nodes-construct) · **Add menu:** Construct ▸ Tangent


## Inputs

- **From** (point)
- **Circle** (region)
- **Side** (on/off)

## Outputs

- **Tangent** (curve)

## The Circle input

**Circle** reads the first **circle or arc** it finds in the geometry you wire in — a full circle or any arc contributes its centre and radius. A **From** point that sits inside or on that circle has no tangent and is skipped.
