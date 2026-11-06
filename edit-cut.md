<!-- breadcrumb -->
[Home](Home) > [Edit](menu-edit) > Cut

< Previous: [Ungroup](edit-ungroup) | Next: [Copy](edit-copy) >

# Modeling Menus

<!-- /breadcrumb -->

<h1><img src="images/icons/cmd-edit-cut.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Cut (command)</h1>

*Take the selected stretch of a spline out, and hold it for Paste.*

**Menu:** Edit > Cut  |  **In depth:** [Splines](splines)

**Shortcut:** Cmd-X, or Ctrl-X on Windows.

> [!IMPORTANT]
> **Under construction.** Splines are new and this page describes work in
> progress. Nothing here is a promise about the finished feature.

## It is not the clipboard verb you would expect

**Cut works on part of a spline, not on an object.** It takes the selected
stretch of an outline out and holds it for [Paste](edit-paste).

**Whole objects have no Cut at all.** To remove one, delete it; to move one,
copy it and then delete it. Cut is in this menu because a stretch of a spline is
a thing you can lift out and put down somewhere else, which is not true of an
object.

## Selecting a stretch

A stretch is named by its ends: **select the anchors at both ends of each span
you want.** Select more than one pair and more than one stretch comes away in
the same cut.

## Cut and Cut Spline are two commands

They sit in the same menu and the names do not tell them apart, so it is worth
being plain:

- **Cut** takes a stretch out of the spline and holds it for Paste.
- **[Cut Spline](edit-cut-spline)** takes nothing away. It opens a closed spline
  at an anchor, or splits an open one in two, and the geometry does not move.

< Previous: [Ungroup](edit-ungroup) | Next: [Copy](edit-copy) >

## Related

- [Splines](splines): anchors, handles, and what the marks on a spline mean.
- [Cut Spline](edit-cut-spline): the command this one is most easily confused with.
- [Paste](edit-paste): where a stretch lands when you put it back.
- [Selecting objects](selection): selecting anchors rather than whole objects.
