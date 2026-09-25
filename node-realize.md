<!-- breadcrumb -->
[Home](Home) > [Display](nodes-display) > Realize

< Previous: [Preview](node-preview) | Next: [Inspect](node-data-box) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-realize.png" width="60" alt="Realize node icon">&nbsp;&nbsp;&nbsp;Realize (node)</h1>

*Make the node graph's geometry real in the Modeling window (a live materialization); outputs the created object's name.*

<p align="center"><a href="images/diagrams/node-realize.png"><img src="images/diagrams/node-realize.png" width="334" alt="Realize node diagram"></a></p>

**Category:** [Display](nodes-display) | **Add menu:** Display > Realize


## Inputs

- **Geometry** (any): the procedural geometry to bake into real, editable objects.

## What it is for

Turns the graph's output into real objects in the Modeling window. Until you realize something, what you see there is a preview: it cannot be clicked, selected or built on.

It stays live. Change anything upstream and the realized objects are remade to match, which also means anything you build on top of them can be rebuilt out from under you.


## Outputs

_See the description above._

< Previous: [Preview](node-preview) | Next: [Inspect](node-data-box) >
