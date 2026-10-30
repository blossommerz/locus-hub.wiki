<!-- breadcrumb -->
[Home](Home) > [Construct](menu-construct) > Points: Intersection

< Previous: [Circle Tangent to...](draw-circle-tangent-to) | Next: [Combine](menu-combine) >

# Modeling Menus

<!-- /breadcrumb -->

<h1><img src="images/icons/cmd-construct-intersection.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Points: Intersection (command)</h1>

*A point where two objects cross.*

<p align="center"><a href="images/diagrams/node-intersection-points-effect.png"><img src="images/diagrams/node-intersection-points-effect.png" width="440" alt="Two overlapping circles with point blue dots at the two points where their boundaries cross."></a></p>

**Menu:** Construct > Points: Intersection  |  **Node:** [Intersection Points](node-intersection-points)  |  **In depth:** [Canvas basics](canvas)

Click the two objects; Locus drops a point at each crossing and keeps them live as the objects move.

Puts a real point where two objects cross, so the crossing becomes something you can build on rather than somewhere you have to aim.

That is most of what a construction is: two curves cross, the point where they meet anchors the next step, and because it is derived rather than placed it stays correct when anything upstream moves.

Two objects can cross in more than one place. You get a point at each one.

## Segments and rays answer as the lines they lie on

Two segments that never actually touch still have a crossing, and this command will name it. A segment and a ray are each read as the whole straight line they lie on, so the point lands where those carriers meet, which may be well off the end of either one.

That is deliberate. A crossing is a fact about two directions, and being able to point at it without first dragging both segments out until they touch and then trimming them back is most of what the command is for.

**Arcs and circles are not extended.** An arc answers only along the sweep you drew, and a circle is the whole circle anyway. Only the straight kinds have a carrier to fall back on.

**Snapping does not do this**, and that is deliberate too. If it did, every pair of non-parallel segments in a drawing would gain a snap target where their carriers meet, usually in empty space well away from the work, and on a dense pattern that is most pairs.

The node does not do it either. See below.

< Previous: [Circle Tangent to...](draw-circle-tangent-to) | Next: [Combine](menu-combine) >

## A touch counts, and a shared stretch does not

- **A line exactly tangent to a curve reports the single touch it has.** It used
  to report no intersection at all.
- **Two curves that share a stretch report no crossing**, which is the right
  answer. They used to report thousands.

## Related

- **In the node graph:** [Intersection Points](node-intersection-points) - the same idea as a node, but **not the same answers**: the node reads only what is drawn, so two segments that miss each other give it nothing.
