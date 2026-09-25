<!-- breadcrumb -->
[Home](Home) > [Image & Fields](nodes-image-fields) > Image Sample

< Previous: [Image](node-image) | Next: [Graph Mapper](node-graph-mapper) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-image-sample.png" width="60" alt="Image Sample node icon">&nbsp;&nbsp;&nbsp;Image Sample (node)</h1>

*Turn an image into a FIELD of values (brightness/R/G/B/alpha) to drive other nodes; click the pills to set channel and wrap (tile/mirror/stretch).*

<p align="center"><a href="images/diagrams/node-image-sample-effect.png"><img src="images/diagrams/node-image-sample-effect.png" width="500" alt="A gradient image on the left turned into a field of dots on the right, each sized by the sampled brightness."></a></p>

<p align="center"><a href="images/diagrams/node-image-sample.png"><img src="images/diagrams/node-image-sample.png" width="334" alt="Image Sample node diagram"></a></p>

**Category:** [Image & Fields](nodes-image-fields) | **Add menu:** Image & Fields > Image Sample


## Inputs

- **Image** (any): the image to sample across space.
- **Channel** (pulldown): which channel to read: **Brightness** (default), **Red**, **Green**, **Blue**, or **Alpha**. Shown as a pulldown when unwired; wire an integer 0-4 to drive it.
- **Wrap** (pulldown): how the field reads outside the image's edges: **Stretch** (clamp the edge, default), **Tile** (repeat), or **Mirror**.

## Outputs

- **Field** (any): the sampled channel as a position-to-value field.

## What it is for

Turns an image into a **field**: a value at every position rather than a single number. Feed that into a variety of other node sockets, like size, radius or rotation, and the image drives your pattern instead of appearing in it. This is the front of the [halftone pipeline](pipeline).

Channel picks what is read, brightness by default. Wrap decides what happens beyond the image's edges: Stretch holds the edge color, Tile repeats, Mirror flips each repeat.


< Previous: [Image](node-image) | Next: [Graph Mapper](node-graph-mapper) >

## Related

- [Image](node-image): place the image this samples | [Graph Mapper](node-graph-mapper) - remap the field through a curve | [Random](node-random) - a value field from a random draw instead of an image.
- [Field-aware nodes](field-nodes): which inputs can read a field | [The halftone pipeline](pipeline)
