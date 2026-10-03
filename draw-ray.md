<!-- breadcrumb -->
[Home](Home) > [Draw](menu-draw) > Ray

< Previous: [Line](draw-line) | Next: [Circle: Center Point](draw-circle) >

# Modeling Menus

<!-- /breadcrumb -->

<h1><img src="images/icons/cmd-tool-ray.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Ray (tool)</h1>

*A half-line from a start point through a second point.*

<p align="center"><a href="images/diagrams/node-draw-ray-effect.png"><img src="images/diagrams/node-draw-ray-effect.png" width="480" alt="A ray from a start point through a second point, with an arrowhead at the far end."></a></p>

**Menu:** Draw > Ray  |  **Node:** [Ray](node-ray)  |  **In depth:** [Lines, rays & segments](lines)

Click the start point, then a second point to set the direction. A ray only registers crossings on the **forward** half, ahead of its start.

A half-line: it starts somewhere and carries on forever in one direction. Scaffolding rather than shape, there to be crossed or measured against.

The forward-only rule is the thing to watch. A ray ignores anything behind its start point, so if a crossing you expect does not appear, the geometry is probably behind the ray rather than ahead of it. Swap the two clicks to turn it round.

< Previous: [Line](draw-line) | Next: [Circle: Center Point](draw-circle) >

## Related

- **In the node graph:** [Ray](node-ray) - build the same ray as a node.
