<!-- breadcrumb -->
[Home](Home) > [Combine](menu-combine) > Region

< Previous: [Combine](menu-combine) | Next: [Fill](combine-fill) >

# Modeling Menus

<!-- /breadcrumb -->

<h1><img src="images/icons/cmd-combine-region.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Region (tool)</h1>

*Make a filled region from an enclosed set of edges or points.*

<p align="center"><a href="images/diagrams/node-region-effect.png"><img src="images/diagrams/node-region-effect.png" width="500" alt="A set of curves forming a closed boundary is turned into a single filled region; a roof-with-a-gap example shows an unclosed boundary does not fill."></a></p>

**Menu:** Combine > Region  |  **Node:** [Region: Curves](node-region)  |  **In depth:** [Regions & booleans](regions-booleans)

Select an enclosed set of edges - or the points that define them - and Locus fills the area they bound into a single region. It updates live as the boundary moves; an unclosed boundary won't fill.

Where [Fill](combine-fill) asks you to click inside a space, Region asks you to select the boundary itself. Pick the edges, or the points behind them, and the area they enclose becomes solid.

That makes it the one to reach for when the space is awkward to click into, or when you want to be explicit about exactly which edges form the boundary.

< Previous: [Combine](menu-combine) | Next: [Fill](combine-fill) >

## Related

- **In the node graph:** [Region: Curves](node-region) - build the same region as a node.
