<!-- breadcrumb -->
[Home](Home) > [Clusters](clusters) > Auto Mirror

< Previous: [Output](node-cluster-output) | Next: [Auto Array](auto-array) >

# Clusters

<!-- /breadcrumb -->

<h1><img src="images/icons/clusters.png" width="60" alt="Cluster icon">&nbsp;&nbsp;&nbsp;Auto Mirror (library cluster)</h1>

*Geometry in, a flush 2 x 2 mirrored block out - the mirror axes come from the geometry's own edges.*

<p align="center"><a href="images/diagrams/auto-mirror.png"><img src="images/diagrams/auto-mirror.png" width="313" alt="Auto Mirror cluster node: a Geometry input and a Block output"></a></p>

**Category:** [Cluster](clusters) | **Add menu:** Cluster > Library > Auto Mirror, or search for **Library: Auto Mirror**

Drop in a motif and Auto Mirror reflects it across its own right edge, then reflects that pair across its top edge, and hands back all four copies as one block. Because the axes are the edges of the motif's [bounding box](node-bounding-box), the copies sit exactly flush - no gap, no overlap - whatever the motif's size or shape. It is the quickest way to turn a quarter-tile into a full symmetric tile.

## Inputs

- **Geometry** (any): the motif to mirror. Points, curves, regions or a mix; everything wired in is treated as one shape.

## Outputs

- **Block** (any): the four copies - original, mirrored right, and both mirrored up - as a single group.

## How it is built

Double-click the cluster to see it: a [Bounding Box](node-bounding-box) node measures the input, one [Mirror](node-mirror) reflects across the box's **Right** edge (keeping the original), a second Mirror reflects that pair across the box's **Top** edge, and a [Collect](node-collect) joins the two pairs. There is nothing hidden - it is the same construction you would wire by hand, saved so you don't have to.

> [!TIP]
> **Make it yours**
> Because it is a library cluster, you can drop it in, double-click to edit, and save your own variant - say, one that mirrors across the Left and Bottom edges instead, or adds a half-turn. See [Working with clusters](clusters).

< Previous: [Output](node-cluster-output) | Next: [Auto Array](auto-array) >

## Related

- [Auto Array](auto-array) - the companion cluster: a grid of copies stepping by the motif's own width and height
- [Bounding Box](node-bounding-box) - the node that supplies the mirror axes
- [Mirror](node-mirror) - the reflection it uses
- [The 17 wallpaper groups](wallpaper-groups) - for a full symmetry group rather than a single mirrored block
