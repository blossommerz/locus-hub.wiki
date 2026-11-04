<!-- breadcrumb -->
[Home](Home) > Transform tools

< Previous: [Selecting objects](selection) | Next: [The Transformations panel](transformations-panel) >

# Modeling - Editing

<!-- /breadcrumb -->

# Transform tools

*Move, scale and rotate the points a construction rests on, and everything built from them follows.*

## What actually moves

Locus does not transform objects. It transforms **points**.

A circle is not a thing you can grab and resize: it is a center and a point on its edge, and it is exactly as big as those two points say it is. The same holds for every constructed object on the canvas. So the transform commands take the **free points** in your selection and move, resize or turn those. Everything built on top re-solves and follows.

This is why the first step is almost always **Select Roots**. It walks a construction back to the foundational points it rests on and selects those, so the whole thing travels together instead of tearing apart. See [Selecting objects](selection).

Points that are not free are left alone. A midpoint, an intersection, a point riding a curve: each is worked out from something else, so there is nothing in it to move.

> [!IMPORTANT]
> **Sharing a point? Detach first.**
> Root points are often shared. Two objects built on the same free point both move when it moves, and no transform can take one without the other. When that is not what you want, select the object you want to free and run **Edit > Detach** before transforming. It copies the defining points to new free points of its own, so the object keeps its exact shape but stops depending on the points it was sharing. See [Duplicate, detach & ownership](duplicate-detach).

**A [spline](splines) is the exception that still works.** It has no free
points of its own, so the tools treat its **anchors** as the points they move,
along with any handles you placed by hand.

One refusal to know about: if any anchor of that spline is bound to a
construction point, the whole transform is refused and says so. Moving the free
anchors while the bound ones stayed where their points put them would not
transform the shape, it would deform it, and a half-moved shape is worse than a
refusal you can act on. Move or unbind the driving points instead.

## The Transform menu

<p align="center"><a href="images/diagrams/transform-tools.png"><img src="images/diagrams/transform-tools.png" width="100%" alt="The four canvas transform tools, each on an L-shaped motif. Move: the source dragged along a vector into a moved copy. Scale: a resized copy grown from a center along projection rays. Rotate: the original at 9 o'clock swept clockwise about a center into a rotated copy. Mirror: a reflected copy across a mirror line, its handedness flipped. In each the source is neutral, the result blue, and the tool's control (vector, center, arc, axis) in grey."></a></p>

Four commands, all with the same shape: **Move**, **Scale**, **Rotate**, and **Scale & Rotate**. Each asks for a **center** to work around, then a **reference** point, then a **handle** you drag:

- **Move**: shift the selected points by the amount you drag. Nothing resizes, nothing turns.
- **Scale**: resize around the center. How far the handle sits from the center, against the reference, sets the factor.
- **Rotate**: turn around the center, by the angle from the reference to the handle.
- **Scale & Rotate**: both at once, sized and turned so the reference lands exactly on the handle.

You can type exact values instead of dragging. Press a number key during the flow to open a value box: dx and dy for Move, a factor for Scale, degrees for Rotate, or a factor and an angle for Scale & Rotate.

> [!NOTE]
> Rotation counts **positive degrees as clockwise** on screen.

While you drag, Locus draws the operation: a vector for Move, a circle and line for Scale, spokes and an arc for Rotate. Reference and handle clicks snap in all the same ways a point does. See [Snapping while you draw](canvas#snapping-while-you-draw).

## Why the construction survives

<p align="center"><a href="images/diagrams/transform-assoc.png"><img src="images/diagrams/transform-assoc.png" width="90%" alt="A mirror as a live construction. Before: an original L and its mirror copy across the axis. After editing the original - its vertical prong drawn twice as tall - the mirror copy updates to match automatically. The copy follows the source."></a></p>

Moving a root point is not an edit to the objects standing on it. Those objects never stored a position of their own: each one remembers how it was defined, so when the points underneath move, it works itself out again and lands where it belongs.

That is what keeps a whole motif intact while you drag a single point, and why transforming a point something else depends on never breaks the dependency.

> [!TIP]
> Rough a motif in, then keep refining it by dragging its root points. Everything built on them follows along, however deep the construction goes.

## Picked anchors are what it acts on

A spline is the exception to everything above, because its anchors are not construction points and can be picked one at a time.

**With anchors picked, a transform acts on those anchors**, not on the whole object. That is the difference between scaling a letter and scaling its terminal. With nothing picked within the spline it acts on the object, exactly as it always did.

[The Transformations panel](transformations-panel) types the same transforms as numbers, and [Show Bounding Box](view-show-bounding-box) gives a picked set of anchors handles to drag.

## Mirror is different

**Mirror** lives in the **Construct** menu, not here, and it is the one command in this family that really does act on an object rather than on points. Select the objects to reflect plus a line, segment or ray to use as the axis, then run Mirror. If a single infinite line is selected that is the axis; otherwise the last line you selected is used.

It builds a **live mirror image** of the same kind: segments stay segments, arcs stay arcs, circles keep their radius, groups reflect their members. Edit the original and the reflection follows. Delete the original, or the axis, and the reflection goes with it.

## Not the same as node-graph arrays

Don't confuse these with the array nodes in the node graph, which stamp out many copies on a grid:

- **Array**: a plain orthogonal grid: a count and spacing in X and Y.
- **Array: Directed**: tiles along two arbitrary directions instead of straight rows and columns, for sheared, oblique, hexagonal, or centered lattices. It also offers a **Deskew** option to keep a slanted lattice from leaning, so the overall block trends rectangular while every cell still lands exactly on the lattice.

Reach for the Transform menu when you want to shift the points a drawing rests on and have everything follow; reach for the array nodes when you want a field of repeats. See the [node graph](node-library) for arrays.

< Previous: [Selecting objects](selection) | Next: [The Transformations panel](transformations-panel) >
