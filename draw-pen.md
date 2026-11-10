<!-- breadcrumb -->
[Home](Home) > [Draw](menu-draw) > Pen

< Previous: [Point](draw-point) | Next: [Segment](draw-segment) >

# Modeling Menus

<!-- /breadcrumb -->

# Pen (tool)

*Draw a spline by placing anchors, and insert anchors into one that is already there.*

**Menu:** Draw > Pen  |  **In depth:** [Splines](splines)

> [!IMPORTANT]
> **Under construction.** The Pen is new and this page describes work in
> progress. Nothing here is a promise about the finished feature.

## Drawing one

<p align="center"><a href="images/diagrams/pen-gestures.png"><img src="images/diagrams/pen-gestures.png" width="560" alt="Four rows, one Pen gesture each. First, a click places a square corner anchor and the span to it runs straight. Second, a drag pulls out a round smooth anchor whose two handles open symmetrically, with an arrow along the drag. Third, an existing span runs from a triangular first point to a smooth end anchor with a long handle; a click partway along it inserts a new anchor there, which carries its own handles. Fourth, the same span with shift held: the anchor lands at the top of the arch instead, on a dashed line marked Y max."></a></p>

- **Click** places a **corner** anchor.
- **Click and drag** pulls out a **smooth** anchor, its two handles opening symmetrically as you drag.
- **Click the first anchor** to close the shape. It takes more than two anchors to close, since two would double back on themselves. Closing no longer finishes the spline: see below.
- **Escape** finishes the spline, open or closed.

A spline of one anchor is not kept. If you place a single anchor and finish, the
click is treated as one you changed your mind about and nothing is left behind.

**Shift while placing** constrains the direction from the previous anchor, the
same as it does everywhere else in Locus. The anchor also lands on geometry that
the locked direction runs into near the cursor, so a constrained span ends on
the line it meets rather than a hair off it.

## The Pen keeps its spline after a shape closes

Closing a shape used to finish it, so the next click always started a separate
spline and every closed figure was necessarily its own object. It does not work
that way now.

After a shape closes, the Pen stays on that spline, and the status bar says so:

> Sub-spline closed. Click to start another, or press Escape to finish this spline.

- **A click in open space starts another sub-spline of the same spline.** That is
  how you draw a hole with the Pen alone: the outer ring, then the inner one,
  without either command on the [compound paths](edit-compound-paths) page.
- **Escape finishes the spline.** The click after that starts a new one.
- **Two gestures still win over this.** Clicking an existing spline inserts an
  anchor on it, and clicking a loose end carries that spline on. The new behavior
  is what a click in **open space** means while the Pen is still holding a
  spline.
- **Three things let the spline go:** Escape, clicking another spline to insert
  an anchor on it, and Undo or Redo. The held spline never survives you moving on
  to something else.

## Inserting into a spline that exists

Hover an existing spline with the Pen and a dot appears on the curve, with the
span under it picked out. That is where the anchor would go.

- **Click the span** to insert an anchor there. **The curve does not move.** The new anchor is selected and the spline is left open for editing.
- **Shift-click the span** inserts at the nearest place the curve **turns around in x or y, or changes which way it bends**, instead. An anchor at either is what makes a
  shape's bounding box tight and its outline predictable under offset and export. On a straight span, or a curve with neither, it falls back to the cursor.

**The Pen will not place an anchor on top of one that is already there.** Every
span ends at an anchor, so the ends of one are always within reach of the cursor,
and a click there used to leave two anchors a fraction of a millimeter apart. The
drawing looks right and the duplicate surfaces later as a kink that will not
smooth. Inside grabbing distance of an anchor, the anchor wins and no insertion is
offered.

**Click a loose end and the spline carries on from there**, rather than starting a
new one on top of it. The bar across an open end is what tells you where that is:
see [What each end tells you](splines#what-each-end-tells-you). A loose end on a
spline that [focus](spline-menu#focus-which-is-stronger-than-hiding) has left out
is not offered, the same as an insertion is not.

The hint only lights up on a spline the Pen can actually insert into, so a
locked object, or an import that has not been converted, will not offer one.
A spline left out by [focus](spline-menu#focus-which-is-stronger-than-hiding) will
not offer one either.

### What the cursor tells you

<p align="center"><a href="images/diagrams/pen-badges.png"><img src="images/diagrams/pen-badges.png" width="100%" alt="Four panels, each a curve with a pointer arrow on it and a small slate glyph just above and to the right of the pointer. First, an arch between a square anchor and a circular anchor, the pointer partway along it beside a plus, labeled insert. Second, the same arch with the pointer at its top beside a caret, labeled insert at an extreme. Third, an S curve with the pointer where it changes which way it bends, beside a caret, labeled insert at an inflection. Fourth, the arch again with the pointer on the square anchor beside a hollow ring and a dashed line running back to it from the far anchor, labeled close."></a></p>

The Pen raises a small mark beside the cursor saying what a click would do:

- a **plus** to insert an anchor on the curve under the cursor
- a **caret** when Shift is held, so the insertion will jump to the nearest
  extreme or inflection
- a **hollow ring** over the first anchor, when the click will close the shape

They are bare glyphs in the interface slate. There is nothing behind them, and
they are not drawn in the selection color, which means something else on this
canvas.

There is **no badge** for starting a spline, for extending one, or for grabbing an
anchor. A mark that appears every time the pointer crosses a node is noise, and
the anchor already lights up under the cursor on its own. Nothing is drawn
mid-gesture either: the badge answers what a click would do, and once the press
is down that question is settled.

The status bar says the same thing in words, which is where the case people get
wrong lives: closing a shape by clicking back on its first anchor.

## Editing with the Pen in hand

**Option-drag an anchor and its handles stay where they are.** The anchor moves
and the curve either side reshapes around it, instead of the handles traveling
along with it. A plain drag still carries them.

**Option plus an arrow key does the same from the keyboard**, one nudge step at
a time, handles staying put.

**Hold Space to see the drawing without the editor.** For as long as the key is
held, the whole editor goes away: anchors, handles, piece outlines, direction
marks, the selection color, the guides and the grid. What is closed is filled.
Let go and all of it comes back, with nothing selected or deselected by the trip.

It fills what is closed **whether or not the drawing carries a fill**, and that
is the point rather than an oversight. A fill is the thing you switch off in
order to see the anchors, so a preview that showed only what is already filled
would show least on the very shapes you are working on.

**Drop a loose end onto another and they join.** Drag the loose end of an open
spline onto another loose end and the two become **one anchor**, with no
modifier held.

- **End anchors only.** Dropping onto an anchor in the middle of a run does
  nothing, because joining there would mean cutting the run first.
- **Both ends must sit on the same construction point, or on none.** Two ends
  driven by different points cannot become one anchor, since the joined anchor
  can carry only one binding.
- **The move and the join are one undo step**, and history names it Join Ends.
- It is the **Merge** that [the spline menu](spline-menu) offers, not the
  Connect: the ends become one anchor rather than being bridged by a segment.
- Illustrator does not close a spline this way, so arriving from there you may
  expect to have to run a Join command first.

**Undo leaves the anchors and handles on screen.** Undoing a step that involved
them no longer clears the selection and hides them, so the next step carries on
where you were.

## Every gesture in edit mode

Keys are written **Control** and **Option**, which is what a Windows keyboard
shows as **Ctrl** and **Alt**. On a Mac, **Command** works wherever Control is
listed below.

**Dragging an anchor**

| Gesture | What it does |
|---|---|
| drag | Moves it, handles carried rigidly |
| Shift-drag | Axis-locks to the larger of the two components |
| Option-drag | Moves it and leaves the handles where they are |
| Control plus Option-drag | Moves it and **scales the handles around it** by the chord ratio, so the curve keeps its shape |
| drop a loose end on another | Welds the two into one anchor, no modifier held |

**Dragging a handle**

| Gesture | What it does |
|---|---|
| drag | Moves it; on a smooth anchor the far handle swings to stay opposite, keeping its own length |
| Control plus Option-drag | The far handle also takes the dragged handle's length |
| Control plus Option plus Shift-drag | Tension only: the handle slides along the line it is already on, both sides growing and shrinking together, and the curve never changes which way it leaves the anchor |

**Shift locks a handle to its own tangent.** Holding Shift with Control and Option
on a handle is the tension gesture for a handle rather than a span: the angle is held
for you, which is the part that is awkward by hand, since any wobble of the cursor
turns it. Two behaviors to know. Dragging back **through** the anchor carries the pair
through to the other side rather than stopping dead, so the bulge of the curve
reverses. And a **corner anchor**, which has no shared tangent, locks to the direction
the dragged handle already has.

**Dragging a span**, the curve between two anchors. [Segments](segments) covers
these three in full.

| Gesture | What it does |
|---|---|
| drag | Moves the segment; both bounding anchors travel with it |
| Option-drag | Tension: the curve follows the cursor, the anchors stay put, the handle angles are held and only their reach changes |
| Control-drag | Bend: a free reshape, angles and lengths both, anchors staying put. This one is ours rather than a borrowed gesture |

**Arrow keys, with anchors selected.** The first match down the list wins.

| Keys | Step | Handles |
|---|---|---|
| arrow | 1x | carried |
| Shift | 10x | carried |
| Shift plus Option | 0.1x | carried |
| Control | 100x | carried |
| Option | 1x | left behind |
| Control plus Option | 1x | scaled |
| Control plus Option plus Shift | 10x | scaled |

**Selecting, and the other keys**

| Gesture | What it does |
|---|---|
| click an anchor or handle | Selects just it |
| Shift-click | Toggles it in or out of the selection |
| Shift-click on a curve | Snaps the new point to a feature on it |
| drag on empty canvas | Marquee; Shift adds to the selection rather than replacing it |
| Space, held | Hides the whole editor and fills what is closed, until you let go |

**One limit on the nudge.** If a nudge brings two anchors onto the same point, the handles between them scale to nothing and do not come back when the anchors are moved apart again. Undo recovers it.

One thing that looks like a fault and is not: on a Mac, **Control-click still opens the context menu, but Control plus Option does not**. That whole chord is reserved for the handle-scaling gestures above.

## Snapping

Anchors snap to the same things everything else does: construction points,
crossings, guides, alignment lines, and the anchors of other splines. They also
land on the **handles** of a spline whose overlay is on screen, where an anchor
within reach still wins. See [Snap to Points](edit-snap-points). The position is
worked out from where you clicked rather than from where you hovered.

## Related

- [Splines](splines): anchors, handles, corner and smooth, and what the marks on each end mean.
- [The spline menu](spline-menu): editing a spline once it is drawn.
- [Convert to Spline](edit-convert-to-spline): where a spline comes from when it was not drawn.
- [Selecting objects](selection): picking anchors and handles, and walking them with Tab.
- [Constraining with Shift](constrain): what Shift does across the other tools.

< Previous: [Point](draw-point) | Next: [Segment](draw-segment) >
