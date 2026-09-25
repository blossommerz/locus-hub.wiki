<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Explode Ray

< Previous: [Explode Line](node-explode-line) | Next: [Explode Arc](node-explode-arc) >

# Node Library

<!-- /breadcrumb -->

> [!IMPORTANT]
> **Retired.** This node is no longer in the menus. Use **[Explode](node-explode)**, which answers for every shape and takes a group apart a layer at a time. Documents built with this node still open and still work.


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

## What it is for

Hands back the two points a ray was built from, so the graph can reuse its direction: draw a segment along the same line, build a parallel, or measure the angle it leaves at.

Both come out as matching lists, one entry per ray, so a fan of rays explodes at once.


< Previous: [Explode Line](node-explode-line) | Next: [Explode Arc](node-explode-arc) >
