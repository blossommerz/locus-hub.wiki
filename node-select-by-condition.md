<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Select by Condition

< Previous: [Compare](node-compare) | Next: [Vertices](node-vertices) >

# Node Library

<!-- /breadcrumb -->

<!-- icon pending: images/icons/node-select-by-condition.png - Vera to design + upload -->

# Select by Condition (node)

*Split geometry into two streams on a true or false.*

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

< Previous: [Compare](node-compare) | Next: [Vertices](node-vertices) >
