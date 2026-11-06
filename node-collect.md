<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Collect

< Previous: [Nearest Value](node-nearest-value) | Next: [Flatten](node-flatten) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-collect.png" width="60" alt="Collect node icon">&nbsp;&nbsp;&nbsp;Collect (node)</h1>

*Gather inputs into one list; each item stays separate (grows a socket as you connect).*

<p align="center"><a href="images/diagrams/node-collect-effect.png"><img src="images/diagrams/node-collect-effect.png" width="500" alt="Separate items on the left gathered into one list in blue, shown bracketed, on the right."></a></p>

<p align="center"><a href="images/diagrams/node-collect.png"><img src="images/diagrams/node-collect.png" width="334" alt="Collect node diagram"></a></p>

**Category:** [Data](nodes-data) | **Add menu:** Data > Collect


## Inputs

- **Item** (any): one item to gather into the list.

## Outputs

- **List** (any): the gathered items as one list.

## Geometry and plain values

Collect handles two kinds of input and never mixes them.

**Geometry** merges into one branched Geometry, each connected input becoming its own branch, which is how a collection keeps its items separate downstream.

A collection holding a region counts as a region, even when the rest of it is open curves. A Collect of curves alone cannot.

**Plain values** - colors, numbers, strings - come out as an ordinary list instead. A Collect of [Color](node-color) nodes gives you a **color list**, which [Item at Index](node-item-at-index) can index and which the [Style](node-style) node's Fill and Stroke accept directly. If both kinds are wired in, geometry wins.

< Previous: [Nearest Value](node-nearest-value) | Next: [Flatten](node-flatten) >

## Related

- [Item at Index](node-item-at-index): pull one item back out by position | [List Length](node-list-length) - count what's in the list.
- [Lists & collections](lists-collections) | [Data nodes](nodes-data)
