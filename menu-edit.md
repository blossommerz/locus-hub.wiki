<!-- breadcrumb -->
[Home](Home) > Edit

< Previous: [Export DXF](file-export-dxf) | Next: [Undo and Redo](edit-undo-redo) >

# Modeling Menus

<!-- /breadcrumb -->

<h1><img src="images/icons/menu-edit.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Edit menu</h1>

*The Edit menu - group, duplicate, hide, detach, bake, clean up, and set snapping.*

Each command has its own page - the command in depth, its diagram, and a link to the guide that covers it.

**[Undo and Redo](edit-undo-redo)** - step back through what you have done, and forward again.

<img src="images/icons/cmd-edit-group.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Group](edit-group)** - group selected objects into a folder in the Layers panel.

<img src="images/icons/cmd-edit-ungroup.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Ungroup](edit-ungroup)** - dissolve the selected group(s), freeing their members.

<img src="images/icons/cmd-edit-copy.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Copy](edit-copy)** - put the selected objects on the clipboard.

<img src="images/icons/cmd-edit-paste.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Paste](edit-paste)** - drop the copies in beside the originals.

<img src="images/icons/cmd-edit-paste-in-place.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Paste in Place](edit-paste-in-place)** - the same, laid exactly over the originals.

<img src="images/icons/cmd-edit-duplicate.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Duplicate](edit-duplicate)** - an independent copy beside the original, in a folder of its own.

<img src="images/icons/cmd-edit-duplicate-in-place.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Duplicate in Place](edit-duplicate-in-place)** - the same copy, laid exactly over the original.

<img src="images/icons/cmd-edit-hide.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Hide](edit-hide)** - hide the selected objects; bring them back with the eye toggle.

<img src="images/icons/cmd-edit-reverseDirection.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Reverse Direction](edit-reverse-direction)** - flip which way the selected objects run; nothing moves.

**[Convert to Spline](edit-convert-to-spline)** - make an editable spline from the selection, keeping the shape and hiding the original.

**[Cut Spline](edit-cut-spline)** - open a closed spline at the selected anchor, or split an open one in two.

**[Close Spline](edit-close-spline)** - close the sub-spline holding the selected anchor, joining its last anchor back to its first.

**[Make Compound Path](edit-compound-paths)** - combine the selected splines into one, each becoming a sub-spline of it, so a ring drawn inside another ring reads as a hole.

**[Release Compound Path](edit-compound-paths)** - split the selected compound back into separate splines, each getting back the style it was combined with.

**[Flatten](flatten)** - commit what a union compound or a boolean draws to the outline it draws, or union several selected splines into one. The result comes back as an editable spline. **Not in Beta 3; it arrives in a later beta.**

<img src="images/icons/cmd-edit-unhide-all.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Unhide All](edit-unhide-all)** - show everything hidden, at every level, in one undo step.

<img src="images/icons/cmd-edit-detach.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Detach](edit-detach)** - copy the selection's defining points to new free points.

<img src="images/icons/cmd-edit-bake.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Bake](edit-bake)** - turn a Realize node output into free, editable geometry.

<img src="images/icons/cmd-edit-cleanup.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Clean Up: Merge Coincident Points](edit-cleanup)** - merge points sitting on top of each other so shared vertices join.

<img src="images/icons/cmd-edit-copy-style.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Copy Style](edit-copy-style)** - hand one object's fill, stroke, width and dash to your selection.

<img src="images/icons/cmd-edit-reference-nodes.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Reference in Nodes](edit-reference-nodes)** - add a Reference node in the node graph for each selected object.

**[Convert to Nodes](convert-to-nodes)** - turn a hand-built construction into a live, parametric node graph.

<img src="images/icons/cmd-edit-snap-points.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Snap to Points](edit-snap-points)** - while dragging, snap a point onto existing points.

<img src="images/icons/cmd-edit-snap-objects.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Snap to Objects](edit-snap-objects)** - while dragging, snap a point onto a curve to bind it as a glider.

<img src="images/icons/cmd-edit-snap-intersections.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Snap to Intersections](edit-snap-intersections)** - snap a point onto object intersections.

<img src="images/icons/cmd-edit-snap-guides.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Snap to Guides](edit-snap-guides)** - snap points onto guides while drawing and dragging.

< Previous: [Export DXF](file-export-dxf) | Next: [Undo and Redo](edit-undo-redo) >
