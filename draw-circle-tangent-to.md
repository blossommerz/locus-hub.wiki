<!-- breadcrumb -->
[Home](Home) > [Construct](menu-construct) > Circle Tangent to...

< Previous: [Circle: Apollonius](construct-circle-tangent) | Next: [Intersection Point](construct-intersection-point) >

# Modeling Menus

<!-- /breadcrumb -->

<h1><img src="images/icons/cmd-tool-circleTangentTo.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Circle Tangent to... (tool)</h1>

*A circle at a centre you pick, sized to touch one other object.*

**Menu:** Construct > Circle Tangent to...  |  **Node:** [Circle Tangent to...](node-circle-tangent-to)  |  **In depth:** [Circles & arcs](circles-arcs)

Click the centre, then click the object the circle should touch: a circle, an arc, a segment, a ray or a line. Locus works out the radius that makes it tangent and draws it. Move the cursor to choose among the answers, then click to keep one.

## Two answers, and how to pick

A **round** target gives two circles with that centre: the **near** one, which stops at the target, and the **far** one, which carries on past it so that the target ends up enclosed, or so the new circle sits inside the target. Both are ghosted while you choose, and the cursor picks.

A **straight** target gives one answer, the perpendicular distance from the centre to the line the object lies on. A segment and a ray are taken as the full line they sit on, so the circle can touch beyond where the segment stops. With one answer there is nothing to choose between.

## When nothing can be drawn

Some centres have no answer at all, and Locus says so rather than drawing a wrong circle:

- The centre sits **on** a straight target, so there is no distance to be tangent at.
- The centre sits on a target circle's **own centre**, which is concentric: every circle with that centre either misses or crosses.
- The target has **no size**, a zero-radius circle or a zero-length segment.

## Not the same as Circle: Apollonius

Both tools make tangent circles, and they answer different questions:

- **This tool** fixes the **centre** and finds the radius. One object to touch.
- **[Circle: Apollonius](construct-circle-tangent)** fixes **three things to touch** and finds the centre and radius. That is the classical problem, and it can have up to eight answers.

< Previous: [Circle: Apollonius](construct-circle-tangent) | Next: [Intersection Point](construct-intersection-point) >

## Related

- **In the node graph:** [Circle Tangent to...](node-circle-tangent-to) - build the same circle as a node.
- [Circle: Apollonius](construct-circle-tangent) - the circle that touches three things at once.
- [Line: Tangent to Circle](construct-tangent) - the tangent **line** from a point.
