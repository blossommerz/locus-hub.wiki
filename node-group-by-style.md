<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Group by Style

< Previous: [Group by Shape](node-group-by-shape) | Next: [Dedupe](node-dedupe) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-group-by-style.png" width="60" alt="Group by Style node icon">&nbsp;&nbsp;&nbsp;Group by Style (node)</h1>

*Sort geometry into groups that are inked the same - each group its own list branch.*

**Category:** [Data](nodes-data) | **Add menu:** Data > Group by Style

## What it is for

Take a drawing made in several colors and get each color back on its own. The
node sorts what you give it by how it is inked and hands back one branch per
style, so a single color can be pulled out and worked on by itself rather than
picked out of the drawing by hand.

## Inputs

- **Geometry** (any): the geometry to sort.
- **Fill** (boolean): when on, two objects must share a fill to group together (default on).
- **Stroke** (boolean): when on, they must share a stroke color.
- **Width** (boolean): when on, they must share a stroke width.

Fill, Stroke and Width are independent, so any combination of the three says what
counts as the same style. Leave Fill on by itself and two shapes sharing a fill
group together however their outlines differ; add Width and an outline of another
weight splits them apart.

## Outputs

- **Groups** (any): the geometry re-listed as **one branch per distinct style**. Wire into [Item at Index](node-item-at-index) to pull out a single branch.
- **Color** (color): each branch fill, in the same order as the branches, so a branch and the color that names it stay together.

## Two details worth knowing

**Branches run back to front**, in order of first appearance, so index 0 holds
the style that turns up first from the back of the drawing.

**Colors are compared a byte per channel, alpha included.** A color arrived at by
computation groups with the color it matches rather than drifting into a branch
of its own on a rounding difference.

< Previous: [Group by Shape](node-group-by-shape) | Next: [Dedupe](node-dedupe) >

## Related

- [Group by Shape](node-group-by-shape): the same idea run on shape rather than on ink.
- [Item at Index](node-item-at-index): pull one branch out of the list.
- [Style](node-style): what sets the fill, stroke and width this node reads.
- [Sort](node-sort) | [Dedupe](node-dedupe): the neighboring list operations.
