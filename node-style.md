<!-- breadcrumb -->
[Home](Home) > [Display](nodes-display) > Style

< Previous: [Display](nodes-display) | Next: [Preview](node-preview) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-style.png" width="60" alt="Style node icon">&nbsp;&nbsp;&nbsp;Style (node)</h1>

*Stamp Fill / Stroke / Stroke width onto geometry; it rides along through transforms and materializes with the shape in the model (Stroke width 0 = no stroke).*

<p align="center"><a href="images/diagrams/node-style-effect.png"><img src="images/diagrams/node-style-effect.png" width="560" alt="Style effect: a plain white-filled polygon becomes a gold-filled, terracotta-outlined shape, with the Fill, Stroke, and Stroke W inputs called out on the styled result."></a></p>

<p align="center"><a href="images/diagrams/node-style.png"><img src="images/diagrams/node-style.png" width="334" alt="Style node diagram"></a></p>

**Category:** [Display](nodes-display) | **Add menu:** Display > Style


## Inputs

- **Geometry** (any): the shape to stamp the style onto.
- **Fill** (colour): tints the region's interior. A colour with less than full opacity (its Alpha in the [Color](node-color) node's picker) renders translucent. Accepts a **list** of colours, see below.
- **Stroke** (colour): colours the outline or open curve. Same alpha behaviour as Fill: a translucent stroke colour renders translucent. Accepts a **list** of colours too.
- **Stroke W** (any): the stroke width in mm; 0 = no stroke. A number for every object, a value field to set each object's width by where it sits, or a **list** (one width per object), see below.
- **Dash** (number): the dash length in mm; 0 leaves it undashed.
- **Gap** (number): the gap length in mm between dashes.

## Outputs

- **Geometry** (any): the same geometry with the style attached.

## Painting with a colour list

**Fill** and **Stroke** each take either one colour or a **list** of colours. A single colour behaves as it always has: every item gets it.

A list maps across the geometry's items instead. Each region or contour takes the colour at its own index, and the list **cycles** when there are more items than colours, so a list of three colours paints a twelve-item collection in a repeating run of three.

Build the list with [Collect](node-collect): wire several [Color](node-color) nodes into it and the result is a colour list ready to wire straight into Fill. For a colour that varies per item rather than in a fixed cycle, index the list with [Item at Index](node-item-at-index) driven by a per-item index.

## The Stroke W input - number, field or list

- **A number**: one stroke width for every object, as before.
- **A value field**: each object gets its own width, read from the field once at the object's centre - so a tiling under an [Image Sample](node-image-sample) field (through a [Graph Mapper](node-graph-mapper) if you want to shape the response) draws each tile with a line weight that follows the image's tone at that spot. A region with holes is one object and gets one width. A ray reads the field at its start point; a dimension at its first point. A negative field value gives width 0, never a negative stroke.
- **A list**: each object takes the width at its own index. Unlike a colour list, a width list does not cycle: objects past the end of a short list get width 0 (no stroke), and extra values are ignored.

< Previous: [Display](nodes-display) | Next: [Preview](node-preview) >
