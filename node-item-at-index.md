<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Item at Index

< Previous: [Collect](node-collect) | Next: [List Length](node-list-length) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-item-at-index.png" width="60" alt="Item at Index node icon">&nbsp;&nbsp;&nbsp;Item at Index (node)</h1>

*Pull one item out of a list by its position (0-based; negative counts from the end).*

<p align="center"><a href="images/diagrams/node-item-at-index-effect.png"><img src="images/diagrams/node-item-at-index-effect.png" width="500" alt="A list of five items numbered 0 to 4; the item at index 2 is highlighted in accent, the rest greyed."></a></p>

<p align="center"><a href="images/diagrams/node-item-at-index.png"><img src="images/diagrams/node-item-at-index.png" width="334" alt="Item at Index node diagram"></a></p>

**Category:** [Data](nodes-data) | **Add menu:** Data > Item at Index


## Inputs

- **List** (any): the list to pull an item out of.
- **Index** (number): which item to pull, 0-based (negative counts from the end). A **list** of indices pulls one item per index, see below.

## Outputs

- **Item** (any): the single item at that index, or a list of items when Index is a list.

## A list of indices gives a list of items

Wire a single number into **Index** and you get one item out. Wire a **list** of numbers in and Item at Index picks one item per index and returns the whole set, in the order the indices came.

That is what makes a per-item pick possible: a [Series](node-series) of seeds through [Random](node-random) gives a list of indices, and that list through Item at Index gives a different item for every position. Feeding a color list in that way is how each item in a collection ends up with its own color.

## It indexes plain lists too

Geometry items are not the only thing it reads. A plain list of colors, numbers or strings, the kind [Collect](node-collect) produces from non-geometry inputs, indexes by position under the same contract: 0-based, negative counting from the end.

< Previous: [Collect](node-collect) | Next: [List Length](node-list-length) >

Points inside a group are not items of their own: they travel with the member they belong to. See [Lists & collections](lists-collections#points-inside-a-group).

## Related

- [Collect](node-collect): build the list to index into | [List Length](node-list-length) - how many items there are, which bounds the Index.
- [Lists & collections](lists-collections) | [Data nodes](nodes-data)
