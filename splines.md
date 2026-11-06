<!-- breadcrumb -->
[Home](Home) > Splines

< Previous: [Rectangles & squares](rectangles) | Next: [The spline menu](spline-menu) >

# Modeling - Drawing

<!-- /breadcrumb -->

# Splines

*A freehand curve made of anchors and handles, drawn with the Pen and edited directly on the canvas.*

> [!IMPORTANT]
> **Under construction.** Splines are new and this page describes work in
> progress. Nothing here is a promise about the finished feature.

## Anchors are on the curve

A spline is a chain of **anchors** with **handles**. The anchors sit **on** the
curve, always. The handles sit off it and shape the curve between them.

There are no off-curve control points to chase. Every point you can grab is
either on the curve or a handle belonging to an anchor that is.

The curve between two anchors is a **span**. One connected run of anchors is a
**piece**, and a spline can have several.

## Corner and smooth

<p align="center"><a href="images/diagrams/spline-anchor-anatomy.png"><img src="images/diagrams/spline-anchor-anatomy.png" width="100%" alt="Three panels. First, a curve through four anchors: a filled arrowhead marking the spline's first point, a square anchor labeled corner where a straight run meets a curve at an angle, and a circle anchor labeled smooth, which shows its two handles and passes through without a crease. Second, two smooth anchors one above the other: the upper one's two handles hollow and labeled derived, the lower one's two handles filled and labeled explicit. Third, two curves: in the first an anchor is filled gold and labeled selected while its neighbor is hollow, in the second two handle knobs on different anchors are filled gold, labeled two handles selected."></a></p>

Every anchor is one kind or the other, and the shape on screen says which:

- A **square** is a **corner**. The curve may turn however it likes there.
- A **circle** is **smooth**. The two handles stay in line through the anchor, so
  the curve runs through without a crease.
- A filled **arrowhead** marks the spline's **start**, its point sitting on the
  first anchor. See [What each end tells you](splines#what-each-end-tells-you).

**Double-click an anchor** to change one into the other.

Shape carries the kind, deliberately. No color is used for it, because color on
this overlay means something else: a filled anchor is selected and a hollow one
is not.

## What each end tells you

<p align="center"><a href="images/diagrams/spline-end-marks.png"><img src="images/diagrams/spline-end-marks.png" width="100%" alt="Two panels. In the first, an open spline running through four anchors, two squares and two circles; a solid arrowhead sits with its point on the first anchor, aimed along the curve, labeled start, and at the far anchor a short bar crosses the curve through the anchor, labeled loose end. In the second, a closed spline drawn as a ring of four circular anchors; the same arrowhead sits on the top anchor, labeled start, and the other three carry no mark."></a></p>

The two ends of a spline are not interchangeable, and each one says which it is.

- The **start** carries a filled **arrowhead**, its point on the first anchor and
  its body behind, aimed the way the spline runs. An open spline has one and so
  does a closed one, so a finished outline still reports where it begins and
  which way round it goes.
- A **loose end** carries a short **bar** straight through the anchor, across the
  direction of travel. Only an open spline has one, and only at the far end: the
  start says start, the other end says loose.

Closing a spline takes the bar away and leaves the arrowhead. Which anchor the
arrowhead sits on is what an export writes first, and on a closed outline you can
move it with **Make Anchor First** from [the spline menu](spline-menu).

Both marks are drawn in the interface slate, never in the selection color.
Neither of them means selected.

## Handles the app works out for you

A handle is either derived or explicit, and you can tell at a glance:

- **Hollow** is **derived**. The app computes it from the anchor's two
  neighbors, so it re-curves whenever a neighbor moves.
- **Filled** is **explicit**. It stays exactly where it was put.

Both handles of an anchor share one state. Drag either one and the pair becomes
explicit together.

Gold is no part of this. Gold means **selected**, for an anchor and for a handle
alike.

**Dragging a handle is what makes it explicit.** Until then the app is deciding.

The rule it decides by is worth knowing, because it is why a spline here behaves
like compass work rather than like a tension slider: through any three
consecutive anchors, the curve follows **the circle through those three points**.
A circle is the same object the rest of Locus is built out of, and the only
number involved is a handle length.

## Asking for the handles back

Toggling an anchor between corner and smooth **drops both of its handles**. That
surprises people, so it is worth saying plainly: it is not a side effect, it is
how you ask for the handles to be computed again.

One more case where the app corrects itself. Move both handles of a smooth
anchor so they are no longer in line through it, and the anchor becomes a
corner. The label never sits over a visible kink.

**An anchor that arrives out of line is brought into line instead.** Where a
spline comes in as stored data rather than from a drag, a smooth anchor whose
handles are not in line is made collinear: the handles move and the label
stays. It is the same rule reached from the other side, since smooth means in
line through the anchor. A drawing made before this has it applied the first
time it goes through [Mirror](transform-mirror), or a compound in it is
[released](edit-compound-paths), so a shape whose stored kink was wide enough
to see will visibly settle at that moment.

## Selection goes down a level

<p align="center"><a href="images/diagrams/spline-selection-states.png"><img src="images/diagrams/spline-selection-states.png" width="100%" alt="Three panels showing the same two splines, each spline three anchors with a pair of handles on its middle anchor. In the first both curves are drawn gold and every anchor is hollow, labeled two splines selected. In the second both curves are dark and the middle anchor of the upper spline is filled gold, labeled one anchor selected. In the third both curves are dark and the middle anchor of each spline is filled gold, labeled anchors on both."></a></p>

**Anchors appear on every selected spline.** Select one and its anchors are there
to grab. You do not have to open it for editing first to see them.

A selection can hold anchors from **more than one spline**. Shift-click adds
across splines, a rubber band collects across all of them, and dragging, nudging
and Delete act on every member wherever it sits.

**A run of anchors can be cut, copied and pasted.** Pick a run and cut or copy
it; the handles come across as they were, so what you paste has the shape it had
rather than a straightened version of it.

**Delete says what it will refit.** Taking an anchor out leaves its neighbors to
carry the curve between them, and the window names the spans that will be
refitted before the key does anything.

**The moment an anchor or a handle is selected, no spline is drawn selected.**
Gold moves down with the selection, onto the anchors, handles and pieces you
picked, and both splines go back to their ordinary stroke. Select a spline and
gold still means that spline; it is the first anchor click that spends it. With
nothing picked at the anchor level, a selected spline looks selected as it always
did.

Two things sit outside this. An imported path has no anchors and cannot take part
in any of it, so it keeps its selection color throughout. A **locked** spline
shows no anchors at all, selected or not.

## Booleans on splines

**Select two or more closed splines and the Booleans panel in the tool sidebar
has four buttons.** With anything else selected it says so rather than offering
them: *"Select two or more closed splines to use the booleans."*

- **Union** is one spline covering everything the selected splines cover.
- **Intersect** is one spline covering only what all of them share.
- **Difference** is the first spline you selected with the others taken out of it.
- **Split** divides the selected splines against each other into every face they
  make, and hands them back as a group of separate splines.

**Three of the four stay live.** Union, Intersect and Difference are results that
track what they were built from, so editing an input changes the result, and
[Flatten](flatten) is what commits one when you want it fixed. **Split is a
one-shot**: it bakes, and the way to redo it is to run it again. Either way the
splines you started with are hidden rather than deleted.

**Difference is the one that reads your selection order.** It takes the spline
you selected first as the base and removes the rest from it. Nothing else in the
set cares which you picked first.

**Shapes meant to touch are welded before a boolean reads them.** Two shapes
drawn to share an edge, whose shared points sit a hair apart, used to come back
from a union as one shape with a seam down the middle. They come back as one
shape now. The tolerance scales with the size of what is being combined, so a
small piece and a large panel are both read sensibly.

**A result keeps the ink of whatever was in front.** Difference keeps the base
spline's style, Union and Intersect keep the topmost, and Split gives every face
the style of whatever was in front of it.

**These are not the region booleans.** [Regions and booleans](regions-booleans)
has a set of its own that works on regions. Any object can be converted to a
spline, so the spline set is the general one.

## What a spline is not, yet

A spline has **no construction points of its own**. It adds nothing to Select
Free Points, and nothing else in the drawing can attach to it: no crossing with
a spline, no point riding along one, no tangent at a point on one.

[Align and Distribute](align-distribute) do reach a spline, working within one
spline on its pieces.

## Related

- [The Pen](draw-pen): how a spline gets drawn.
- [The spline menu](spline-menu): the commands that edit one, and where to find them.
- [Convert to Spline](edit-convert-to-spline): making an editable spline from an import, a circle, a region or an arc.
- [Selecting objects](selection): selecting anchors and handles, across one spline or several.
- [Regions and booleans](regions-booleans): the other boolean set, the one that works on regions.
- [The Layers panel](layers-panel): how a spline and a path are told apart in the list.

< Previous: [Rectangles & squares](rectangles) | Next: [The spline menu](spline-menu) >
