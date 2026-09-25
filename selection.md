<!-- breadcrumb -->
[Home](Home) > Selecting objects

< Previous: [Constraining with Shift](constrain) | Next: [Transform tools](transform-tools) >

# Modeling - Editing

<!-- /breadcrumb -->

# Selecting objects

*Click, shift-click, and marquee-drag to select geometry, plus smart commands that pick free points and roots for you.*

## Basic selection

Click any point, edge, or shape to select it. What you pick lights up so you can
see exactly what the next command will act on.

- **Click**: select a single object, replacing whatever was selected before.
- **Shift-click**: add to (or remove from) the current selection, so you can
  build up a set of objects one at a time.
- **Marquee drag**: press on empty space and drag a box to select several
  objects at once.

The marquee behaves differently depending on which way you drag:

- **Drag to the right** (window select, shown as a solid box): selects only
  objects that fall **entirely inside** the box.
- **Drag to the left** (crossing select, shown as a dashed box): selects any
  object the box **touches**, even partially.

<p align="center"><a href="images/diagrams/node-draw-select-effect.png"><img src="images/diagrams/node-draw-select-effect.png" width="100%" alt="Marquee selection: a solid blue window box (dragged left to right) grabs only fully-enclosed objects, versus a green dashed crossing box (dragged right to left) that grabs anything it touches."></a></p>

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

Selects every free point in your construction - the hand-placed control points
you can actually drag. It deliberately skips points that are locked down by their
role: points managed by a node, derived points (like an intersection or a point
gliding on a curve), and points owned by another object (imported SVG vertices,
reference-image handles, and the like). Hidden free points are included too.

The usual reason to run it: grab all your free points at once, then scale, to
resize an entire construction in a single move.

<p align="center"><a href="images/diagrams/node-select-free-points-effect.png"><img src="images/diagrams/node-select-free-points-effect.png" width="60%" alt="A triangle built from three free points, which Select Free Points grabs (blue filled discs); a derived point inside it stays a hollow grey ring and is skipped, because its position is driven by other objects."></a></p>

### Select Roots

Start from a selection, and this walks back through each object's history to find
its **roots** - the foundational pieces everything else is built on. Two kinds
count as roots: your hand-placed free points, and any object resting directly on
imported SVG geometry (the pieces you'd target to cut a construction free from
its SVG). The SVG vertices themselves are treated as the floor and are never
selected.

Where Select Free Points grabs every free point for scaling, Select Roots grabs
only the roots reachable from the sub-tree you started with.

<p align="center"><a href="images/diagrams/selection-roots.png"><img src="images/diagrams/selection-roots.png" width="80%" alt="A construction that builds a square from two free points A and B - a large circle and perpendicular lines yield the computed points C, D, and E (blue). A smaller circle c2 (gold, the selection) sits at the end of that chain. Select Roots walks the whole history back and selects the only free points it rests on, A and B (gold); the computed points are skipped."></a></p>

### Select Parents

Selects what the current selection is built from, one step back. A segment gives
you its two end points. A circle drawn through three points gives you those three
points. A tangent line gives the point it starts from and the circle it touches. A
region gives its edges.

### Select Children

Selects what is built directly on the current selection, one step forward. Select
a point and you get the segments, circles and arcs that use it. It is the exact
reverse of Select Parents.

### One step at a time

Neither command walks the whole tree. Each run moves exactly one step, so run it
again to walk another: press Return, or right-click on blank canvas. That is how
you reach a grandparent: run Select Parents twice. Select Roots is still the way
to go all the way back in one move.

Both add to the selection rather than replacing it. What you already had stays
selected and the next step piles on top, so walking back two steps leaves you
holding the whole chain.

Like Select Roots, both reach hidden objects. The construction under a drawing is
often hidden, and a command that skipped it would give you the wrong answer rather
than a shorter one.

A group is a folder, not a dependency. Select Parents on an object does not give
you the group it sits in, and Select Children on a group does not give you its
members. The Layers panel is where that relationship lives.

Dimensions, guides and imported outline geometry have no parents. They refer to
other objects, but nothing depends on them, so Select Parents on a dimension comes
back with nothing.

When there is nothing to find, the selection is left alone and the status line
says so. Select Parents on a hand placed free point is the ordinary case: there is
nothing behind it, and that is what makes it a root.

> [!NOTE]
> Selection stays in sync everywhere. Whatever you pick on the canvas is reflected
> in the Layers panel and in the node graph, so you always see the same selection
> across the whole app.

< Previous: [Constraining with Shift](constrain) | Next: [Transform tools](transform-tools) >

## Related

- **In the node graph:** [Select Outer Edges](node-select-outer-edges) finds the perimeter of a tiled or arrayed field, ignoring every shared interior edge.
- [Mark as Seam](weld-seams): what that perimeter is usually fed into.
