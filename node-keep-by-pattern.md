<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Keep by Pattern

< Previous: [Keep Every Nth](node-filter-by-index) | Next: [Select Alternating](node-select-alternating) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-keep-by-pattern.png" width="60" alt="Keep by Pattern node icon">&nbsp;&nbsp;&nbsp;Keep by Pattern (node)</h1>

*Keep items by a text mask or an index list; the rest go to Rejected.*

<p align="center"><a href="images/diagrams/node-keep-by-pattern.png"><img src="images/diagrams/node-keep-by-pattern.png" width="334" alt="Keep by Pattern node diagram"></a></p>

**Category:** [Data](nodes-data) | **Add menu:** Data > Keep by Pattern

## Inputs

- **Geometry** (any): the list to filter.
- **Pattern** (any): a **text mask** (wire a [Text](node-text) node in). Either a repeating **0/1 or T/F** mask where 1/T = keep (e.g. `100` keeps every third item), or a **comma-separated list of indices** to keep (e.g. `0,2,5`; a negative index counts from the end).

## Outputs

- **Kept** (any): the items the pattern selects.
- **Rejected** (any): the rest, live so you can style or reuse them.

## What Keep by Pattern is for

The most expressive of the keep family - you spell out exactly which items to keep as **text**. A short mask **repeats** across the whole list: `110` keeps two, drops one, keeps two, drops one, and so on. Or name exact positions with an index list like `0,2,5`. Feed the mask from a [Text](node-text) node wired into **Pattern**.

Reach for it when the selection isn't a simple step ([Keep Every Nth](node-filter-by-index)) or a solid block ([Keep Range](node-keep-range)) - when you want an arbitrary, repeating, or hand-picked set.

< Previous: [Keep Every Nth](node-filter-by-index) | Next: [Select Alternating](node-select-alternating) >

## Related

- [Text](node-text): holds the mask string you wire into Pattern
- [Keep Every Nth](node-filter-by-index): a fixed step instead of a mask
- [Keep Range](node-keep-range): a contiguous block instead of a mask
- [Lists & collections](lists-collections): how a list travels one wire
