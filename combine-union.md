<!-- breadcrumb -->
[Home](Home) > [Combine](menu-combine) > Union

< Previous: [Auto Region](combine-autoregion) | Next: [Intersect](combine-intersect) >

# Modeling Menus

<!-- /breadcrumb -->

<h1><img src="images/icons/cmd-bool-union.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Union (tool)</h1>

*Merge two regions into one.*

<p align="center"><a href="images/diagrams/node-combine-union-effect.png"><img src="images/diagrams/node-combine-union-effect.png" width="420" alt="Two overlapping circular regions merged into one; the outer boundary is the result, in region orange, the original circles shown as neutral outlines."></a></p>

**Menu:** Combine > Union  |  **Node:** [Union](node-union)  |  **In depth:** [Regions & booleans](regions-booleans)

Pick two overlapping regions; Union merges them into a single region bounded by their outer edge.

The other way to build a complicated shape from simple ones: overlap them and fuse them, so the shared boundary between them disappears and one outline runs all the way round.

Order does not matter, and both selections have to be regions. If you have loose curves, make a region out of them first.

< Previous: [Auto Region](combine-autoregion) | Next: [Intersect](combine-intersect) >

## Related

- **In the node graph:** [Union](node-union) - apply the same union as a node.
