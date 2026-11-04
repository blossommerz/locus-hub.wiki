<!-- breadcrumb -->
[Home](Home) > [Edit](menu-edit) > Compound paths

< Previous: [Close Spline](edit-close-spline) | Next: [Unhide All](edit-unhide-all) >

# Modeling - Editing

<!-- /breadcrumb -->

<h1><img src="images/icons/cmd-edit-make-compound.png" width="60" alt="">&nbsp;<img src="images/icons/cmd-edit-release-compound.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Compound paths (commands)</h1>

*Make two or more closed splines into one shape whose pieces add up, or take counters out of each other. **Make Compound Path** and **Release Compound Path**, both in the Edit menu.*

**Menu:** Edit > Make Compound Path, Edit > Release Compound Path  |  **In depth:** [Splines](splines)

Drawing a closed spline inside another gives you two shapes, both solid. **Make Compound Path** combines the selected splines into **one** spline: each becomes a **sub-spline** of it, and the inner ring reads as a hole. The parts keep their own geometry and stay editable where they sit.

Neither command has a keyboard shortcut.

## Direction decides. Nesting is what reads it.

This is the rule, and it is worth knowing before anything else on this page.

Each piece of a compound has a **direction**: the order of its anchors, the way it runs. Pieces that run the **same way** add up into one shape. A piece that runs **against** the one it sits inside takes a counter out of it.

So a ring inside a ring is a hole when the two run opposite ways, and solid when they run the same way. Nesting decides nothing by itself. It is what [Correct Path Direction](correct-path-direction) reads when it sets the directions for you, alternating level by level, so a third ring inside the hole fills again.

What this buys is that one spline can do both at once. A letter can be a bowl merged with a stem, with a counter taken out of the result. No single setting on the object could express that shape.

**[View > Show Curve Direction](view-show-curve-direction) is how you see it.** It draws the way each piece runs, which is the thing deciding what fills and what does not. Show Region Direction never draws on splines at all.

The rule reaches further than the canvas. The fill you see while drawing, the preview you get by holding Space, regions, both exports and the boolean commands all read it.

## Drawings made before this

A drawing saved under the older rule is converted as it opens, once, so nothing you have saved needs your attention.

Two shapes cannot be carried across, and the app says so on opening rather than changing them quietly:

- **A piece that crosses itself** so as to enclose an area twice.
- **Two pieces that merely overlap.** Their shared area was empty under the older rule and fills under this one.

A drawing that opens with a warning is telling you one of those two is in it.

## Pieces that run the same way merge

There is no mode to set and no switch on the row. Two overlapping rings that run the same way read as one shape, and a ring inside another merges away instead of becoming a counter.

- **Nothing is baked.** The pieces stay exactly as drawn and what you see is worked out from them, so turning one piece around with [Reverse Direction](edit-reverse-direction) changes the result and nothing else.
- **A counter that has filled solid** is a piece running the same way as the one around it. [Correct Path Direction](correct-path-direction) is the one-command fix, and Reverse Direction is the way to do it piece by piece.
- **The row's type label follows the object.** A compound reads `compound` rather than `spline`, and goes back to `spline` when it is released.

## A sub-spline is editable in place

A compound's row in the [Layers panel](layers-panel) **expands**, and each
sub-spline is a row beneath it. Selecting one narrows the selection to that run,
so it can be edited where it is: no release, no remake.

**Double-clicking a piece on the canvas** takes that piece directly, without
going to the panel and without picking its anchors first.

- **No eye and no padlock on a child row.** A sub-spline has no visibility or
  lock of its own, and a control that silently acted on the whole compound would
  be worse than none. The compound's own row still carries both.
- **Sub-spline rows keep their names.** Each one carries the name it answered to
  as an object of its own, so a saved drawing reads back with the names its
  pieces had, and Release hands those names back rather than minting new ones.
- **One drawn straight in with the Pen is numbered by its position**, having
  never had a name of its own.

## What a compound is, and what it is not

- **Splines only.** Make refuses anything else by name rather than converting it quietly. An imported outline goes through [Convert to Spline](edit-convert-to-spline) first.
- **The compound takes the backmost spline's style**, as other outline tools do.
- **A compound has one fill.** There is no way to give one sub-spline a different color from its siblings: they are outlines of a single object. Separate splines stacked are the thing to reach for instead.
- **It is not the Layers panel's Group.** A group holds objects that stay separate; a compound is one object with several outlines.

## Release

**Release Compound Path** splits the pieces back out.

- **Each sub-spline gets back the style it was combined with**, rather than keeping the compound's. This is where Locus parts company with the tool you may know, where a released compound comes back wearing the compound's attributes.
- A sub-spline that was never a separate object, one drawn straight into the spline with the Pen, takes the compound's style, having none of its own to return to.
- **The pieces land where the compound was**, in the same place in the drawing order and the same folder, and a hidden compound releases into hidden pieces.
- **Release is flat.** If a sub-spline was itself a compound before an earlier Make, it comes back as separate splines rather than as a smaller compound. Nothing records how deep the nesting once went.
- **Releasing a spline that has only one sub-spline** says so and does nothing. That is not an error.

## Two things it refuses

Both refuse the whole command rather than doing part of it.

- **A locked spline is never combined or released.** Make refuses if any selected spline is locked, by its own padlock, by a locked folder or by a node holding it, because combining rewrites one spline and removes the others. Release refuses a locked compound for the same reason.
- **A spline something is built on is refused by name.** If a point or anything else is built on one of the splines being combined, combining would delete that too, since the outline survives as a sub-spline while the object it belonged to does not.

## In an export

A spline or a compound reaches the file now, in SVG and in DXF alike.

- **Fill follows what the canvas does.** Only closed sub-splines fill, direction is what takes the counter out, and an open sub-spline is stroked and never filled. A drawing does not change shape on the way out.

## Related

- [Splines](splines): what a spline is and how it is edited.
- [Correct Path Direction](correct-path-direction): setting every piece to the direction its nesting calls for.
- [Close Spline](edit-close-spline): closing one sub-spline.
- [Convert to Spline](edit-convert-to-spline): the way in for an imported outline.
- [The Pen](draw-pen): drawing a hole in one gesture, without either command.
- [Regions & booleans](regions-booleans): the other way to take one shape out of another.

< Previous: [Close Spline](edit-close-spline) | Next: [Unhide All](edit-unhide-all) >
