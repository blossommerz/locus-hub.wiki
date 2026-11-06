<!-- breadcrumb -->
[Home](Home) > [Combine](menu-combine) > Auto Region

< Previous: [Paint Region](combine-paint) | Next: [Union](combine-union) >

# Modeling Menus

<!-- /breadcrumb -->

<h1><img src="images/icons/cmd-combine-autoregion.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Auto Region (tool)</h1>

*Select crossing curves and get one live region for every enclosed face, all at once.*

<p align="center"><a href="images/diagrams/node-auto-region.png"><img src="images/diagrams/node-auto-region.png" width="334" alt="Auto Region node diagram"></a></p>

**Menu:** Combine > Auto Region  |  **Node:** [Auto Region](node-auto-region)  |  **In depth:** [Regions & booleans](regions-booleans)

Select segments, arcs, circles, lines and rays that cross each other, and Locus fills **every enclosed face** at once. Where [Region](combine-region) asks you for one tidy closed loop and gives you one region, Auto Region takes the tangle as it is, works out where the curves cross, and hands back a region for each cell they bound.

Adjacent faces **share their points and edges**, so the result is a proper subdivision rather than a stack of separate shapes that happen to touch. Move one of the original curves and every face that touches it updates together, with no gap opening along the shared edge.

**Every face arrives named and numbered.** The regions come back carrying names in the standard scheme rather than as unnamed shapes, so they can be found in the [Layers panel](layers-panel) and referred to afterward without being labeled by hand first.

< Previous: [Paint Region](combine-paint) | Next: [Union](combine-union) >

## Related

- **In the node graph:** [Auto Region](node-auto-region) - the same faces, built as a node.
- [Region](combine-region) - one region from one closed loop, when that is all you need.
- [Regions & booleans](regions-booleans) - what to do with the regions once you have them.
