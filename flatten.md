<!-- breadcrumb -->
[Home](Home) > Flatten

< Previous: [Regions & booleans](regions-booleans) | Next: [Expand Strokes](expand-strokes) >

# Modeling - Editing

<!-- /breadcrumb -->

<h1><img src="images/icons/cmd-edit-flatten.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Flatten (command)</h1>

*Keep the shape being drawn, and let go of whatever was producing it.*

**Menu:** Edit > Flatten  |  **In depth:** [Compound paths](edit-compound-paths)

> [!NOTE]
> **This is not the Flatten node.** [Flatten](node-flatten), in the node graph,
> drops list structure and leaves the geometry alone. This command changes the
> geometry and has nothing to do with lists. They share the word and nothing
> else.

## Where it is

**Edit > Flatten**, just after Release Compound Path, or by name in the command
palette. It has an icon in that menu's grid now, beside Make Compound Path and Release Compound Path. There is no right-click row.

## Three jobs that look like one command

**A compound set to union becomes its merged outline.** The union a compound
draws was reachable by nothing before: it is stored and recomputed on every
change, but the sub-splines underneath stay as you drew them, and
[Convert to Spline](edit-convert-to-spline) refuses a compound outright. Two
overlapping squares stop being two sub-splines and become the one rectangle they
were drawing all along.

**A boolean becomes its result.** The same answer Convert to Spline already
gives for a boolean, reached from this name as well.

**Several splines selected together become their union.** Overlaps counted once,
any enclosed area kept as a hole. This is the one most people are looking for,
and it is the one the name says least about.

## What you get back is editable

The merged shape comes back as a **spline, with anchors**, so it can be edited
straight away. It used to come back as a baked path that had to go through
[Convert to Spline](edit-convert-to-spline) first.

**When the union leaves a hole, or leaves two pieces that do not touch, the
result is a compound** rather than a single spline, and the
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
- **A locked spline stops the whole union** rather than being quietly left out,
  the answer Make Compound and Release both give.
- **It is one way.** A compound's sub-splines lose the names and styles Release
  would have handed back, because the merged outline corresponds to no one
  sub-spline. Undo is the way back, and the only way back. The command says so
  in its own description rather than leaving it to be found out.

## What it turns down

Two refusals, and the difference between them is the useful part.

- A compound **cutting holes** is refused with *"Switch that compound to union
  mode before flattening."* A compound in compound mode has nothing computed to
  commit: its sub-splines already describe exactly what is drawn.
- A **plain spline** is refused with *"only a union compound or a boolean can be
  flattened"*, because it has no mode to switch and the first message would send
  you somewhere that is not there.

## Related

- [Compound paths](edit-compound-paths): the union switch this reads, and Release, which is the other direction.
- [Convert to Spline](edit-convert-to-spline): the same answer for a boolean, and the way to make a circle or a region editable.
- [Regions & booleans](regions-booleans): where a boolean comes from.
- [Unhide All](edit-unhide-all): how the sources come back.
- [Expand Strokes](expand-strokes): the other command that makes a drawn shape into geometry.

< Previous: [Regions & booleans](regions-booleans) | Next: [Expand Strokes](expand-strokes) >
