<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Switch

< Previous: [List Length](node-list-length) | Next: [Reverse](node-reverse) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-switch.png" width="60" alt="Switch node icon">&nbsp;&nbsp;&nbsp;Switch (node)</h1>

*Route one of two inputs to the output: the toggle off takes A, on takes B.*

<p align="center"><a href="images/diagrams/node-switch.png"><img src="images/diagrams/node-switch.png" width="334" alt="Switch node diagram"></a></p>

**Category:** [Data](nodes-data) | **Add menu:** Data > Switch

**Switch** is a routing node. It takes two inputs and passes exactly one of them through, chosen by a boolean: with **Toggle** off the output is **A**, with it on the output is **B**. Nothing is converted, merged or combined, so whatever arrives on the winning input leaves the node unchanged.

It is type-agnostic. Geometry, numbers, colours, strings and whole collections all travel through it the same way. That is what makes it useful for an A/B comparison: wire two variants of a pattern into **A** and **B**, leave the rest of the graph wired exactly as it is, and flip the toggle to see one or the other. Two variants feeding a single [Realize](node-realize) is the common shape.

## Inputs

- **A** (any): the value taken when Toggle is off.
- **B** (any): the value taken when Toggle is on.
- **Toggle** (boolean): which input wins. Wire a [Toggle](node-toggle) node in, or any other boolean source.

## Outputs

- **Result** (any): whichever input the toggle chose, passed through untouched.

> [!NOTE]
> A **number** wired into Toggle reads as a boolean: 0 is off, any other finite number is on. A non-finite number, the kind a bad division produces upstream, counts as **off** rather than on. Without that guard a NaN would read as "not zero" and silently flip the switch.

If the chosen input has nothing wired to it, the output is empty geometry rather than an error or a missing value, so downstream nodes see exactly what they would see from any other empty source.

< Previous: [List Length](node-list-length) | Next: [Reverse](node-reverse) >

## Related

- [Toggle](node-toggle): the boolean source that usually drives it.
- [Data nodes](nodes-data) | [Lists & collections](lists-collections)
