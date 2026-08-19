<!-- breadcrumb -->
<table width="100%"><tr>
<td align="left" width="100%">

[Home](Home) › Transform tools

</td>
<td align="right" nowrap>

‹ Previous: [Selecting objects](selection) | Next: [Duplicate, detach & ownership](duplicate-detach) ›

</td>
</tr></table>

# Modeling — Editing

<!-- /breadcrumb -->

# Transform tools

*Move, rotate, scale, and mirror whole objects as live constructions — so editing the source updates the result.*

## The Transform menu

The Transform menu holds four ways to reshape an object directly on the canvas:
**Move**, **Scale**, **Rotate**, and **Mirror** (reflect). Each one takes an
existing object — or a whole group — and produces a live, same-kind result.

<p align="center"><img src="images/diagrams/transform-tools.png" width="100%" alt="The four canvas transform tools, each on an L-shaped motif. Move: the source dragged along a vector into a moved copy. Scale: a resized copy grown from a center along projection rays. Rotate: the original at 9 o'clock swept clockwise about a center into a rotated copy. Mirror: a reflected copy across a mirror line, its handedness flipped. In each the source is neutral, the result accent, and the tool's control (vector, center, arc, axis) in grey."></p>

Before transforming, select the points you want to act on. Running **Select
Roots** first is the usual setup: it grabs the foundational points so the whole
construction moves together while everything built on top stays connected. See
[Selecting objects](selection).

### Move, Scale, Rotate

These three share one interaction. You pick a **center** to work around, then a
**reference** point, then drag a **handle**:

- **Move** — slide the selection by the amount you drag, no resizing or turning.
- **Scale** — resize around the center; how far the handle sits from the center
  versus the reference sets the factor.
- **Rotate** — spin around the center by the angle between the reference and the
  handle.

You can also type exact values. Press a number key during the flow to open a
value box — a factor for scale, degrees for rotate, or an offset for move — and
apply it precisely.

> [!NOTE]
> Rotation counts **positive degrees as clockwise** on screen.

While you drag, Locus draws feedback for the operation: a circle and line for
scale, spokes and an arc for rotate, a vector for move. Reference and handle
clicks snap to intersections and onto nearby curves.

### Mirror (reflect)

Mirror reflects a whole object across an axis into a **live mirror image** of the
same kind — segments stay segments, arcs stay arcs, circles keep their radius,
and groups reflect their members. It's a selection command: select the object(s)
to reflect plus one line, segment, or ray to use as the mirror axis, then run
Mirror. If a single infinite line is selected, that's the axis; otherwise the
last line you selected is used.

## These are associative constructions

<p align="center"><img src="images/diagrams/transform-assoc.png" width="90%" alt="A mirror as a live construction. Before: an original L and its mirror copy across the axis. After editing the original — its vertical prong drawn twice as tall — the mirror copy updates to match automatically. The copy follows the source."></p>

The key thing about the Transform menu: every result stays **linked to its
source**. If you go back and move, resize, or edit the original, the transformed
copy updates to match automatically. Delete the source (or the axis, for a
mirror) and the result goes with it. This is what makes these true
constructions rather than one-time edits.

> [!TIP]
> Because the link is live, you can rough in a motif, mirror or array it, and then
> keep refining the original — the whole arrangement follows along.

## Not the same as node-graph arrays

Don't confuse these construction transforms with the array nodes in the node
graph, which stamp out many copies on a grid:

- **Array** — a plain orthogonal grid: a count and spacing in X and Y.
- **Array: Directed** — tiles along two arbitrary directions instead of straight
  rows and columns, for sheared, oblique, hexagonal, or centered lattices. It
  also offers an **Upright** option to keep a slanted lattice from leaning, so
  the overall block trends rectangular while every cell still lands exactly on
  the lattice.

Reach for the Transform menu when you want to move or reflect a specific object
and have edits follow; reach for the array nodes when you want a field of
repeats. See the [node graph](node-library) for arrays.
