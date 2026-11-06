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

### Selecting a group takes what is inside it

Select a group and you get **what the [Layers panel](layers-panel) draws inside
it**, points included. If the panel shows points as children of a group, clicking
the group selects those points along with everything else, so a group comes away
as the whole thing the list shows.

This is not the same as Select Children, below, which follows dependency rather
than the list. A group is a folder, so Select Children on one still gives you
nothing.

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

<p align="center"><a href="images/diagrams/selection-roots.png"><img src="images/diagrams/selection-roots.png" width="70%" alt="The construction that builds a square from two free points A and B: the line between them, a perpendicular through A, a circle centered on A through B, a perpendicular at B, C where the perpendicular through A meets the circle, a perpendicular at C, and D where that meets the perpendicular at B. A segment runs from A to D and crosses the circle at E, and the small circle at the end of the chain is drawn from D out to that crossing. C, D and E are hollow blue, because they are computed and Select Roots skips them. The small circle is the selection, in red, and Select Roots has walked the whole history back to A and B, the only free points it rests on, which are red too."></a></p>

### Select Parents

Selects what the current selection is built from, one step back. A segment gives
you its two end points. A circle drawn through three points gives you those three
points. A tangent line gives the point it starts from and the circle it touches. A
region gives its edges.

### Select Children

Selects what is built directly on the current selection, one step forward. Select
a point and you get the segments, circles and arcs that use it. It is the exact
reverse of Select Parents.


<p align="center"><a href="images/diagrams/selection-parents.png"><img src="images/diagrams/selection-parents.png" width="100%" alt="Four panes of the same construction, with an arrow between each, showing Select Parents walking up the chain one press at a time. In the first only the small circle is red. In the second the two points it was drawn from, D and E, have turned red as well. In the third their own parents join: the two perpendiculars behind D, and the segment and the big circle behind E. In the fourth C, the perpendicular through A, the line, and the free points A and B are all red too. Nothing ever goes back to grey, so the last pane holds the whole chain."></a></p>

<p align="center"><a href="images/diagrams/selection-children.png"><img src="images/diagrams/selection-children.png" width="100%" alt="Four panes of the same construction, with an arrow between each, showing Select Children walking down the chain one press at a time, the reverse of Select Parents. In the first only the free point A is red. In the second everything built directly on it joins: the line, the perpendicular through A, the big circle and the segment to D. In the third the perpendiculars at B and C and the points C and D join. In the fourth E and the small circle complete it. As with Parents, each press adds and nothing is dropped."></a></p>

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

### Select by Boundary

Two rows, **Select by Boundary: Enclosed** and **Select by Boundary: Crossing**.
Both select by position rather than by kind: you give the command a closed loop,
and it keeps the objects that loop surrounds. Enclosed keeps only what lies
wholly inside. Crossing keeps everything the loop touches as well.

It runs in two phases, and the status bar carries you through them.

1. **The candidates.** Whatever is selected when you run the command becomes the
   set to be tested. With nothing selected it asks: *Nothing is selected yet.
   Select the objects to test, then press Return.*
2. **The loop.** *Now select the closed loop, with any selection tool. Return
   accepts it, Escape cancels.* Once what you have picked closes, it says so and
   tells you what Return will do: *The loop is closed. Return selects what it
   encloses*, or *touches* for Crossing.

Return finishes and reports the count. If the loop surrounds nothing you get
*Nothing was inside that loop* rather than an empty selection with no
explanation, and Escape at any point says *Select by Boundary canceled*.

**The candidates are locked out of the loop pick.** While you are choosing the
loop, the objects being tested cannot be selected by any tool, so the loop is
always made of other geometry and can never be part of its own answer. The trade
is worth knowing: a ring that is itself one of the candidates cannot be picked as
the loop, so Select All and then clicking a ring you drew is not a way to run
this. Cancel, select the candidates without that ring, and run it again.

Three things it refuses, each naming the reason rather than doing nothing:
*Nothing is selected to make a loop from*, *Those pieces do not close: there is a
gap between two ends*, and *That loop closes but encloses nothing*.

If a click during either phase could mean more than one object, the usual
**Select which** chooser opens. Escape closes the chooser and leaves the command
armed, so you can pick again; a second Escape cancels the command itself. Return
does nothing while that chooser is open, since there is no pick to accept yet.

The same test is in the node graph as [Select by
Boundary](node-select-by-boundary), where the two rows become one node with an
Enclosed switch, and where a boundary may be several separate shapes at once.

## Selecting anchors and handles

Select a [spline](splines) and **every one of its anchors fills in**, so the whole
outline can be picked up by any one of them and carried somewhere new. From there,
selection means anchors and handles rather than objects:

- **Click** an anchor and only that anchor stays selected. The click narrows the
  set, the way a click selects everywhere else in Locus.
- **Drag** and the whole set moves, and stays selected when you let go.
- **Shift-click** adds one to the selection, or takes it back out.
- **Drag a rubber-band** over several to take them all. The band takes handles
  too, which it could not do before. Inside one band **points win**: a band that
  catches any anchor contributes only anchors, and one that catches only handles
  contributes those. So Shift-banding a stretch of handles onto an anchor
  selection keeps both, while a band that clips one anchor adds just that anchor.
- **Click a span** to select the whole piece that span belongs to.

Handles select the same way, in the same selection, so a drag can start from any
member of it.

**A selection can hold anchors from more than one spline.** Shift-click reaches
across splines and a rubber band collects across all of them, and every command
below acts on the whole selection wherever its members sit. The selection color
moves down to what you picked as soon as you pick it, which is covered under
[Selection goes down a level](splines#selection-goes-down-a-level).

**With a spline selected, a drag on empty canvas is the anchor band**, not the
object marquee, so it takes two clicks on empty canvas to get back to selecting
objects: one to drop the anchor selection, one to leave spline editing. A press on
**another object** selects that object straight away, and a drag that starts **on
the curve** still reshapes it.

**Double-click** is still how you make a spline the one the Pen draws into, and
how you flip a single anchor between corner and smooth.

**Arrow keys nudge** whatever is selected by the nudge step from Preferences.
The whole ladder, in one place:

- **a plain arrow** is one step
- **Shift** is ten steps
- **Command** is a hundred steps
- **Shift plus Option** is a tenth of a step, the fine one

Option on its own is not the fine step: it moves an anchor and leaves its
handles where they are. Handles take the same step as anchors, and a handle whose anchor
is moving does not travel twice.

**Tab** selects the next point along the spline and **Shift-Tab** the previous
one. It walks **points**, so each anchor's handles are steps of their own, which
is how you reach a handle without hunting for a three pixel target: Tab onto it,
then nudge with the arrows. It needs **exactly one** point selected, since with
several there is no current point to step from, and it wraps round at the ends
rather than stopping.

**Return** flips every selected anchor between corner and smooth, each one
individually, so a second Return puts a mixed selection back as it was. With no
anchor selected, Return still repeats your last command.

**Delete** reads what is selected, in three cases:

- **Some anchors selected:** those anchors go and the span closes over the gap.
- **A whole spline selected:** the spline goes, however many outlines it has.
- **One piece selected after a cut:** that piece goes, and taking the last piece
  takes the object with it.

**Shift-Delete** breaks the spline instead: the anchor goes and so do both spans
that met there, leaving an open end on each side. It takes exactly one selected
anchor, not a handle.

A **locked** spline shows no anchors at all, so none of this reaches one. Nor does
it reach a spline left out while
[focus](spline-menu#focus-which-is-stronger-than-hiding) is on.

## Select Same

Six commands that take what you have picked and extend the selection to everything
else in the drawing that matches it in one respect. They sit together in the Select
menu and behave alike, so the differences between them are small and the shared
rules matter more.

- **Same Type** matches the kind of object. Lines, rays, circles and arcs each
  count as their own type rather than all reading as curves.
- **Same Fill Color** and **Same Stroke Color** match one color each, and only
  look at objects that can carry that color.
- **Same Radius** matches circles and arcs by radius, to four decimal places, so
  two circles built different ways still match when they really are the same size.
- **Same Source** matches everything a single Realize node made, which is how you
  grab one node-built batch out of a canvas holding several.
- **Same Style** matches the whole look at once: fill, stroke, width and dash
  together. It is the one to reach for after [Copy Style](edit-copy-style), since
  it finds exactly the set that a style swatch would have set.

### The rules all six share

**They replace the selection rather than adding to it.** This is the opposite of
Select Parents and Select Children, which pile on. Run Same Style and you are
holding the matches, not the matches plus what you started from.

**Something has to be selected first.** With nothing picked there is nothing to
match against, and the status line says so rather than selecting the whole drawing.

**A mixed selection widens the net rather than narrowing it.** Pick two objects
styled differently and Same Style finds everything matching either one. It is a
union, not an intersection, which makes "select one of each and extend" a quick way
to gather several styles at once.

**Objects that cannot carry the property are passed over.** Same Fill Color
ignores anything unfillable; Same Radius ignores everything that is not a circle or
an arc. If nothing in your selection carries the property at all, the command says
so and leaves the selection alone.

**Hidden, locked and scaffolding objects are never matched.** These commands work
on what you can see and touch, exactly like a marquee drag, which is the one real
difference from Select Roots and Select Parents: those two deliberately reach into
hidden construction, and these six deliberately do not.

> [!NOTE]
> Selection stays in sync everywhere. Whatever you pick on the canvas is reflected
> in the Layers panel and in the node graph, so you always see the same selection
> across the whole app.

< Previous: [Constraining with Shift](constrain) | Next: [Transform tools](transform-tools) >

## Related

- [Splines](splines): what the marks and colors on the overlay mean.
- [The spline menu](spline-menu): the commands that act on a selected anchor.
- **In the node graph:** [Select Outer Edges](node-select-outer-edges) finds the perimeter of a tiled or arrayed field, ignoring every shared interior edge.
- [Mark as Seam](weld-seams): what that perimeter is usually fed into.
