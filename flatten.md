<!-- breadcrumb -->
[Home](Home) > Flatten Splines

< Previous: [Regions & booleans](regions-booleans) | Next: [Expand Strokes](expand-strokes) >

# Modeling - Editing

<!-- /breadcrumb -->

<h1><img src="images/icons/cmd-edit-flatten.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Flatten Splines (command)</h1>

*Keep the shape being drawn, and let go of whatever was producing it.*

**Not the [Flatten node](node-flatten)**, which does something unrelated: it drops list structure in the node graph and leaves the geometry alone. Two unrelated things carrying one name is how a reader ends up on the wrong page, so the two pages point at each other.

**Menu:** Edit > Flatten Splines  |  **In depth:** [Compound paths](edit-compound-paths)

> [!NOTE]
> **This is not the Flatten node.** [Flatten](node-flatten), in the node graph,
> drops list structure and leaves the geometry alone. This command changes the
> geometry and has nothing to do with lists. They share the word and nothing
> else.

## Where it is

**Edit > Flatten Splines**, just after Release Compound Path, or by name in the command
palette. It has an icon in that menu's grid now, beside Make Compound Path and Release Compound Path. There is no right-click row.

## Three jobs that look like one command

**A compound becomes the one outline its pieces draw.** That outline was
reachable by nothing before: it is worked out again on every change, while the
pieces underneath stay as you drew them, and
[Convert to Spline](edit-convert-to-spline) refuses a compound outright. Two
overlapping squares that run the same way stop being two sub-splines and become
the one rectangle they were drawing all along.

**A boolean becomes its result.** The same answer Convert to Spline already
gives for a boolean, reached from this name as well.

**Several splines selected together become their union.** Overlaps counted once,
any enclosed area kept as a hole. This is the one most people are looking for,
and it is the one the name says least about.

## What you get back is editable

The merged shape comes back as a **spline, with anchors**, so it can be edited
straight away. It used to come back as a baked path that had to go through
[Convert to Spline](edit-convert-to-spline) first.

**When the result leaves a counter, or leaves two pieces that do not touch, it
comes back as a compound** rather than a single spline, and the
[Layers panel](layers-panel) row says so.

## Several splines are one question

Selected together they become **one object**. Flattened one at a time they would
each commit their own merge and stay separate, which is a different drawing.

A **selected group stands for the splines inside it**, so there is no need to
open the group first.

## What happens to what you started with

- **The sources are hidden, not deleted.** [Make Compound Path](edit-compound-paths)
  consumes its inputs because Release can hand them back; nothing undoes a
  flatten, so the exact originals stay recoverable.
  [Unhide All](edit-unhide-all) brings them back.
- **The style comes from the backmost spline** in a multi-spline union, the rule
  Make Compound already uses.
- **A locked spline stops the whole command**, *"that spline is locked"*,
  rather than being quietly left out, the answer Make Compound and Release
  both give.
- **It is one way.** A compound's sub-splines lose the names and styles Release
  would have handed back, because the merged outline corresponds to no one
  sub-spline. Undo is the way back, and the only way back. The command says so
  in its own description rather than leaving it to be found out.

## What it turns down

- **A plain spline** is refused by name: *"only a compound spline or a boolean
  can be flattened"*. It has one outline, and that outline is already exactly
  what is drawn, so there is nothing worked out for the command to commit.
- **Nothing selected** is told what to pick: *"Select a compound spline or a
  boolean to flatten."*

## Flatten as Drawn, a different command

**Flatten as Drawn reduces a selection to the shapes the canvas actually shows.**
Every fill and every stroke becomes a filled shape, what an upper shape covers is
taken out of the ones beneath it, and where a see-through ink lies over another
the blend you can see becomes a shape of its own. The originals are hidden rather
than deleted, as they are for Flatten Splines itself.

**Nothing in the result overlaps anything else**, and that is the point of it.
Two filled shapes that share an edge carry that edge twice over, once for each
shape. After this pass every boundary in the drawing is there exactly once.

**A hidden shape is not ink.** The command is defined by what the canvas shows, so a
hidden shape is not taken out of the shapes beneath it and does not come back as a
tile of its own. Two overlapping squares with the upper one hidden give **one**
shape, which is what you were looking at. [Expand](expand-strokes) differs here on
purpose: it resolves each item you **named**, shown or not, because naming a hidden
object is still naming it.

**The result goes back where its sources were** - the same place in the stack, and
the same folder they were in, rather than on top of the drawing.

**It says why it refused.** A locked object says it is locked and a dashed stroke
says dashed, each reason carrying its own message, and a selection it can do nothing
with says so rather than going quiet.

It is in the command palette. [Expand](expand-strokes) also turns ink into
shapes, but it does not take away what one shape covers in another. That
removal is what this command adds.

## Related

- [Compound paths](edit-compound-paths): what a compound's pieces draw, and Release, which is the other direction.
- [Convert to Spline](edit-convert-to-spline): the same answer for a boolean, and the way to make a circle or a region editable.
- [Regions & booleans](regions-booleans): where a boolean comes from.
- [Unhide All](edit-unhide-all): how the sources come back.
- [Expand](expand-strokes): the other command that makes a drawn shape into geometry, one object at a time.

< Previous: [Regions & booleans](regions-booleans) | Next: [Expand Strokes](expand-strokes) >
