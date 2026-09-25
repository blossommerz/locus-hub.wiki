<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Compare

< Previous: [Explode](node-explode) | Next: [Select by Condition](node-select-by-condition) >

# Node Library

<!-- /breadcrumb -->

<!-- icon pending: images/icons/node-compare.png - Vera to design + upload -->

# Compare (node)

*Ask a question about a number and get a true or false back.*

**Category:** [Data](nodes-data) | **Add menu:** Data > Compare

## Inputs

- **A** (number, editable): the value being asked about.
- **B** (number, editable): what to measure it against.
- **Operator**: a pulldown. Less Than, Less or Equal, Equal, Not Equal, Greater or Equal, Greater Than. Wire something in and the node graph picks the operator instead.
- **Tolerance** (number, editable, default 0.001): how close counts as equal.

## Outputs

- **Condition** (boolean): the answer.

## What it is for

The question half of a decision. On its own it just answers; wired into [Select by Condition](node-select-by-condition) it becomes a filter, so you can sort geometry by a measurement rather than by hand.

A and B each take a list as well as a single number, so feeding a per-item measurement against one constant answers the question once per item and hands back a list of answers.

## Tolerance, and why it is there

Comparing computed numbers for exact equality is a trap: two values that should match often differ in the last decimal place. Tolerance is the slack that makes Equal usable. It applies to **Equal** and **Not Equal** only, and it is the same slack either way, so Not Equal is exactly the opposite of Equal.

< Previous: [Explode](node-explode) | Next: [Select by Condition](node-select-by-condition) >
