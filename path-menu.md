<!-- breadcrumb -->
[Home](Home) > The path menu

< Previous: [Splines](splines) | Next: [Constraining with Shift](constrain) >

# Modeling - Drawing

<!-- /breadcrumb -->

# The path menu

*Right-click a spline and you get the commands that edit it. This is the main way to work on a spline once it is drawn.*

> [!IMPORTANT]
> **Under construction.** Splines are new and this page describes work in
> progress. Nothing here is a promise about the finished feature.

## Two menus, not one

Right-clicking an **anchor** and right-clicking the **curve between two
anchors** give different lists.

- The **anchor menu** is the long one. Everything that acts on a single anchor is there.
- The **curve menu** is short: **Insert Anchor**, plus the commands that act on the whole spline.

Those whole-spline commands sit on both menus on purpose. Aiming at a stroke is
easier than aiming at a five pixel anchor.

## When the menu appears at all

The menu opens on a spline that is **selected or open for editing**. Right-click
a spline that is neither and nothing opens, because its anchors are not drawn
either, and a menu for controls you cannot see would be a menu you cannot use.

Two other cases open a menu of their own, each a single row:

- A **locked** spline offers **Unlock Path** and nothing else.
- An **imported or baked path** offers **Convert to Spline** and nothing else.

## A row appears only when it would do something

There are no greyed-out rows to work around. If **Make Smooth** is missing, that
anchor is already smooth. If **Slide to Inflection** is missing, there is no
inflection on that span to slide to.

There is exactly one exception, under Unlock Path below.

## What a command acts on

The anchor you right-clicked, unless that anchor is part of a larger selection,
in which case the whole selection.

**The label tells you which.** It reads *Delete Anchor* for one and *Delete 3
Anchors* for three, *Lock Path* for one spline and *Lock 2 Paths* for two. You
never have to guess how far a command will reach.

## The anchor menu

**Make Corner** and **Make Smooth** change the kind of anchor. Only the one that
would change something is offered. See [Splines](splines) for what the two kinds
mean.

**Slide to Extreme** moves the anchor along its own curve to where the outline
reaches furthest. **Slide to Inflection** moves it to where the curve changes
which way it bends. Neither changes the shape of the spline; they move the
anchor along the line it already follows. Each appears only when there is one to
reach.

**Delete Anchor** takes the anchor out and lets the span close over the gap.

**Dissolve Anchor** takes it out and refits its neighbors to hold the curve
where it was. Insert an anchor and then dissolve it and you get exactly what you
started with. Anywhere else it is a fit rather than an exact undo, and if the
spline moves by more than half a percent of the chord the status bar says so and
suggests Undo.

**Cut Spline** cuts at the anchor you clicked. See [Cut Spline](edit-cut-spline)
for the full behavior and for how the palette form differs.

**Make Anchor First** moves where a closed outline begins. Nothing moves on the
canvas; what changes is which anchor the start arrowhead sits on, and what an
export writes first. Closed splines only, since an open one's start is already
decided by its two ends.

**Close Path** joins the spline's own two ends, sealing it into an outline.

<p align="center"><a href="images/diagrams/connect-across-splines.png"><img src="images/diagrams/connect-across-splines.png" width="100%" alt="Two panels. In the first, two separate splines with a gap between them, each carrying a start arrowhead at one end and a loose-end bar at the other; the anchor nearest the gap on each is a square filled gold, labeled two splines, one end picked on each. In the second, a single spline running through where the gap was, a straight span bridging it, with one start arrowhead at one end and one loose-end bar at the other, labeled one spline."></a></p>

**Connect Anchors** joins two **different** splines into one. It is the one
command here that reads the selection rather than the anchor under the cursor:
select a loose end on each of two splines, then right-click either. The spline
you right-clicked survives, keeping its name and its style, and the other is
absorbed and leaves the Layers panel.

Close and Connect are easy to mix up, because the result looks the same
afterward. Close joins one spline to itself. Connect joins two splines to each
other.

## On both menus

**Reverse Direction** flips which way the spline runs. It acts on whole paths,
the same as the command of that name elsewhere. See
[Reverse Direction](edit-reverse-direction).

**Lock Path** locks the spline you clicked, or every spline the selection
touches.

**Focus on Selected Path** restricts editing to that spline, or to the selection.
**Clear Focus on Paths** ends it. Only one of the two is ever in the menu.

## Unlock Path, and the one greyed row

A locked spline **shows no anchors at all**, so neither of the two menus above
can open on it. That is why Unlock is a menu of its own: right-click a locked
spline anywhere along it and the only row is **Unlock Path**.

A spline can be locked three ways, and Unlock clears only the first:

- by its own padlock, which Unlock clears
- by sitting inside a **locked group**, which you unlock in the [Layers panel](layers-panel)
- because a **node in the node graph** reads it

For the second and third the row is shown greyed, and it says where the lock
actually lives. This is the one place in these menus where a row appears that
cannot act, and the reason is that the menu would otherwise be empty.

Locking a spline you were editing closes it for editing and drops any anchors
you had selected.

## Focus, which is stronger than hiding

While focus is on, the splines outside it are not merely quieter. They show no
anchors and **cannot be edited, clicked into, or inserted into with the Pen**.
They are still on screen; they are simply out of reach until you clear focus.

- With nothing selected, right-clicking a spline focuses that one.
- With a selection, it focuses the selection.
- Neither row appears when focusing would cover every editable spline, since that is focusing nothing.
- The menu pair is the only way in and the only way out. There is no double-click shortcut and no Done button.

## Converting an import

An import arrives as a **path**, and a path has no anchors, so none of the above
applies to it. Right-click it and the one row offered is **Convert to Spline**,
which makes an editable copy, keeps the original hidden, then selects the copy
and opens it for editing.

A locked import offers Unlock instead. Importing never makes something editable
on its own, and no click quietly changes that.

Other kinds convert too, a circle, an ellipse, a segment, an arc, a region and a
boolean, but only from the command palette. They have no right-click menu of
their own.

## Related

- [Splines](splines): anchors, handles, and what the marks on a spline mean.
- [The Pen](draw-pen): drawing a spline, and inserting anchors with the cursor.
- [Cut Spline](edit-cut-spline): the palette form, and what cutting does to open and closed splines.
- [Close Spline](edit-close-spline): the palette form of Close Path.
- [Convert to Spline](edit-convert-to-spline): the palette form, which takes a whole selection.
- [The Layers panel](layers-panel): where a group's lock lives.

< Previous: [Splines](splines) | Next: [Constraining with Shift](constrain) >
