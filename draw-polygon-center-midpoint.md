<!-- breadcrumb -->
[Home](Home) > [Draw](menu-draw) > Regular Polygon: Center, Edge Midpoint

< Previous: [Regular Polygon: Center, Vertex](draw-polygon-center-vertex) | Next: [Dimension: Linear](draw-dimension) >

# Modeling Menus

<!-- /breadcrumb -->

<h1>Regular Polygon: Center, Edge Midpoint (tool)</h1>

*A regular polygon around a center, sized out to the middle of a side.*

<p align="center"><a href="images/diagrams/node-draw-polygon-center-midpoint-effect.png"><img src="images/diagrams/node-draw-polygon-center-midpoint-effect.png" width="400" alt="A hexagon around a clicked center, sized out to the middle of a side, with a dashed circle touching the sides and every corner drawn as a hollow ring."></a></p>

**Menu:** Draw > Regular Polygon: Center, Edge Midpoint  |  **In depth:** [Rectangles & squares](rectangles)

The tool asks how many sides first, then takes the center and the middle of one side. The distance between them is the apothem - the reach from the middle to a flat rather than to a point.

CAD calls this *circumscribed*, meaning the polygon sits outside a circle that touches its sides. The button says what you click instead: those words describe a circle you cannot see, and this one - the *circumscribed* case - has the smaller radius of the two, which is the opposite of how the name reads.

Use it when what matters is how wide the shape is across its flats: a nut, a tile that has to meet its neighbours edge to edge, a piece cut to a given width.

## The difference from the other center tool

[Regular Polygon: Center, Vertex](draw-polygon-center-vertex) takes the same two clicks and reads the second one as a corner. A corner is further out than a side's middle, so the same two points give a **larger** polygon here than they do there.

## What it keeps live

The center and the point you clicked stay yours. Every corner is derived from them - none of them is the point you clicked, since that one sits on a side rather than at a corner - so dragging either driver keeps the shape regular.

## Which side counts are exact

Compass and straightedge can divide a circle into *n* equal parts only for certain *n*: 3, 4, 5, 6, 8, 10, 12, 15, 16, 17, 20, 24 and so on. Seven, nine, eleven, thirteen, fourteen and eighteen are not among them. This tool places corners by angle, so it will draw any count from 3 up.

< Previous: [Regular Polygon: Center, Vertex](draw-polygon-center-vertex) | Next: [Dimension: Linear](draw-dimension) >

## Related

- [Regular Polygon: Center, Vertex](draw-polygon-center-vertex) - the same two clicks, read as a corner.
- [Regular Polygon: Edge](draw-polygon-edge) - build from the first side instead.
