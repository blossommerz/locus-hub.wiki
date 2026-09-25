<!-- breadcrumb -->
[Home](Home) > [Input](nodes-input) > Button

< Previous: [Random](node-random) | Next: [Primitives](nodes-primitives) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-button.png" width="60" alt="Button node icon">&nbsp;&nbsp;&nbsp;Button (node)</h1>

*Emits a pulse when pressed - wire it into a trigger input to run that node.*

<p align="center"><a href="images/diagrams/node-button.png"><img src="images/diagrams/node-button.png" width="334" alt="Button node diagram"></a></p>

**Category:** [Input](nodes-input) | **Add menu:** Input > Button

A Button emits a **pulse** - a one-shot signal on the *trigger* wire type. Wire its Pulse output into any **Calculate** (trigger) input, and pressing the button runs that node once. One Button can drive several trigger inputs at once, so a single press recalculates a whole group of nodes together.

## Inputs

_None._

## Outputs

- **Pulse** (trigger): fires once each time the button is pressed.

## What it is for

Most of the graph recomputes on its own the moment anything upstream changes. A few nodes do not, because their work should happen when you say so rather than on every edit. Button is how you say so.

Press it and the nodes wired to it run once.


< Previous: [Random](node-random) | Next: [Primitives](nodes-primitives) >

## Related

- [Input nodes](nodes-input)
