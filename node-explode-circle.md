<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Explode Circle

< Previous: [Explode Arc](node-explode-arc) | Next: [Explode Rectangle / Polygon](node-explode-polygon) >

# Node Library

<!-- /breadcrumb -->

> [!IMPORTANT]
> **Retired.** This node is no longer in the menus. Use **[Explode](node-explode)**, which answers for every shape and takes a group apart a layer at a time. Documents built with this node still open and still work.


<h1>Explode Circle (node)</h1>
<!-- icon pending: images/icons/node-explode-circle.png - Blossom to design + upload -->

*A circle's center and radius.*

<p align="center"><a href="images/diagrams/node-explode-circle-effect.png"><img src="images/diagrams/node-explode-circle-effect.png" width="380" alt="A circle with its Center extracted as an accent point and a dashed Radius spoke."></a></p>

<p align="center"><a href="images/diagrams/node-explode-circle.png"><img src="images/diagrams/node-explode-circle.png" width="334" alt="Explode Circle node diagram"></a></p>

**Category:** [Data](nodes-data) | **Add menu:** Data > Explode Circle

> [!NOTE]
> The input socket is typed `any` (grey wildcard), not circle-specific - see [Explode Segment](node-explode-segment) for why the whole Explode family works this way.


## Inputs

- **Circle** (any): the circle to break apart.

## Outputs

- **Center** (point): the circle's center point.
- **Radius** (number): the circle's radius, in **mm**.

## What it is for

Pulls a circle apart into its center point and its radius, the two things anything else needs to be built concentric with it or sized from it.

Two things to watch. It matches any arc, so an open arc will explode here as though it were a circle. And with several wired in, Center comes out as a list but Radius is only the first one's.


< Previous: [Explode Arc](node-explode-arc) | Next: [Explode Rectangle / Polygon](node-explode-polygon) >
