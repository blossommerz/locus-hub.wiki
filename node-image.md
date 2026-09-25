<!-- breadcrumb -->
[Home](Home) > [Image & Fields](nodes-image-fields) > Image

< Previous: [Image & Fields](nodes-image-fields) | Next: [Image Sample](node-image-sample) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-image.png" width="60" alt="Image node icon">&nbsp;&nbsp;&nbsp;Image (node)</h1>

*A reference image pinned by two point inputs (lower-left / lower-right) with an Alpha; double-click the node to load a picture, then wire it to Realize.*

<p align="center"><a href="images/diagrams/node-image-effect.png"><img src="images/diagrams/node-image-effect.png" width="480" alt="Image effect: a reference picture pinned by its Lower Left and Lower Right corner points along a baseline that sets position, scale, and rotation, shown semi-transparent to indicate the Alpha opacity input."></a></p>

<p align="center"><a href="images/diagrams/node-image.png"><img src="images/diagrams/node-image.png" width="334" alt="Image node diagram"></a></p>

**Category:** [Image & Fields](nodes-image-fields) | **Add menu:** Image & Fields > Image


## Inputs

- **Lower Left** (point): pins the image's lower-left corner in the world.
- **Lower Right** (point): pins the lower-right corner, setting size and tilt.
- **Alpha** (number): the image's opacity.

## Outputs

- **Image** (any): the placed reference image.

## What it is for

Puts a reference image into the model to trace or measure against. Double-click the node to load a file, then wire the output to [Realize](node-realize) to see it.

Two points pin it: Lower Left places it, Lower Right sets its size and tilt. The image keeps its own proportions, so those two points cannot stretch or squash it. Alpha fades it back so your drawing stays readable on top.


< Previous: [Image & Fields](nodes-image-fields) | Next: [Image Sample](node-image-sample) >

## Related

- [Image Sample](node-image-sample): read this image into a value field | [Graph Mapper](node-graph-mapper) - remap that field through a curve.
- [Field-aware nodes](field-nodes): which inputs can read a field | [The halftone pipeline](pipeline)
