<!-- breadcrumb -->
[Home](Home) > [Draw](menu-draw) > Regular Polygon: Edge

< Previous: [Square](draw-square) | Next: [Regular Polygon: Center, Vertex](draw-polygon-center-vertex) >

# Modeling Menus

<!-- /breadcrumb -->

<h1>Regular Polygon: Edge (tool)</h1>

*A regular polygon whose first side is the two points you click.*

<p align="center"><a href="images/diagrams/node-draw-polygon-edge-effect.png"><img src="images/diagrams/node-draw-polygon-edge-effect.png" width="400" alt="A hexagon whose first side is the two clicked points, with the corners the tool works out drawn as hollow rings and an equal-length tick on every side."></a></p>

**Menu:** Draw > Regular Polygon: Edge  |  **In depth:** [Rectangles & squares](rectangles)

The tool asks how many sides first, then takes two points - or one selected segment - as the first edge. Every other corner follows from those two, so the second click finishes the shape.

It remembers the side count between runs. A pattern is usually several polygons of the same kind, and re-typing 8 for every octagon is the wrong default.

The body is built on the same side of that edge as [Square](draw-square) and [Rectangle: Directed](draw-rect-directed) extrude to, so a square and a hexagon drawn on the same edge land together instead of opposite ways.

## What it keeps live

The points you clicked stay yours. Every corner the tool invents is derived from them, so dragging either driver keeps the shape regular rather than shearing it - a polygon stays a polygon after the first drag, which free copies of the corners would not.

## Which side counts are exact

Compass and straightedge can divide a circle into *n* equal parts only for certain *n*: 3, 4, 5, 6, 8, 10, 12, 15, 16, 17, 20, 24 and so on - powers of two times a product of *distinct* Fermat primes (3, 5, 17, 257, 65537). Seven, nine, eleven, thirteen, fourteen and eighteen are not among them. Nine is the surprising one: three is constructible, but nine repeats that prime rather than combining distinct ones.

This tool places corners by angle, so it will draw any count from 3 up, constructible or not. [Point: Divide](construct-divide) already works the same way when it divides an arc.

< Previous: [Square](draw-square) | Next: [Regular Polygon: Center, Vertex](draw-polygon-center-vertex) >

## Related

- [Regular Polygon: Center, Vertex](draw-polygon-center-vertex) - size it from the center out to a corner.
- [Regular Polygon: Center, Edge Midpoint](draw-polygon-center-midpoint) - size it from the center out to a flat.
- [Square](draw-square) - the four-sided case, from two adjacent corners.
