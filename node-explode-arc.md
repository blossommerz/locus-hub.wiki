<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Explode Arc

< Previous: [Explode Ray](node-explode-ray) | Next: [Explode Circle](node-explode-circle) >

# Node Library

<!-- /breadcrumb -->

> [!IMPORTANT]
> **Retired.** This node is no longer in the menus. Use **[Explode](node-explode)**, which answers for every shape and takes a group apart a layer at a time. Documents built with this node still open and still work.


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

## What it is for

Takes an arc apart into the numbers and points that define it, so the graph can build something new from them: a circle on the same center, a point at one end, a radius fed into a [Math](node-math) node.

With several arcs wired in, Center, Start and End come out as matching lists, but Radius is only the first arc's, a single number.


< Previous: [Explode Ray](node-explode-ray) | Next: [Explode Circle](node-explode-circle) >
