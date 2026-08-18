<!-- breadcrumb -->
[Home](Home) › The halftone pipeline

# Image-Driven Fields

<!-- /breadcrumb -->

# The halftone pipeline

*Driving geometry from an image — Image → Image Sample → Graph Mapper → a field-aware node → Realize.*

Locus can drive geometry from an **image**, so a photo or gradient becomes a field of
varying dots, lines, or tiles — a halftone. It's a small, composable pipeline of nodes.

## The chain

<p align="center"><img src="images/diagrams/pipeline.png" width="100%" alt="The halftone pipeline as a wired node graph: Image feeds Image Sample, into Graph Mapper, into Scale, into Realize, arranged left to right with typed wires"></p>

*The five nodes wired left to right — flow runs forward, each node feeding the next.*

1. **Image** — load a raster image into the node graph.
2. **Image Sample** — read the image's brightness (or a specific channel) into a
   **value field**: a function that returns a number for any point in space, based on
   the pixel there. It handles how the image wraps or stretches across your design.
3. **Graph Mapper** — remap those values through an editable curve (like Photoshop's
   Curves), with output min/max — so you control how brightness maps to your effect.
   It has a preview toggle for the on-canvas field ghost.
4. **A field-aware node** — feed the field into a node that accepts one (Scale, Offset,
   Circle radius, Rotate angle, Place, …). The node samples the field **per item**,
   giving each shape a value based on where it sits.
5. **[Realize](realize)** — make the resulting field of geometry real.

## The canonical example

A grid of small shapes → **Scale** driven by an image field → each shape sized by the
local brightness = a classic halftone. Swap Scale for Rotate or Offset and the same
image drives a different effect.

## Next

See [Field-aware nodes](field-nodes) for which inputs read a field.
