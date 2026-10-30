<!-- breadcrumb -->
[Home](Home) > [Edit](menu-edit) > Close Spline

< Previous: [Cut Spline](edit-cut-spline) | Next: [Compound paths](edit-compound-paths) >

# Modeling Menus

<!-- /breadcrumb -->

# Close Spline (command)

*Close the sub-spline holding the selected anchor, joining its last anchor back to its first.*

**Menu:** Edit > Close Spline  |  **In depth:** [Splines](splines)

> [!IMPORTANT]
> **Under construction.** Splines are new and this page describes work in
> progress. Nothing here is a promise about the finished feature.

## How to use it

Open the spline for editing and select an anchor on the sub-spline you want
closed. The sub-spline that anchor belongs to is the one that closes, so you do
not have to select the two ends, and an anchor has to be selected for the
command to have anything to work on.

## Two ends in the same place are welded

Closing normally seals the run by adding a span from its last anchor to its
first. **When the two ends already sit in the same place, they are welded into
one anchor instead.**

That is the case [Cut Spline](edit-cut-spline) leaves behind: cutting a closed
outline opens it at the clicked anchor and leaves a copy of that anchor at the
far end. Closing over the pair with a span would make it zero length, so the
drawing would look right while carrying a doubled anchor. Welding is what
closing means there, and it is what makes cut and close an exact round trip.

The welded anchor takes its incoming handle from the end that arrives and its
outgoing handle from the end that leaves. **Merge Anchors** on
[the spline menu](spline-menu) is the same operation reached by right-clicking.

## What it turns down

It is refused below **three anchors**. A run of two, closed, would double back
along itself and enclose nothing. A weld needs **four**, since the weld spends
one anchor and a ring still needs three.

It is also refused on a sub-spline that is already closed.

## Related

- [Splines](splines): anchors, handles, spans and sub-splines.
- [Cut Spline](edit-cut-spline): the other direction, and the round trip back.
- [The spline menu](spline-menu): Merge Anchors, the right-click form of the weld.
- [The Pen](draw-pen): closing a spline as you draw it, by clicking the first anchor.

< Previous: [Cut Spline](edit-cut-spline) | Next: [Compound paths](edit-compound-paths) >
