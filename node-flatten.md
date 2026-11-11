<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Flatten

< Previous: [Collect](node-collect) | Next: [Item at Index](node-item-at-index) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-flatten.png" width="60" alt="Flatten node icon">&nbsp;&nbsp;&nbsp;Flatten (node)</h1>

*Drop the list structure, and leave the geometry alone. The inverse of [Collect](node-collect).*

**Not the Flatten Splines command on the modeling side**, which keeps the shape being drawn and lets go of what was producing it. This node touches no geometry at all: it drops list structure. See [Flatten Splines](flatten).

<p align="center"><a href="images/diagrams/node-flatten-effect.png"><img src="images/diagrams/node-flatten-effect.png" width="700" alt="One row per Levels value, in numeric order. Levels -1: nine numbered items loose in a row, no containers. Levels 0: the same nine items inside three group boxes, the second of which holds an inner box of items 4 and 5 alongside item 6. Levels 1: the three outer boxes are gone and their contents sit in one row, with the inner box of 4 and 5 still standing."></a></p>

<p align="center"><a href="images/diagrams/node-flatten.png"><img src="images/diagrams/node-flatten.png" width="334" alt="Flatten node diagram"></a></p>

**Category:** [Data](nodes-data) | **Add menu:** Data > Lists > Flatten

> [!NOTE]
> **This is not the Flatten Splines command.** [Flatten Splines](flatten), in the command
> palette, commits a union compound or a boolean to the outline it draws. This
> node leaves the geometry alone and drops the list structure around it.

A [Collect](node-collect) wraps what you give it into a list. Flatten takes that wrapping
back off. **Nothing about the geometry changes:** the same contours, the same curves, the same
styles and the same groups come out the other side. Only the list goes.

## Inputs

- **Geometry** (any): the collection to flatten.
- **Levels** (number, editable): how many wraps to peel. **-1 is the default and peels every
  level**, however deeply they nested. **0 peels none.** 1 peels the outermost and promotes
  what was under it, 2 peels two, and so on.

## Outputs

- **Geometry** (any): the same contents, with that many wraps fewer.

## Levels, and why 0 does nothing

The diagram above is one row per value, in order.

**Levels -1** is the default and goes all the way down: in the diagram, all nine items end up
loose.

**Levels 0 peels nothing**, so that row is also what arrived. This looks like a wasted
setting, and it is deliberate: a Flatten wired in by accident is then a *visible*
pass-through rather than a silent no-op you have to go hunting for. It also means 0 cannot be
confused with "all", which is what a plain count would have implied, and why -1 carries that
job instead.

**Levels 1** peels from the outside in. The three outer groups go, their contents join the
list, and the inner group of items 4 and 5 is still a group, sitting there as one item.

A value larger than the collection is deep is harmless: it runs out of wraps and stops.

## It peels the list, not the membership

This is the distinction worth holding on to, because the two look alike and are not.

A **group** in the collection sense is the wrapping a Collect builds, and that is what Levels
peels. A copy's **own group** is something else: it is what makes that copy one region rather
than part of a merged blob, and [Mirror](node-mirror), [Rotate](node-rotate) and
[Array](node-array) already stamp every copy they make as its own. Flatten does not touch
that. Items come out the same objects they went in as.

So flattening never welds anything together or pulls anything apart. It changes only how the
list is nested.

## What it is for

Any time a data stream arrives grouped and the next node needs it loose.

A node that reads a list item by item sees a group as one item, so everything inside that
group gets handled as a single thing. Put a Flatten in front of it and each item arrives on
its own.

That is the whole job, and it costs nothing to try. The geometry is untouched either way, so
when a node downstream is not seeing the items you expect, a Flatten is the first thing to
reach for.

## Why it exists: the weld

The case Flatten was built for is [Weld Seams](node-weld-seams). A seam is keyed by its two
endpoints **and** by its branch, so a seam whose partner sits in another branch never
dissolves. That guard is deliberate, since it is what stops a real boundary between two
collections being erased.

The cost is that a tiling cluster whose orbit is built with a Collect arrives as several
branches. Their mutual seams can never cancel, so Weld Seams hands the pattern back
untouched with nothing to report. Put a Flatten in front of the weld and the same tolerance
dissolves them.

Since this release, Weld Seams also welds **across groups** by default, which covers the
common tiling case on its own. Flatten is for the rest: when a list structure is in the way
of some other node, when you want it gone for its own sake, or when **Across Groups** is
switched off.

## Related

- [Collect](node-collect): builds the list Flatten takes apart. They are inverses.
- [List Length](node-list-length): the quickest way to see what a Flatten did to the count.
- [Item at Index](node-item-at-index): reads the same nesting Flatten changes.
- [Lists & collections](lists-collections): what nesting is, and how deep it goes.

< Previous: [Collect](node-collect) | Next: [Item at Index](node-item-at-index) >
