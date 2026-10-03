<!-- breadcrumb -->
[Home](Home) > [Primitives](nodes-primitives) > Circle: Center Radius

< Previous: [Circle: Center Point](node-circle-center-point) | Next: [Circle: Apollonius](node-circle-tangent) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-circle-center-radius.png" width="60" alt="Circle: Center Radius node icon">&nbsp;&nbsp;&nbsp;Circle: Center Radius (node)</h1>

*A circle at each center; radius from a number, an arc/circle's radius, or a segment's length; or wire a value Field into Radius for per-circle image-driven halftones.*

<p align="center"><a href="images/diagrams/node-circle-center-radius.png"><img src="images/diagrams/node-circle-center-radius.png" width="334" alt="Circle: Center Radius node diagram"></a></p>

**Category:** [Primitives](nodes-primitives) | **Add menu:** Primitives > Circle: Center Radius


## Inputs

- **Center** (point): the center point of each circle.
- **Radius** (any): the radius in **mm** - a number, a **list** (one radius per center), a value field, or taken from another arc/circle's radius or a segment's length.

## Outputs

- **Geometry** (region): one full circle per center, each its **own region**. Overlapping circles stay separate shapes, not even-odd cut-outs.

## The Radius input

The **Radius** socket is typed *any*, so it takes on the color and shape of whatever you connect - and the node reads a radius from each type in its own way.

### A number

<p align="center"><a href="images/diagrams/node-circle-radius-number.png"><img src="images/diagrams/node-circle-radius-number.png" width="380" alt="Radius from a number"></a></p>

Wire in a number - typed into the Radius value, or fed from a [Slider](node-slider), [Number](node-number), or [Math](node-math) node. Every center gets a circle of exactly that radius.

### A circle

<p align="center"><a href="images/diagrams/node-circle-radius-circle.png"><img src="images/diagrams/node-circle-radius-circle.png" width="380" alt="Radius from a circle"></a></p>

Wire in another circle (a *region*). The node reads that circle's exact radius and reuses it - read directly, never measured or sampled - so many circles can all match one master.

### An arc or a segment

<p align="center"><a href="images/diagrams/node-circle-radius-curve.png"><img src="images/diagrams/node-circle-radius-curve.png" width="380" alt="Radius from an arc or segment"></a></p>

Wire in a *curve*. From an **arc** the node takes the arc's radius; from a straight **segment** it takes the segment's length. Either way, that distance becomes the radius.

### Two or more points

<p align="center"><a href="images/diagrams/node-circle-radius-points.png"><img src="images/diagrams/node-circle-radius-points.png" width="380" alt="Radius from two or more points"></a></p>

Wire in a list of *points*. With two points the node uses the distance between them; with three or more it uses their average distance from the centroid - a mean radius.

### A value field

<p align="center"><a href="images/diagrams/node-circle-radius-field.png"><img src="images/diagrams/node-circle-radius-field.png" width="380" alt="Radius from a value field"></a></p>

Wire in a value *field* (for example [Image Sample](node-image-sample) -> [Graph Mapper](node-graph-mapper)). Each circle's radius is sampled from the field at its own center, so a grid of centers becomes a halftone - dots sized by local tone.

### A list of radii

Wire in a **list** of numbers and the circles take one radius each, paired with the centers index-for-index - a [Series](node-series) run through some [Math](node-math), say. This is how a [Phyllotaxis](phyllotaxis) scatter grows its florets: the sqrt -index radii that place the points also size the circles.

< Previous: [Circle: Center Point](node-circle-center-point) | Next: [Circle: Apollonius](node-circle-tangent) >

## Related

- **In the modeling view:** [Circle: Center Radius](draw-compass-circle) - draw the same circle directly on the canvas.
- [Image Sample](node-image-sample) | [Graph Mapper](node-graph-mapper) | [Random](node-random): value-field sources for the **Radius** input.
- [Field-aware nodes](field-nodes): which inputs can read a field | [The halftone pipeline](pipeline)
