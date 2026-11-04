<!-- breadcrumb -->
[Home](Home) > Correct Path Direction

< Previous: [Add Extremes](add-extremes) | Next: [Constraining with Shift](constrain) >

# Modeling - Drawing

<!-- /breadcrumb -->

# Correct Path Direction (command)

*Set every piece of a spline to run the way its nesting calls for.*

**Command palette:** Correct Path Direction  |  **In depth:** [Compound paths](edit-compound-paths), [Splines](splines)

> [!IMPORTANT]
> **Under construction.** Splines are new and this page describes work in
> progress. Nothing here is a promise about the finished feature.

## What direction decides

A piece of a spline has a **direction**: the order of its anchors, the way it
runs. In a spline made of several pieces, direction is what decides whether a
piece adds to the shape or takes something out of it.

- Pieces that run the **same way** add up into one shape.
- A piece that runs **against** the one it sits inside takes a counter out of it.

Nesting on its own decides nothing. A ring inside a ring reads as a hole because
its direction opposes the ring around it, not because of where it sits.

## What the command does

It reads the nesting and gives each piece the direction that nesting calls for,
so the levels alternate all the way down:

- the outermost piece runs one way
- a piece inside it runs against it, and reads as a counter
- a piece inside that one runs with the outermost again, and fills

The third level is the reason to run the command rather than flip pieces one at
a time. Two levels are easy to keep straight by eye. Four are not.

It acts on the **whole spline**, not on a selection of anchors within it. Select
the spline and run it.

## When to run it

- **After an import.** A drawing from elsewhere carries whatever directions its
  author left behind, and those need not agree with what the shape is meant to
  look like here.
- **When a counter has filled solid.** That is the signature of a piece running
  the same way as the one around it.
- **Before a drawing leaves**, alongside [Add Extremes](add-extremes), if it has
  been through a lot of editing.

## When to flip a piece by hand instead

[Reverse Direction](edit-reverse-direction) turns one piece around. That is the
command to reach for when the nesting is not what you want the result to follow:
an island you want solid, or a shape sitting inside another that you want left
alone. Correct Path Direction overwrites that choice, because it reads nesting
and nothing else.

## Related

- [Compound paths](edit-compound-paths): making one spline out of several, and what its pieces do.
- [Reverse Direction](edit-reverse-direction): turning one piece around by hand.
- [Show Curve Direction](view-show-curve-direction): seeing which way each piece runs.
- [Add Extremes](add-extremes): the other pass worth running before a drawing leaves.

< Previous: [Add Extremes](add-extremes) | Next: [Constraining with Shift](constrain) >
