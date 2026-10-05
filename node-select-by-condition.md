<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Select by Condition

< Previous: [Select Alternating](node-select-alternating) | Next: [Group by Shape](node-group-by-shape) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-select-by-condition.png" width="60" alt="Select by Condition node icon">&nbsp;&nbsp;&nbsp;Select by Condition (node)</h1>

*Split geometry into two streams on a true or false.*

<p align="center"><a href="images/diagrams/node-select-by-condition-effect.png"><img src="images/diagrams/node-select-by-condition-effect.png" width="500" alt="Five squares of mixed sizes splitting into a Selected row in region orange and a grey Unselected row."></a></p>

<p align="center"><a href="images/diagrams/node-select-by-condition.png"><img src="images/diagrams/node-select-by-condition.png" width="334" alt="Select by Condition node diagram"></a></p>

**Category:** [Data](nodes-data) | **Add menu:** Data > Select by Condition

## Inputs

- **Geometry** (any): the items to split.
- **Condition** (boolean): the test result that decides where each item goes.

## Outputs

- **Selected** (any): the items whose condition was true.
- **Unselected** (any): the rest.

## What it is for

Sorting by measurement rather than by hand. Measure something about each item, ask a question about it with [Compare](node-compare), and wire the answer in here: the items that pass come out of Selected and the rest out of Unselected.

Both outputs are live, so nothing is thrown away. Style the two streams differently and you have a pattern that colors itself by size, angle or area.

## How the condition is read

One value applies to everything. A list is read item by item, and if the list is shorter than the geometry it repeats, the same way a pattern mask does.

An item is a top-level member, the same split [Item at Index](node-item-at-index) and [List Length](node-list-length) use. So a member holding several shapes counts as one item and goes to one side whole, rather than being taken apart and scattered across both. Geometry with no members is read shape by shape, which is the same thing said another way.

< Previous: [Select Alternating](node-select-alternating) | Next: [Group by Shape](node-group-by-shape) >
