<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Shift

< Previous: [Shuffle](node-shuffle) | Next: [Sort](node-sort) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-shift.png" width="60" alt="Shift node icon">&nbsp;&nbsp;&nbsp;Shift (node)</h1>

*Rotate a list's order by an amount, wrapping around.*

<p align="center"><a href="images/diagrams/node-shift.png"><img src="images/diagrams/node-shift.png" width="334" alt="Shift node diagram"></a></p>

**Category:** [Data](nodes-data) | **Add menu:** Data > Shift

## Inputs

- **Geometry** (any): the list to rotate.
- **Amount** (number, editable: default 1) - how many places to rotate. **Positive moves front items to the back**; it wraps around, so nothing is lost.

## Outputs

- **Geometry** (any): the same items in rotated order.

**A member stays whole.** The list is rotated by its members, so a member built
from several shapes travels as one and keeps its own grouping. A node downstream
that works by member, [Item at Index](node-item-at-index) above all, then reads the
order you asked for. An image or a dimension passes through untouched rather than
being taken to pieces, a point list keeps its dot color, and a branch name follows
its member.

## What Shift is for

Cycles a list without dropping anything: with **Amount 1**, item 0 moves to the back, item 1 becomes first, and so on, wrapping around. Use it to **re-phase** an index-driven pattern, or to align two lists that a [Place](node-place) or variant node reads index-for-index - nudge one until the pairing lines up.

< Previous: [Shuffle](node-shuffle) | Next: [Sort](node-sort) >

## Related

- [Reverse](node-reverse): flip the order instead of rotating it
- [Shuffle](node-shuffle): scramble the order instead of rotating it
- [Sort](node-sort): reorder by a measured key
- [Lists & collections](lists-collections): how a list travels one wire
