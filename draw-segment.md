<!-- breadcrumb -->
[Home](Home) > [Draw](menu-draw) > Segment

< Previous: [Point](draw-point) | Next: [Line](draw-line) >

# Modeling Menus

<!-- /breadcrumb -->

<h1><img src="images/icons/cmd-tool-segment.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Segment (tool)</h1>

*A finite edge between two points.*

<p align="center"><a href="images/diagrams/node-draw-segment-effect.png"><img src="images/diagrams/node-draw-segment-effect.png" width="460" alt="A finite segment drawn between two clicked endpoints, badges 1 and 2."></a></p>

**Menu:** Draw > Segment  |  **Node:** [Segment](node-segment)  |  **In depth:** [Lines, rays & segments](lines)

Two clicks, one for each end. Or select two points that already exist and pick the tool: it reads the selection and joins them, no clicking required.

Each of those clicks goes through exactly what the [Point](draw-point) tool does, which is more useful than it sounds. Click an existing point and the segment takes that point rather than a new one beside it. Click a crossing and it takes a real intersection point, so the end stays on the crossing when the things that cross it move. Click on a curve and the end binds to the curve and slides along it. A segment can be anchored into the construction as it is drawn, without a separate step to attach it afterward.

**Finite means finite.** A segment reaches from one end to the other and no further, so snapping and the [Intersection Points](node-intersection-points) node find crossings only between its ends. If you want the crossing out past an endpoint, draw a [Line](draw-line) instead.

One deliberate exception, and it catches people: the [Points: Intersection](construct-intersection-point) command reads a segment as the whole line it sits on. Two segments that do not physically meet still have an intersection, and that command will make it. Snapping does not, which is why the canvas and that command do not always agree about how many crossings exist.

**The order of your clicks is the direction.** A segment runs from the first end to the second, and that is not decoration. An offset and a weave both read direction to tell one side of a curve from the other, and a segment wired into Move's Vector is a displacement, so the click order is the way you travel. [Reverse Direction](edit-reverse-direction) flips it later if you got it the wrong way round.

A segment is also a length. Where an input wants a radius or a distance, handing it a segment hands it that segment's length, and the two then stay in step: stretch the segment and whatever read it follows.

Hold Shift on the second click to lock the segment to an angle. [Constraining with Shift](constrain) has the detail, including the useful part, that a locked segment still finds the crossing it runs into rather than stopping a hair short of it.

< Previous: [Point](draw-point) | Next: [Line](draw-line) >

## Related

- **In the node graph:** [Segment](node-segment) - build the same segment as a node.
- [Lines, rays & segments](lines): which of the three to reach for.
- [Reverse Direction](edit-reverse-direction): flip which way a drawn segment runs.
