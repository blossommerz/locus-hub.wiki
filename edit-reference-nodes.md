<!-- breadcrumb -->
[Home](Home) > [Edit](menu-edit) > Reference in Nodes

< Previous: [Copy Style](edit-copy-style) | Next: [Snap to Points](edit-snap-points) >

# Modeling Menus

<!-- /breadcrumb -->

<h1><img src="images/icons/cmd-edit-reference-nodes.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Reference in Nodes (command)</h1>

*Add a Reference node in the node graph for each selected object.*

<p align="center"><a href="images/diagrams/realize-reference-bridge.png"><img src="images/diagrams/realize-reference-bridge.png" width="460" alt="A bridge schematic from the Modeling window into the Nodes window, carrying a selected object in as a Reference."></a></p>

**Menu:** Edit > Reference in Nodes  |  **In depth:** [Reference](reference)

Reference in Nodes drops a Reference node into the node graph for each selected object, so the node side can build on your hand-drawn geometry.

Reference a **group** and its members reach the graph in the order the Layers panel shows them, which is the order they paint: the group's bottom row is member 0, and its top row, the one that paints in front, is the last. They used to arrive the other way round, so a pattern built from a referenced group could put a shape in front that sits behind it on the canvas. A saved graph that picks a member by position sees that order change; one that picks by name does not.

You can also reference a **dimension**. A Reference node pointing at a dimension emits its **measured value as a number** into the graph, so a measured length or angle can drive what the nodes build. The Reference output's label follows the dimension's type - a length for aligned, horizontal, vertical, or radial dimensions, an angle for angular ones - and, because dimensions read live, the number updates as the geometry changes.

A **reference image** can be referenced too. The Reference node then carries the picture itself - not its rectangular frame - and its output reads Image, so [Image Sample](node-image-sample) and [Blur](node-blur) can work from an image you placed by hand.

< Previous: [Copy Style](edit-copy-style) | Next: [Snap to Points](edit-snap-points) >
