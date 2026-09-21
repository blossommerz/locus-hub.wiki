<!-- breadcrumb -->
[Home](Home) > The halftone pipeline

< Previous: [Phyllotaxis](phyllotaxis) | Next: [Field-aware nodes](field-nodes) >

# Image-Driven Fields

<!-- /breadcrumb -->

# The halftone pipeline

*Driving geometry from an image - Image -> Image Sample -> Graph Mapper -> a field-aware node -> Realize.*

Locus can drive geometry from an **image**, so a photo or gradient becomes a field of
varying dots, lines, or tiles - a halftone. It's a small, composable pipeline of nodes.

## The chain

1. **Image** - load a raster image into the node graph.
2. **Image Sample** - read the image's brightness (or a specific channel) into a
   **value field**: a function that returns a number for any point in space, based on
   the pixel there. It handles how the image wraps or stretches across your design.
3. **Graph Mapper** - remap those values through an editable curve (like Photoshop's
   Curves), with output min/max - so you control how brightness maps to your effect.
   It has a preview toggle for the on-canvas field ghost.
4. **A field-aware node** - feed the field into a node that accepts one (Scale, Offset,
   Circle radius, Rotate angle, Place, ...). The node samples the field **per item**,
   giving each shape a value based on where it sits.
5. **[Realize](realize)** - make the resulting field of geometry real.

## The canonical example

<p align="center"><a href="images/diagrams/pipeline-placement.png"><img src="images/diagrams/pipeline-placement.png" width="70%" alt="Modeling canvas: a soft radial-gradient image placed by its two lower-corner points labeled LL and LR, with a single small square outline at the origin"></a></p>

<p align="center"><a href="images/diagrams/pipeline-array.png"><img src="images/diagrams/pipeline-array.png" width="70%" alt="The single square arrayed into a 21 by 21 grid of squares covering the image footprint, corner points LL and LR marked"></a></p>

<p align="center"><a href="images/diagrams/pipeline-graph.png"><img src="images/diagrams/pipeline-graph.png" width="100%" alt="The node graph: referenced LL and LR points into an Image node showing the gradient thumbnail, into Image Sample; a referenced Square Region into Array; Array into Scale's geometry and the image field into Scale's scale input; Scale into a Preview, with previews also on the image and the array"></a></p>

<p align="center"><a href="images/diagrams/pipeline-result.png"><img src="images/diagrams/pipeline-result.png" width="70%" alt="The halftone result: a field of black squares, large in the bright center and tapering to tiny dots toward the dark edges, corner points LL and LR marked"></a></p>

A grid of small shapes -> **Scale** driven by an image field -> each shape sized by the
local brightness = a classic halftone. Swap Scale for Rotate or Offset and the same
image drives a different effect. Here it is end to end.

**1 - Place the image and draw the motif.** Reference two points as the image's lower corners (LL, LR), then draw one small square at the origin - the shape to repeat.

**2 - Array the square across the image.** An **Array** node fills the image's footprint with copies - here a 21x21 grid at 11 mm spacing.

**3 - The node graph.** The referenced **Square Region** feeds **Array**; the image's brightness (**Image -> Image Sample**) feeds **Scale**'s *Scale* input; **Array** feeds **Scale**'s *Geometry*. Scale samples the field per copy. (This minimal example previews each stage and skips the optional Graph Mapper.)

**4 - The result.** Each copy is scaled by the brightness under it - large where the image is bright, shrinking to nothing where it's dark. A halftone.

## Next

See [Field-aware nodes](field-nodes) for which inputs read a field.

< Previous: [Phyllotaxis](phyllotaxis) | Next: [Field-aware nodes](field-nodes) >
