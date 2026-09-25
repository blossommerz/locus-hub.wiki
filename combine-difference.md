<!-- breadcrumb -->
[Home](Home) > [Combine](menu-combine) > Difference

< Previous: [Intersect](combine-intersect) | Next: [Split (Bake)](combine-split) >

# Modeling Menus

<!-- /breadcrumb -->

<h1><img src="images/icons/cmd-bool-difference.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Difference (tool)</h1>

*Subtract one region from another.*

<p align="center"><a href="images/diagrams/node-combine-difference-effect.png"><img src="images/diagrams/node-combine-difference-effect.png" width="420" alt="Region A minus region B: the crescent of A that B does not cover is kept as the accent result."></a></p>

**Menu:** Combine > Difference  |  **Node:** [Difference](node-difference)  |  **In depth:** [Regions & booleans](regions-booleans)

Pick two regions; Difference subtracts the second from the first, leaving the part of the first that the second doesn't cover.

Cuts one region out of another. The first region you pick is the one being cut; the second is the cutter.

Order matters here, unlike [Union](combine-union) and [Intersect](combine-intersect). Swap the two and you get the opposite piece, the part that was cut away instead of the part that survived.

< Previous: [Intersect](combine-intersect) | Next: [Split (Bake)](combine-split) >

## Related

- **In the node graph:** [Difference](node-difference) - apply the same difference as a node.
