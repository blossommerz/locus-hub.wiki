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
- **As** (number): what Realize builds. A pulldown on the node: **Construction**,
  **Spline**, **Auto**. Default Auto.

### The As pulldown

| As | What it builds |
|---|---|
| Construction | points, segments, arcs and the regions their edges close: snappable and buildable on, which is how Realize has always worked |
| Spline | one editable spline per shape, which keeps curves as curves |
| Auto | Spline when the geometry carries any curve, Construction otherwise |

The numbers are the argument for it. **A curved shape realized as construction edges is
chorded into straight pieces** - one real drawing came out at 31,410 objects where the
spline route gives 72 - and a straight shape realized as a spline loses its exact arcs.
Auto decides per shape, so neither happens by accident.

## What it is for

Turns the graph's output into real objects in the Modeling window. Until you realize something, what you see there is a preview: it cannot be clicked, selected or built on.

It stays live. Change anything upstream and the realized objects are remade to match, which also means anything you build on top of them can be rebuilt out from under you.


## Outputs

_See the description above._

< Previous: [Preview](node-preview) | Next: [Inspect](node-data-box) >
