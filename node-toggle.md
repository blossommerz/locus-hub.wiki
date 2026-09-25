<!-- breadcrumb -->
[Home](Home) > [Input](nodes-input) > Toggle

< Previous: [Text](node-text) | Next: [Color](node-color) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-toggle.png" width="60" alt="Toggle node icon">&nbsp;&nbsp;&nbsp;Toggle (node)</h1>

*A true/false source for the node graph's boolean inputs.*

<p align="center"><a href="images/diagrams/node-toggle.png"><img src="images/diagrams/node-toggle.png" width="282" alt="Toggle node diagram"></a></p>

The **Toggle** outputs a single on/off value. Wire it into any boolean input - for example a **Add OG** ("add original") input on a transform node - to switch that behavior on or off without rebuilding the node graph.

**Category:** Input | **Add menu:** Input > Toggle

## Outputs

- **Value** (boolean): `true` or `false`, set by the toggle's state.

## What it is for

Puts a switch on the canvas so a decision lives somewhere you can find it.

It pays off most when the same switch drives several nodes at once: wire one Toggle to every Add OG in a chain and originals come and go together, instead of you flipping five separate boxes and missing one.


> [!NOTE]
> Toggle feeds boolean inputs specifically. For a number that switches between discrete values, use a [Slider](node-slider) or [Number](node-number) instead.

< Previous: [Text](node-text) | Next: [Color](node-color) >
