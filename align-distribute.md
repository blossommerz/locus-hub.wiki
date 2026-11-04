<!-- breadcrumb -->
[Home](Home) > Align & distribute

< Previous: [The Transformations panel](transformations-panel) | Next: [Duplicate, detach & ownership](duplicate-detach) >

# Modeling - Editing

<!-- /breadcrumb -->

# Align & distribute

*Line selected objects up on an edge or a center, or space them evenly, without breaking their constructions.*

Select two or more objects, then run one of the ten commands from the **command palette**. They are palette commands rather than menu items, so type a few letters of the name to find one.

## The ten commands

Six align, and four space things out:

| Command | What it does |
| --- | --- |
| Align Left | every object's left edge goes to the leftmost edge in the selection |
| Align Horizontal Center | every object's center goes to the same x |
| Align Right | every object's right edge goes to the rightmost edge |
| Align Top | every object's top edge goes to the topmost edge |
| Align Vertical Center | every object's center goes to the same y |
| Align Bottom | every object's bottom edge goes to the bottommost edge |
| Distribute Horizontally | object **centers** are spaced evenly left to right |
| Distribute Vertically | object **centers** are spaced evenly top to bottom |
| Distribute Horizontal Spacing | the **gaps** between objects are made equal, left to right |
| Distribute Vertical Spacing | the **gaps** between objects are made equal, top to bottom |

Align needs at least **two** objects selected. The four distribute commands need at least **three**, since there has to be something in the middle to move.

## Distribute versus spacing

The two pairs only differ when the objects are different sizes, and then they differ a lot. Even **center** spacing leaves uneven gaps between objects of different widths. Even **gaps** leave uneven centers. Spacing is the one that looks even to the eye, so reach for **Distribute Horizontal Spacing** over **Distribute Horizontally** when the objects are not all the same size.

## What moves, and what anchors

Each selected object moves as a **unit**. Its bounding box gives the target, and every free point it rides on shifts by the same amount, so the shape keeps its form and its construction survives the move.

Align anchors on the **selection's own extreme**. Align Left moves everything to the leftmost edge already in the selection, and the object that defines that edge does not move at all. Centering has no extreme to anchor on, so it uses the midpoint of the whole selection.

Distribute and spacing both pin the **two outermost objects**, so the selection's overall extent never changes. There is one honest exception: if the objects are together wider than the span they have to sit in, the gaps go negative and an oversized interior object can still poke past the end. Nothing is clamped, because clamping would quietly stack objects on top of each other and hide the real problem, which is that they do not fit.

## Inside one spline

The same ten commands work **within a single spline**, on its pieces, so the counters of a letter or the holes in a plate can be lined up with each other.

Which pieces take part follows the rule the commands already use: the picked ones if any are picked, and otherwise all of them. A piece is reached from its row in the [Layers panel](layers-panel), or by double-clicking it on the canvas.

See [Compound paths](edit-compound-paths) for what the pieces of a spline are.

## When it refuses

The commands are all or nothing. If any selected object cannot move as a unit, nothing moves at all and Locus names the objects that blocked it. A half-applied align is worse than none, because it re-spaces the row against an object that never moved.

Two things cause a refusal:

- **An object that cannot move as a unit**: one built on a glider, a locked object, one managed by the node graph, or a group.
- **Two selected objects that share a free point.** Moving one would drag the other, so neither would land where it was asked to.

> [!IMPORTANT]
> **Sharing a point? Detach first.**
> That second refusal is the one you can do something about. Select the object you want to free and run **Edit > Detach** before aligning. It copies the defining points to new free points of its own, so the object keeps its exact shape but stops depending on the points it was sharing, and the two can then be moved independently. See [Duplicate, detach & ownership](duplicate-detach).

< Previous: [The Transformations panel](transformations-panel) | Next: [Duplicate, detach & ownership](duplicate-detach) >

## Related

- [Selecting objects](selection): how to build the selection first.
- [Transform tools](transform-tools): move, scale and rotate the points a construction rests on.
- [Keyboard shortcuts](shortcuts) | [Duplicate, detach & ownership](duplicate-detach)
