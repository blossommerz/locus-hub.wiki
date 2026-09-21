<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Keep Range

< Previous: [Keep Every Nth](node-filter-by-index) | Next: [Keep by Pattern](node-keep-by-pattern) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-keep-range.png" width="60" alt="Keep Range node icon">&nbsp;&nbsp;&nbsp;Keep Range (node)</h1>

*Keep a contiguous run of items by position; the rest go to Rejected.*

<p align="center"><a href="images/diagrams/node-keep-range.png"><img src="images/diagrams/node-keep-range.png" width="334" alt="Keep Range node diagram"></a></p>

**Category:** [Data](nodes-data) | **Add menu:** Data > Keep Range

## Inputs

- **Geometry** (any): the list to slice.
- **Start** (number, editable: default 0) - the first index to keep (0-based; **negative counts from the end**).
- **Count** (number, editable: default 0) - how many items to keep from Start. **0 or less keeps to the end** of the list.

## Outputs

- **Kept** (any): the contiguous run from Start up to Start + Count.
- **Rejected** (any): every item outside that run, live so you can style or reuse it.

## What Keep Range is for

Keep Range takes a **slice** of a list by position - items Start through Start + Count. Start can count from the end (-1 is the last item), and a **Count of 0 (or less) means "to the end"**, so `Start 3, Count 0` keeps everything from item 3 onward. Both outputs stay live, so the items you drop aren't lost - style them differently or route them elsewhere.

It's the contiguous-run member of the keep family: [Keep Every Nth](node-filter-by-index) thins by a step, [Keep by Pattern](node-keep-by-pattern) selects by a mask, and Keep Range takes a solid block.

< Previous: [Keep Every Nth](node-filter-by-index) | Next: [Keep by Pattern](node-keep-by-pattern) >

## Related

- [Keep Every Nth](node-filter-by-index): keep every Nth item instead of a block
- [Keep by Pattern](node-keep-by-pattern): keep items by a text mask or index list
- [Item at Index](node-item-at-index): pull a single item out instead of a run
- [Lists & collections](lists-collections): how a list travels one wire
