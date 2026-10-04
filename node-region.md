<!-- breadcrumb -->
[Home](Home) > [Combine](nodes-combine) > Region: Curves

< Previous: [Combine](nodes-combine) | Next: [Region: Points](node-polygon) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-region.png" width="60" alt="Region: Curves node icon">&nbsp;&nbsp;&nbsp;Region: Curves (node)</h1>

*Close a set of curves into a filled region - the node twin of the model's Region tool.*

<p align="center"><a href="images/diagrams/node-region-effect.png"><img src="images/diagrams/node-region-effect.png" width="500" alt="Region: Curves closes a set of curves that meet end to end into a filled region, arcs included (arcs stay arcs). Curves that do not close - shown as an open roof with a gap at one end - are dropped: not closed means not a region."></a></p>

<p align="center"><a href="images/diagrams/node-region.png"><img src="images/diagrams/node-region.png" width="334" alt="Region: Curves node diagram"></a></p>

**Category:** [Combine](nodes-combine) | **Add menu:** Combine > Region: Curves

Region: Curves takes loose **curves** you built in the node graph - segments and arcs - and closes the ones that meet end to end into a filled **region**, so they can feed the boolean nodes. Curves must join end to end; open runs that don't close are dropped, and **arcs stay arcs** (no sampling). It's the node form of the model's [Region](regions-booleans) tool.

Its twin [Region: Points](node-polygon) closes an ordered list of points instead. The two are a family, not one node: this one joins curves by matching their ends and does not care what order they arrive in, while Region: Points reads the order as the shape.

## Inputs

- **Geometry** (any): the curves to close.

## Outputs

- **Region** (region): the filled region(s).

## What it is for

The gateway to the boolean nodes. [Union](node-union), [Intersect](node-intersect) and [Difference](node-difference) all want regions, so curves have to come through here first.


< Previous: [Combine](nodes-combine) | Next: [Region: Points](node-polygon) >

## Related

- [Region: Points](node-polygon): the twin, closing an ordered point list rather than curves.
- **In the modeling view:** [Region](combine-region) - build the same region directly on the canvas.
- [Union](node-union) | [Intersect](node-intersect) | [Difference](node-difference): feed this into the booleans.
- [Regions & booleans](regions-booleans) | [Combine nodes](nodes-combine)
