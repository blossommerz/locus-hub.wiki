<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Reorder by Location

< Previous: [Sort](node-sort) | Next: [Tile Pattern](node-tile-pattern) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-reorder-by-location.png" width="60" alt="Reorder by Location node icon">&nbsp;&nbsp;&nbsp;Reorder by Location (node)</h1>

*Put points into reading order, so a pattern written out by hand lands where it was written.*

**Category:** [Data](nodes-data) | **Add menu:** Data > Reorder by Location

## What it is for

A set of points arrives in whatever order it was built, which is rarely the order
you would read them in. This node sorts them into reading order instead, so a
pattern you wrote out as a grid of text lands on the grid the way you wrote it.
It is usually wired straight into [Tile Pattern](node-tile-pattern) for exactly
that reason.

## Inputs

- **Points** (point): the points to reorder.
- **Mode** (number): the order to read in - **Rows** (top row first), **Columns**, **Serpentine** (alternate rows run backward) or **Rings** (ring, then angle, for a rosette).
- **Origin** (number): which corner to lead from.
- **Rows** (number, editable): how many rows there are, or **0 to work it out** by looking for the largest gap between rows.
- **Center** (point): the center to measure rings and angles from, in Rings mode.

## Outputs

- **Points** (point): the same points, reordered.
- **Columns** (number): the grid it used.
- **Rows** (number): the grid it used.

## Rows is asked on the way in and answered on the way out

The **Rows** input says how many rows to find; the **Rows** output says how many
it found. They share a name because they are the same question asked and
answered, and reading the output is how you check that it banded the grid the way
you meant.

**Leaving Rows at 0 is the useful default.** The node finds the bands by looking
for the largest gap, which gets a skewed grid right - a lattice that leans does
not have its rows at tidy intervals, and a fixed row count would cut across them.

< Previous: [Sort](node-sort) | Next: [Tile Pattern](node-tile-pattern) >

## Related

- [Tile Pattern](node-tile-pattern): what this is usually wired into.
- [Sort](node-sort) | [Reverse](node-reverse) | [Shift](node-shift): the other list orderings.
- [Place Variant](node-placevariant): where the reordered points end up.
