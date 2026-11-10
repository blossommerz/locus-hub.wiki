<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Reverse

< Previous: [Normalize](node-normalize) | Next: [Shift](node-shift) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-reverse.png" width="60" alt="Reverse node icon">&nbsp;&nbsp;&nbsp;Reverse (node)</h1>

*Reverse the order of the items in a list.*

<p align="center"><a href="images/diagrams/node-reverse.png"><img src="images/diagrams/node-reverse.png" width="334" alt="Reverse node diagram"></a></p>

**Category:** [Data](nodes-data) | **Add menu:** Data > Reverse

## Inputs

- **Geometry** (any): the list to reverse.

## Outputs

- **Geometry** (any): the same items, last-to-first.

**A member stays whole.** The list is reordered by its members, so a member built
from several shapes travels as one and keeps its own grouping. A node downstream
that works by member, [Item at Index](node-item-at-index) above all, then reads the
order you asked for. An image or a dimension passes through untouched rather than
being taken to pieces, a point list keeps its dot color, and a branch name follows
its member.

## What Reverse is for

Flips a list end-for-end. Handy just before an index-driven map when you want the sequence to run the other way, or alongside [Shift](node-shift) and [Sort](node-sort) when you're arranging a set of items into the right order for [Place](node-place) or a variant stamp - the three list-order nodes compose cleanly.

< Previous: [Normalize](node-normalize) | Next: [Shift](node-shift) >

## Related

- [Reverse Direction](node-reverse-direction): turns each CURVE around instead of reordering the list
- [Shift](node-shift): rotate the order instead of reversing it
- [Sort](node-sort): reorder by a measured key
- [Lists & collections](lists-collections): how a list travels one wire
