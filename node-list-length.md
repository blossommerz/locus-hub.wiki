<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > List Length

< Previous: [Item at Index](node-item-at-index) | Next: [Normalize](node-normalize) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-list-length.png" width="60" alt="List Length node icon">&nbsp;&nbsp;&nbsp;List Length (node)</h1>

*How many items a list/collection holds (each region, curve, point, or ray is one item, the same split Item at Index uses); feed it into a Random Max or an Array count.*

<p align="center"><a href="images/diagrams/node-list-length-effect.png"><img src="images/diagrams/node-list-length-effect.png" width="460" alt="A list of five neutral boxes numbered 1 to 5, with the count read out beneath them as a number purple value, length = 5."></a></p>

<p align="center"><a href="images/diagrams/node-list-length.png"><img src="images/diagrams/node-list-length.png" width="334" alt="List Length node diagram"></a></p>

**Category:** [Data](nodes-data) | **Add menu:** Data > List Length


## Inputs

- **List** (any): the list/collection to count.

## Outputs

- **Count** (number): how many items the list holds.

## What it is for

Counts the items in a list, so the graph can react to how much geometry there is instead of you typing a number that goes stale.

An item is one region, curve, point or ray, the same split [Item at Index](node-item-at-index) uses. Points inside a group count with their member rather than on their own; see [Lists & collections](lists-collections#points-inside-a-group). The usual pairing is a count that feeds a [Random](node-random) Max or an [Array](node-array) count, so a pattern resizes itself when the geometry upstream changes.


< Previous: [Item at Index](node-item-at-index) | Next: [Normalize](node-normalize) >

## Related

- [Collect](node-collect): build the list | [Item at Index](node-item-at-index) - pull one item out by position.
- [Lists & collections](lists-collections) | [Data nodes](nodes-data)
