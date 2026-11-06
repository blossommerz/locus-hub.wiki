<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Select Range

< Previous: [Tile Pattern](node-tile-pattern) | Next: [Separate by Type](node-separate-by-type) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-keep-range.png" width="60" alt="Select Range node icon">&nbsp;&nbsp;&nbsp;Select Range (node)</h1>

*Keep a contiguous run of items by position; the rest go to Unselected.*

<p align="center"><a href="images/diagrams/node-keep-range.png"><img src="images/diagrams/node-keep-range.png" width="334" alt="Select Range node diagram"></a></p>

**Category:** [Data](nodes-data) | **Add menu:** Data > Select Range

## Inputs

- **Geometry** (any): the list to slice.
- **Start** (number, editable: default 0) - the first index to keep (0-based; **negative counts from the end**).
- **Count** (number, editable: default 0) - how many items to keep from Start. **0 or less keeps to the end** of the list.

## Outputs

- **Selected** (any): the contiguous run from Start up to Start + Count.
- **Unselected** (any): every item outside that run, live so you can style or reuse it.

## What Select Range is for

Select Range takes a **slice** of a list by position - items Start through Start + Count. Start can count from the end (-1 is the last item), and a **Count of 0 (or less) means "to the end"**, so `Start 3, Count 0` keeps everything from item 3 onward. Both outputs stay live, so the items you drop aren't lost - style them differently or route them elsewhere.

It's the contiguous-run member of the keep family: [Select Every Nth](node-filter-by-index) thins by a step, [Select by Pattern](node-keep-by-pattern) selects by a mask, and Select Range takes a solid block.

< Previous: [Tile Pattern](node-tile-pattern) | Next: [Separate by Type](node-separate-by-type) >

## Related

- [Select Every Nth](node-filter-by-index): keep every Nth item instead of a block
- [Select by Pattern](node-keep-by-pattern): keep items by a text mask or index list
- [Item at Index](node-item-at-index): pull a single item out instead of a run
- [Lists & collections](lists-collections): how a list travels one wire
