<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Explode Arc

< Previous: [Explode Ray](node-explode-ray) | Next: [Explode Circle](node-explode-circle) >

# Node Library

<!-- /breadcrumb -->

<h1>Explode Arc (node)</h1>
<!-- icon pending: images/icons/node-explode-arc.png - Blossom to design + upload -->

*An arc's center, endpoints, and radius.*

<p align="center"><a href="images/diagrams/node-explode-arc-effect.png"><img src="images/diagrams/node-explode-arc-effect.png" width="440" alt="An arc with its Center, Start and End extracted as accent points and a dashed Radius spoke."></a></p>

<p align="center"><a href="images/diagrams/node-explode-arc.png"><img src="images/diagrams/node-explode-arc.png" width="334" alt="Explode Arc node diagram"></a></p>

**Category:** [Data](nodes-data) | **Add menu:** Data > Explode Arc

> [!NOTE]
> The input socket is typed `any` (grey wildcard), not arc-specific - see [Explode Segment](node-explode-segment) for why the whole Explode family works this way.


## Inputs

- **Arc** (any): the arc to break into its parts.

## Outputs

- **Center** (point): the arc's center point.
- **Start** (point): the point where the arc begins.
- **End** (point): the point where the arc ends.
- **Radius** (number): the arc's radius, in **mm**.

< Previous: [Explode Ray](node-explode-ray) | Next: [Explode Circle](node-explode-circle) >
