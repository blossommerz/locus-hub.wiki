<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Separate XY

< Previous: [Explode](node-explode) | Next: [Explode](node-explode) >

# Node Library

<!-- /breadcrumb -->

> [!IMPORTANT]
> **Retired.** This node is no longer in the menus. Use **[Explode](node-explode)**, which
> takes a point apart into the same X and Y numbers and answers for every other shape as
> well. Documents built with this node still open and still work.

<h1><img src="images/icons/node-separate-xy.png" width="60" alt="Separate XY node icon">&nbsp;&nbsp;&nbsp;Separate XY (node)</h1>

*Split a point into its X and Y numbers (two number outputs).*

<p align="center"><a href="images/diagrams/node-separate-xy-effect.png"><img src="images/diagrams/node-separate-xy-effect.png" width="360" alt="A point plotted against X and Y axes with dashed drop-lines; its X and Y values are read out as number purple numbers."></a></p>

<p align="center"><a href="images/diagrams/node-separate-xy.png"><img src="images/diagrams/node-separate-xy.png" width="334" alt="Separate XY node diagram"></a></p>

**Category:** [Data](nodes-data) | **Add menu:** Data > Separate XY


## Inputs

- **Point** (point): the point to split into numbers.

## Outputs

- **X** (number): the point's horizontal coordinate, in **mm**.
- **Y** (number): the point's vertical coordinate, in **mm**.

## What it is for

Pulls a point apart into its two numbers, so a coordinate can be used as a value: feed X into a spacing, or into [Math](node-math) to derive something from where a point sits.

It reads one point, the first, so wiring a list in gives you the coordinates of its first point and nothing else.


< Previous: [Explode](node-explode) | Next: [Explode](node-explode) >
