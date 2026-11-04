<!-- breadcrumb -->
[Home](Home) > [Edit](menu-edit) > Reverse Direction

< Previous: [Hide](edit-hide) | Next: [Convert to Spline](edit-convert-to-spline) >

# Modeling Menus

<!-- /breadcrumb -->

<h1><img src="images/icons/cmd-edit-reverseDirection.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Reverse Direction (command)</h1>

*Flip which way the selected objects run. Nothing moves.*

<p align="center"><a href="images/diagrams/node-edit-reverse-direction-effect.png"><img src="images/diagrams/node-edit-reverse-direction-effect.png" width="500" alt="The same arc twice. In the first the chevrons run left to right with start on the left; in the second they run right to left and start has moved to the other end. The shape is identical in both."></a></p>

**Menu:** Edit > Reverse Direction  |  **Node:** [Reverse Direction](node-reverse-direction)  |  **In depth:** [Show Curve Direction](view-show-curve-direction)

Select whatever you want turned round and run it. One undo step covers the lot.

On a spline you can also reach it by **right-clicking**, on both of
[the spline menus](spline-menu): the one you get on an anchor and the one you get on
the curve between two anchors. It reverses whole paths either way, so what it
does is unchanged; only how you get to it.

Reversing changes no geometry: the same curve is simply traveled the other way. In a [compound](edit-compound-paths) it changes what you see, because a piece running against the one it sits inside takes a counter out of it, and a piece running with it fills. Turn on [Show Curve Direction](view-show-curve-direction) if you want to watch it happen.

## Why direction is worth changing

It is not decoration. These read it:

- **A compound's fill**, before anything else. Turn one piece around and a counter becomes solid, or solid becomes a counter. That is the shaping use of this command rather than a side effect of it, and [Correct Path Direction](correct-path-direction) is the way to set every piece at once instead.
- **Offset** uses it to tell one side of a curve from the other, so which side an offset falls on follows which way the curve runs.
- **Weave** reads it the same way when working out an over and under.
- **A segment used as a displacement** means the opposite thing reversed. Wire one into a Vector input and the result goes the other way.

For a region, direction is the **winding** of its boundary, and the winding is what tells an outer boundary from a hole.

## What happens to each kind of object

- **Segment.** Its two ends swap.
- **Arc and elliptical arc.** The ends swap *and* the sweep turns round, together. Swapping the ends on their own would send the arc the long way round instead, which is a different shape.
- **Path.** Every contour is walked the other way.
- **Spline.** Its anchors turn around, not its curves. The curves are worked out from the anchors, so reversing those would hold until the next anchor edit quietly put the direction back.
- **Region and boolean.** The winding turns round.
- **Circle and ellipse** are left alone. A closed circle stores no direction to flip, so it is skipped rather than refused.
- **Managed and locked objects** are skipped too.

It acts on a whole piece, never half of one. Reversing part of a run would leave a chain disagreeing with itself about which way it runs. In a compound the piece is the unit: select a sub-spline's row in the [Layers panel](layers-panel) to turn that one around.

## Two things that catch people

**A glider on a segment stays where it is.** It holds its position as a fraction along the segment, so swapping the ends without touching that fraction would slide every glider to the mirror position: the curve would look unchanged while the points sitting on it jumped. The command corrects for it. A glider on an arc holds an angle instead, which the reversal does not move, so arcs need no such correction.

**Division points swap identity.** Divide a segment into six and reverse it, and the six points are in exactly the same places, because the set of positions is the same either way. Nothing looks different. But the first division is now the fifth, so anything you attached to division one is now attached to what used to be division five. The same goes for divisions along an arc. This one is easy to miss precisely because the picture does not change.

< Previous: [Hide](edit-hide) | Next: [Convert to Spline](edit-convert-to-spline) >

## Related

- [Reverse Direction](node-reverse-direction): the same operation as a node.
- [Reverse](node-reverse): a different thing entirely, which reorders a list rather than turning geometry round.
- [Show Curve Direction](view-show-curve-direction): see which way things run before and after.
- [Offset](node-offset): the clearest case of direction changing a result.
- [The spline menu](spline-menu): the other way to reach this on a spline.
