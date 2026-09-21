<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Explode Ray

< Previous: [Explode Line](node-explode-line) | Next: [Explode Arc](node-explode-arc) >

# Node Library

<!-- /breadcrumb -->

<h1>Explode Ray (node)</h1>
<!-- icon pending: images/icons/node-explode-ray.png - Blossom to design + upload -->

*A ray's origin and a point along it (Origin, Through).*

<p align="center"><a href="images/diagrams/node-explode-ray-effect.png"><img src="images/diagrams/node-explode-ray-effect.png" width="460" alt="A ray with its Origin and Through points extracted as accent points."></a></p>

<p align="center"><a href="images/diagrams/node-explode-ray.png"><img src="images/diagrams/node-explode-ray.png" width="334" alt="Explode Ray node diagram"></a></p>

**Category:** [Data](nodes-data) | **Add menu:** Data > Explode Ray


A ray remembers the real second point it was drawn through, so Explode Ray returns that actual point - not a synthetic step one unit out along the ray's direction.

> [!NOTE]
> The input socket is typed `any` (grey wildcard), not ray-specific - see [Explode Segment](node-explode-segment) for why the whole Explode family works this way.

## Inputs

- **Ray** (any): the ray to break apart.

## Outputs

- **Origin** (point): the ray's start point.
- **Through** (point): a point along the ray's direction.

< Previous: [Explode Line](node-explode-line) | Next: [Explode Arc](node-explode-arc) >
