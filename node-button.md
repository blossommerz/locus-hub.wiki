<!-- breadcrumb -->
[Home](Home) › [Input](nodes-input) › Button

# Node Library

<!-- /breadcrumb -->

<!-- assets pending: images/icons/node-button.png, images/diagrams/node-button.png -->
<h1><img src="images/icons/node-button.png" width="60" alt="Button node icon">&nbsp;&nbsp;&nbsp;Button (node)</h1>

*Emits a pulse when pressed — wire it into a trigger input to run that node.*

<p align="center"><img src="images/diagrams/node-button.png" width="334" alt="Button node diagram"></p>

**Category:** [Input](nodes-input) · **Add menu:** Input ▸ Button

A Button emits a **pulse** — a one-shot signal on the *trigger* wire type. Wire its Pulse output into any **Calculate** (trigger) input, like [Weave](node-weave)'s, and pressing the button runs that node once. One Button can drive several trigger inputs at once, so a single press recalculates a whole group of nodes together.

## Inputs

_None._

## Outputs

- **Pulse** (trigger) — fires once each time the button is pressed.

## Related

- [Weave](node-weave) — the main node driven by a trigger.
- [Input nodes](nodes-input)
