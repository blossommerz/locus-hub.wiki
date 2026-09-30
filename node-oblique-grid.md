<!-- breadcrumb -->
[Home](Home) > [Primitives](nodes-primitives) > Oblique Grid

< Previous: [Rectangular Grid](node-grid) | Next: [Triangular Grid](node-triangular-grid) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-oblique-grid.png" width="60" alt="Oblique Grid node icon">&nbsp;&nbsp;&nbsp;Oblique Grid (node)</h1>

*A lattice on two arbitrary directions: parallelogram, rhombic or hexagonal cells.*

<p align="center"><a href="images/diagrams/node-oblique-grid.png"><img src="images/diagrams/node-oblique-grid.png" width="360" alt="Oblique Grid node diagram"></a></p>

**Category:** [Primitives](nodes-primitives) | **Add menu:** Primitives > Oblique Grid

Where [Rectangular Grid](node-grid) steps along X and Y, Oblique Grid steps along two directions you choose. The angle between those two directions is what shapes the cell: 90 degrees gives a rectangular lattice, 60 gives the rhombic one that underlies hexagonal patterns, and anything else shears the cell into a general parallelogram.

With both vector inputs unwired it behaves exactly like Grid: axis 1 is +X, axis 2 is perpendicular to it, and the lattice is centered on the origin. Wire the vectors in and the lattice tilts to follow them.

## Inputs

- **Count 1** (number): how many lattice sites along axis 1. Default 4.
- **Count 2** (number): how many along axis 2. Default 4.
- **Spacing 1** (number): the step along axis 1, in **mm**. Default 10.
- **Spacing 2** (number): the step along axis 2, in **mm**. Default 10.
- **Lattice V1** (any): the first lattice vector. It does two jobs, see below.
- **Lattice V2** (any): the second lattice vector. Direction only.
- **Spacing Override** (boolean): take each step from its own vector's length instead of the Spacing numbers. Off by default.

## Outputs

- **Segments** (curve): the lattice lines along both axes.
- **Points** (point): the bare lattice of points.

Both outputs are live at once, so you can take **Points** as centers for circles, **Segments** to draw the lattice itself, or both from the same node.

## Lattice V1 does two jobs

**Lattice V1** aims axis 1 **and** anchors the lattice: the vector's start point becomes the lattice origin, so the whole grid follows the vector when you drag it.

**Lattice V2** only aims axis 2. Its position is ignored.

A V2 that is parallel or antiparallel to V1 encloses no area, and the lattice would collapse onto a line, so in that case the node falls back to the perpendicular. That is the same lattice you get with V2 unwired.

## What counts as a vector

Either vector input reads the same three forms, the same convention [Array: Directed](node-array-directed) and [Triangular Grid](node-triangular-grid) use:

- a **segment**, read from a to b,
- a **ray**, which carries a direction but no length,
- or **two points**, read first to second.

## Spacing Override

Off, the **Spacing 1** and **Spacing 2** numbers set the steps. On, each axis steps by the **length of its own vector** and the Spacing numbers are ignored. A ray has a direction but no length, so a ray leaves its Spacing number standing even with the override on.

> [!NOTE]
> Counts are rounded to whole numbers and floored at 1, and the total is capped at 250,000 sites, so a runaway slider cannot lock the app up.

< Previous: [Rectangular Grid](node-grid) | Next: [Triangular Grid](node-triangular-grid) >

## Related

- [Rectangular Grid](node-grid): the rectangular case, and what this node reduces to with no vectors wired.
- [Triangular Grid](node-triangular-grid): one vector, equilateral stagger.
- [Array: Directed](node-array-directed): the same two-vector idea, but copying geometry rather than making points.
- [The 17 wallpaper groups](wallpaper-groups) | [Primitive nodes](nodes-primitives)
