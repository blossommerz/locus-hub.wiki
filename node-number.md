<!-- breadcrumb -->
[Home](Home) > [Input](nodes-input) > Number

< Previous: [Slider](node-slider) | Next: [Text](node-text) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-number.png" width="60" alt="Number node icon">&nbsp;&nbsp;&nbsp;Number (node)</h1>

*A fixed numeric constant - click its value to type a new one.*

<p align="center"><a href="images/diagrams/node-number.png"><img src="images/diagrams/node-number.png" width="560" alt="Number node diagram"></a></p>

<p align="center"><em>Left: the node at rest, showing its value. Right: the same node with its value clicked - an inline field where you type a new one.</em></p>

The **Number** node is the simplest source in the node graph: a single constant you type. Unlike a [Slider](node-slider), it has no range or step - it's just the one value, held until you change it. Reach for it when a value is fixed and you'd rather not have a draggable control taking up space in the node graph.

**Category:** Input | **Add menu:** Input > Number

> [!IMPORTANT]
> **If the value stands for a length, it is in millimeters.** The working unit relabels the modeling window only; the node graph is always mm. Locus puts a warning stripe across the top of the node pane whenever your working unit is not mm, so the two panes cannot be confused. See [the node graph is always millimeters](preferences#the-node-graph-is-always-millimeters) and [Constants & unit conversions](constants).

## Outputs

- **Value** (number): the constant you typed.

## Using it

Click the node's value to edit it and type a new number. Wire the output into any numeric input - a radius, a count, one side of a [Math](nodes-data) node.

> [!TIP]
> If you find yourself editing a Number often, swap it for a [Slider](node-slider) so you can drag it and watch the result update live.

< Previous: [Slider](node-slider) | Next: [Text](node-text) >
