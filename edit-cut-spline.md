<!-- breadcrumb -->
[Home](Home) > [Edit](menu-edit) > Cut Spline

< Previous: [Convert to Spline](edit-convert-to-spline) | Next: [Close Spline](edit-close-spline) >

# Modeling Menus

<!-- /breadcrumb -->

# Cut Spline (command)

*Open a closed spline at the selected anchor, or split an open one in two.*

**Menu:** Edit > Cut Spline  |  **In depth:** [Splines](splines)

> [!IMPORTANT]
> **Under construction.** Splines are new and this page describes work in
> progress. Nothing here is a promise about the finished feature.

## How to use it

Open the spline for editing, select **exactly one anchor**, and cut there. One
anchor, not a set: a cut is a place.

- A **closed** spline opens at that anchor.
- An **open** one becomes **two pieces**, both still inside the same object.

**The geometry does not move.** The anchor you cut at is about to become an end,
and an end takes its curve from one neighbor rather than two, so the app freezes
that anchor's handles where they already resolve. Without that the two spans
either side of the cut would change shape on a click that promised to move
nothing.

## The right-click form

**Cut Spline** is also on the anchor menu you get by right-clicking a spline.
There it cuts at the **anchor under the cursor**, where this form needs exactly
one anchor selected. Both arrive in the undo history under the same name, so
using one after the other does not read as two different changes. See
[the path menu](path-menu) for the rest of that menu.

## The right-click form

**Cut Spline** is also on the anchor menu you get by right-clicking a spline.
There it cuts at the **anchor under the cursor**, where this form needs exactly
one anchor selected. Both arrive in the undo history under the same name, so
using one after the other does not read as two different changes. See
[the path menu](path-menu) for the rest of that menu.

## What it turns down

Cutting at an **end** of an open spline is refused: there is nothing on one side
of it to separate. A closed outline offers it at every anchor, the first one
included. A closed outline offers it at every anchor, the first one
included.

## Putting it back

A cut is reversible by hand, exactly. On a closed outline it rotates the ring so
the anchor you clicked leads, then leaves a copy of that anchor as the trailing
end, which is why the two ends sit in the same place afterward.

Weld them and you get the ring back: every anchor, every handle and every kind
returns, equal to what you started with up to **where the ring begins**. The
start moves to where you cut, which is what the arrowhead reports and what
[Make Anchor First](path-menu) exists to change.

Either row does the weld. **Merge Anchors** welds two selected ends, and
[Close Spline](edit-close-spline) welds them too when they are already in one
place.

## Cutting in the middle of a span

There is no scissors tool, and that is why. To cut between two anchors, insert
an anchor there first with the [Pen](draw-pen), which does not move the curve,
then cut at it.

## Related

- [Splines](splines): anchors, handles, spans and pieces.
- [Close Spline](edit-close-spline): the other direction.
- [The Pen](draw-pen): inserting the anchor you want to cut at.
- [Selecting objects](selection): selecting one anchor, and deleting a whole piece.
- [The path menu](path-menu): the right-click form, and everything beside it.
- [The path menu](path-menu): the right-click form, and everything beside it.

< Previous: [Convert to Spline](edit-convert-to-spline) | Next: [Close Spline](edit-close-spline) >
