<!-- breadcrumb -->
<table width="100%"><tr>
<td align="left" width="100%">

[Home](Home) › Lists & collections

</td>
<td align="right" nowrap>

‹ Previous: [Keeping the node graph tidy](organizing) | Next: [Overview](node-library) ›

</td>
</tr></table>

# The Nodes Window

<!-- /breadcrumb -->

# Lists & collections

*How the node graph carries lists, and the nodes that gather, count, and index them.*

Wires don't only carry single things — they carry **lists**. A list might be a set of points, a batch of curves, or a group of tiles. Understanding how lists move through the node graph is what lets one small recipe generate a whole pattern.

## One operation, a whole list

When a list flows into a node, the node applies to **every item in it**. Rotate a list of tiles and each tile rotates; offset a list of regions and each region offsets. You don't loop or repeat anything by hand — placing the operation once is enough, because the list flows through it.

The visual cue is the **fat wire**: whenever a connection carries more than one item it's drawn thick, so you can see at a glance where a list is moving. See [How the node graph works](overview) for the socket and wire basics.

<p align="center"><img src="images/diagrams/lists-collect-trio.png" width="100%" alt="Three shapes wired into a Collect node's Item, Item 2 and Item 3 inputs; Collect's List output feeds an Item at Index node (Index 1, returning one Item) and a List Length node (returning a Count)"></p>

*The three list nodes together: **Collect** bundles separate feeds into one list, then **Item at Index** pulls one item back out and **List Length** counts them.*

## Collect

**Collect** gathers several inputs into one list. It starts with a single item socket and grows a fresh one each time you fill the last, so you can keep adding as many feeds as you need. Collect keeps each input's items separate — it doesn't fuse or weld them together — it just bundles them into one list to carry downstream.

## Item at Index

**Item at Index** pulls a single item back out of a list. Give it the list and an index number and it returns just that one item. Indexes are **0-based** — the first item is 0 — matching the numbered badges shown on screen. A negative index counts from the end, so −1 is the last item, and an index past the end returns nothing.

## List Length

**List Length** counts the items in a list and outputs the number. It counts the same way everything else does — each region, curve, point, or ray is one item. Feed the count into a Random node to pick among that many variants, or into an array to match a count automatically.

Because the count is a live number, it tracks the list: add or remove an item upstream and everything driven by List Length adjusts on its own.

> [!TIP]
> Pair List Length with a randomizer to scatter a set of tiles: the count tells the picker how many options exist, so adding a tile to the set is all it takes to include it.

## One level of nesting: a list of groups

Sometimes an item is itself made of several parts — a tile built from several regions. Locus supports **one level of nesting** so a list can hold whole multi-region tiles as its members, rather than flattening everything into loose regions.

This matters when your members are compound shapes. With nesting, List Length counts the **tiles** (not their inner regions), Item at Index hands you a whole tile intact, and a scatter keeps each tile's regions together as it places them. A flat, single-region collection behaves exactly as before.

> [!CAUTION]
> **Confirm against the build**
> Nesting currently goes one level deep — a list of groups. Deeper trees, and paths on points and rays, may not be present in your version; confirm against what your node graph reports.
