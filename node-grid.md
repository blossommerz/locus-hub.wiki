<!-- breadcrumb -->
[Home](Home) > [Primitives](nodes-primitives) > Rectangular Grid

< Previous: [Regular Polygon: Center](node-regular-polygon-center) | Next: [Oblique Grid](node-oblique-grid) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-grid.png" width="60" alt="Grid node icon">&nbsp;&nbsp;&nbsp;Rectangular Grid (node)</h1>

*A parametric rectangular lattice of points.*

<p align="center"><a href="images/diagrams/node-grid-effect.png"><img src="images/diagrams/node-grid-effect.png" width="500" alt="The Rectangular Grid node produces a Count X by Count Y lattice of points spaced by Spacing X horizontally and Spacing Y vertically. The Segments output draws the row and column lines through the lattice."></a></p>

<p align="center"><a href="images/diagrams/node-grid.png"><img src="images/diagrams/node-grid.png" width="360" alt="Grid node diagram"></a></p>

**Category:** [Primitives](nodes-primitives) | **Add menu:** Primitives > Rectangular Grid

Four numbers - two counts and two spacings - define a rectangular lattice. Each is an input **port**: it shows an editable value when nothing is wired, or it can be driven by a [Slider](node-slider) so the grid resizes live. It has **two outputs**: **Points**, the bare lattice (feed it into a [Circle: Center Radius](node-circle-center-radius) as centers, into a rectangle's corners, or on to Realize), and **Segments**, the same lattice drawn with its row and column lines.

## Inputs

- **Count X** (number): how many columns.
- **Count Y** (number): how many rows.
- **Spacing X** (number): horizontal gap between points, in **mm**.
- **Spacing Y** (number): vertical gap between points, in **mm**.
- **Lattice V1** (any): optional. Aims and anchors the lattice, see below.
- **Lattice V2** (any): optional. Read for its **length only**, never its direction.
- **Spacing Override** (boolean): take each step from its own vector's length instead of the Spacing numbers. Off by default.

## Outputs

- **Segments** (curve): the row and column lines through the lattice.
- **Points** (point): the bare lattice of points.

## Placing the lattice on a vector

Wire a vector into **Lattice V1** and the lattice moves onto it: the first point lands on the vector's start and the first axis runs along the vector, so the whole grid follows the vector as you drag it. Unwired, the lattice stays axis-aligned on the origin, which is the behavior it has always had.

**Lattice V2** is different here. Grid reads it for its length and ignores its direction, because the second axis always stays on V1's left perpendicular. That is deliberate: a Rectangular Grid cell stays a rectangle. To shear the cell into a parallelogram, use [Oblique Grid](node-oblique-grid), which reads V2's direction too.

Either vector input reads a **segment** (a to b), a **ray** (direction only), or **two points** (first to second), the same convention [Array: Directed](node-array-directed) uses.

With **Spacing Override** on, the horizontal step comes from V1's length and the vertical step from V2's length. A vector with no usable length, a ray for instance, leaves its own Spacing number standing.

> [!NOTE]
> Counts are rounded to whole numbers and floored at 1, and the total is capped at 250,000 sites, so a runaway slider cannot lock the app up.

< Previous: [Regular Polygon: Center](node-regular-polygon-center) | Next: [Oblique Grid](node-oblique-grid) >

## Related

- [Oblique Grid](node-oblique-grid): two arbitrary directions, for parallelogram, rhombic and hexagonal cells.
- [Triangular Grid](node-triangular-grid): equilateral cells from a single spacing.
