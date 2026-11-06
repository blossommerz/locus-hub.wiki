<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Tile Pattern

< Previous: [Reorder by Location](node-reorder-by-location) | Next: [Select Range](node-keep-range) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-tile-pattern.png" width="60" alt="Tile Pattern node icon">&nbsp;&nbsp;&nbsp;Tile Pattern (node)</h1>

*Write a pattern out as text and get back the index list that places it.*

**Category:** [Data](nodes-data) | **Add menu:** Data > Tile Pattern

## What it is for

Laying a pattern out by wiring indexes is slow, and the wiring does not look like
the pattern. This node lets you **type the pattern instead**: a grid of names, one
row per line, read back as the index list that puts each member on its site.

Wire a **Collection**, the **Points** of your sites and a [Text](node-text) node
into it, then feed its **Index** and **Points** into
[Place Variant](node-placevariant).

## Inputs

- **Collection** (any): the members to choose from.
- **Points** (point): the sites to fill.
- **Pattern** (any): the pattern as text, usually from a [Text](node-text) node.
- **Columns** (number): how wide the grid is, when the text does not already say.

## Outputs

- **Index** (any): one index per site, ready for [Place Variant](node-placevariant).
- **Points** (point): the sites, in the order the indexes answer to.
- **Unmatched** (string): what it could not place, so a typo in the pattern tells you rather than quietly leaving a hole.

## How the pattern is written

- **Entries are separated by spaces or commas**, and a **newline ends a row**.
- **A name** matches a folder or a shape of that name.
- **A number** picks a member by position, when no member carries that name.
- **A dot or a dash leaves a site empty**, which is a real part of using this: a skipped site is often the point of the pattern.
- **A shorter pattern tiles** to fill the sites you gave it, so a two-by-two motif can fill a whole field.

## Put Reorder by Location in front of it

The sites arrive in whatever order they were built, and a pattern typed as a grid
only lands as written if the sites are in reading order. Run
[Reorder by Location](node-reorder-by-location) first and the grid you typed is
the grid you get.

< Previous: [Reorder by Location](node-reorder-by-location) | Next: [Select Range](node-keep-range) >

## Related

- [Reorder by Location](node-reorder-by-location): the node that belongs in front of this one.
- [Place Variant](node-placevariant): what the Index output drives.
- [Text](node-text): where the pattern text comes from.
- [Item at Index](node-item-at-index): addressing a collection by index by hand instead.
