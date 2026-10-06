<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Flatten

< Previous: [Collect](node-collect) | Next: [Item at Index](node-item-at-index) >

# Node Library

<!-- /breadcrumb -->

<h1>Flatten (node)</h1>

*Drop the list structure, and leave the geometry alone. The inverse of [Collect](node-collect).*

<p align="center"><a href="images/diagrams/node-flatten-effect.png"><img src="images/diagrams/node-flatten-effect.png" width="700" alt="One row per Levels value, in numeric order. Levels -1: nine numbered items loose in a row, no containers. Levels 0: the same nine items inside three group boxes, the second of which holds an inner box of items 4 and 5 alongside item 6. Levels 1: the three outer boxes are gone and their contents sit in one row, with the inner box of 4 and 5 still standing."></a></p>

**Category:** [Data](nodes-data) | **Add menu:** Data > Lists > Flatten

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

## Why it exists: the weld

This is the reason the node was added, and it is worth knowing even if you never flatten
anything by hand.

[Weld Seams](node-weld-seams) keys every seam by its endpoints **and** by which part of the
list it sits in, so a seam whose partner sits elsewhere in the list never dissolves. That
guard is doing real work: it is what stops a genuine boundary between two separate parts being
erased.

The cost is that a tiling cluster whose orbit is a Collect arrives already divided. A `pgg`
cluster, for instance, hands over its two glide cosets as two parts of a list, so seams that
ought to cancel sit on opposite sides of that guard and cannot. Weld Seams looks at it and
reports nothing to do.

Put a Flatten in front of the weld and the same tolerance dissolves them.

## Related

- [Collect](node-collect): builds the list Flatten takes apart. They are inverses.
- [Weld Seams](node-weld-seams): the node that needs this in front of it when a pattern
  arrives as a list.
- [List Length](node-list-length): the quickest way to see what a Flatten did to the count.
- [Item at Index](node-item-at-index): reads the same nesting Flatten changes.
- [Lists & collections](lists-collections): what nesting is, and how deep it goes.

< Previous: [Collect](node-collect) | Next: [Item at Index](node-item-at-index) >
