<!-- breadcrumb -->
[Home](Home) › Selecting objects

‹ Previous: [Constraining with Shift](constrain) | Next: [Transform tools](transform-tools) ›

# Modeling — Editing

<!-- /breadcrumb -->

# Selecting objects

*Click, shift-click, and marquee-drag to select geometry, plus smart commands that pick free points, roots, and outer edges for you.*

## Basic selection

Click any point, edge, or shape to select it. What you pick lights up so you can
see exactly what the next command will act on.

- **Click** — select a single object, replacing whatever was selected before.
- **Shift-click** — add to (or remove from) the current selection, so you can
  build up a set of objects one at a time.
- **Marquee drag** — press on empty space and drag a box to select several
  objects at once.

The marquee behaves differently depending on which way you drag:

- **Drag to the right** (window select, shown as a solid box) — selects only
  objects that fall **entirely inside** the box.
- **Drag to the left** (crossing select, shown as a dashed box) — selects any
  object the box **touches**, even partially.

<p align="center"><a href="images/diagrams/selection-marquee.png"><img src="images/diagrams/selection-marquee.png" width="100%" alt="Two panels with the same four shapes. Left, a solid window box dragged rightward selects only the two shapes fully inside it (two selected). Right, a dashed crossing box dragged leftward also catches the circle it only partly overlaps (three selected)."></a></p>

> [!TIP]
> Use a rightward window drag when you want just the things fully enclosed, and a
> leftward crossing drag when you want to sweep up everything a loose box brushes
> against.

### Locked objects are skipped

A locked object can't be selected on the canvas. Clicking it, dragging a marquee
across it, and Select All all pass it by, so a locked background or reference
shape never gets swept into a selection you didn't mean. To get it back, unlock
it from its row in the [Layers panel](layers-panel#locking-objects).

## Smart selection commands

Beyond clicking, Locus can work out a meaningful selection for you. These live in
the Select menu and the command palette.

### Select Free Points

Selects every free point in your construction — the hand-placed control points
you can actually drag. It deliberately skips points that are locked down by their
role: points managed by a node, derived points (like an intersection or a point
gliding on a curve), and points owned by another object (imported SVG vertices,
reference-image handles, and the like). Hidden free points are included too.

The usual reason to run it: grab all your free points at once, then scale, to
resize an entire construction in a single move.

<p align="center"><a href="images/diagrams/points-kinds.png"><img src="images/diagrams/points-kinds.png" width="100%" alt="The five point kinds. Select Free Points grabs only the Free kind — the dark, draggable points; the glider and the computed points (intersection, midpoint, divide, drawn blue) are skipped, since their positions are driven by whatever defines them."></a></p>

### Select Roots

Start from a selection, and this walks back through each object's history to find
its **roots** — the foundational pieces everything else is built on. Two kinds
count as roots: your hand-placed free points, and any object resting directly on
imported SVG geometry (the pieces you'd target to cut a construction free from
its SVG). The SVG vertices themselves are treated as the floor and are never
selected.

Where Select Free Points grabs every free point for scaling, Select Roots grabs
only the roots reachable from the sub-tree you started with.

<p align="center"><a href="images/diagrams/selection-roots.png"><img src="images/diagrams/selection-roots.png" width="72%" alt="A small dependency graph: the object you selected on the right (gold), its computed intermediate points in the middle (blue), and the two foundational free points on the left highlighted gold as the selected roots — the command walks back the history to reach them."></a></p>

### Select Outer Edges

A node-graph operator that finds the **perimeter** of a tiled or arrayed field —
the outline edges around the outside, ignoring every shared interior edge. It
works after any replicator, so you can preview the outline or feed it straight
into a seam command. See [Mark as Seam](weld-seams) for that follow-up step.

> [!NOTE]
> Selection stays in sync everywhere. Whatever you pick on the canvas is reflected
> in the Layers panel and in the node graph, so you always see the same selection
> across the whole app.
