<!-- breadcrumb -->
[Home](Home) > [Edit](menu-edit) > Unhide All

< Previous: [Reverse Direction](edit-reverse-direction) | Next: [Detach](edit-detach) >

# Modeling Menus

<!-- /breadcrumb -->

<h1><img src="images/icons/cmd-edit-unhide-all.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Unhide All (command)</h1>

*Bring back everything you have hidden.*

**Menu:** Edit > Unhide All

Shows every hidden object in the drawing at once, at every level of the tree, in a single undo step.

## Why one command rather than a lot of eye toggles

Hiding is inherited. Hide a folder and everything in it goes too, and an object inside can be hidden in its own right as well. So a drawing can be hidden in several ways at the same time, and there is no one switch to un-set. This walks the whole tree and clears all of it.

## What it deliberately leaves alone

**Hidden Lines** and **Hidden Circles** stay hidden. Those folders hold the straightedge and compass hosts a construction has finished with, and they are invisible on purpose: they stay live snap targets that way. They are not something you hid, so this does not treat them as such. Anything inside them stays put as well.

Scaffold points are left alone for the same reason.

< Previous: [Reverse Direction](edit-reverse-direction) | Next: [Detach](edit-detach) >

## Related

- [Hide](edit-hide): hide the selection in the first place.
- [Layers panel](layers-panel): where hiding is shown and undone one row at a time.
