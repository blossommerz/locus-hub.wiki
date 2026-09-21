<!-- breadcrumb -->
[Home](Home) > [Clusters](clusters) > Auto Array

< Previous: [Auto Mirror](auto-mirror) | Next: [Realize](realize) >

# Clusters

<!-- /breadcrumb -->

<h1><img src="images/icons/clusters.png" width="60" alt="Cluster icon">&nbsp;&nbsp;&nbsp;Auto Array (library cluster)</h1>

*Geometry in, a flush grid of copies out - the spacing comes from the geometry's own width and height.*

<p align="center"><a href="images/diagrams/auto-array.png"><img src="images/diagrams/auto-array.png" width="313" alt="Auto Array cluster node: Geometry, Count X and Count Y inputs and a Block output"></a></p>

**Category:** [Cluster](clusters) | **Add menu:** Cluster > Library > Auto Array, or search for **Library: Auto Array**

Drop in a motif, say how many copies you want across and up, and Auto Array tiles it edge to edge. The step in each direction is the motif's own extent - its [bounding box](node-bounding-box) width for X and height for Y - so the copies always sit flush, with no spacing to measure and nothing to retune when the motif changes. Resize the motif and the grid re-spaces itself.

## Inputs

- **Geometry** (any): the motif to repeat. Everything wired in is treated as one shape.
- **Count X** (number): how many copies across. Defaults to 3.
- **Count Y** (number): how many copies up. Defaults to 3.

## Outputs

- **Block** (any): all the copies as a single group. Copies are not welded together; each keeps its own outline.

## How it is built

Double-click the cluster to see it: a [Bounding Box](node-bounding-box) node measures the input, and its **Width** and **Height** are wired straight into an [Array](node-array) node's X and Y spacing, with your two counts wired to its counts. That is the whole trick - a plain Array whose spacing is supplied by the geometry instead of typed in.

> [!TIP]
> **When you want a gap, or an overlap**
> Auto Array is deliberately flush. For breathing room between copies, double-click in and put a [Math](node-math) node between Width and the spacing (Width + 2, say), or just use [Array](node-array) directly with your own spacing.

< Previous: [Auto Mirror](auto-mirror) | Next: [Realize](realize) >

## Related

- [Auto Mirror](auto-mirror) - the companion cluster: a 2 x 2 mirrored block flush at the motif's edges
- [Bounding Box](node-bounding-box) - the node that supplies the spacing
- [Array](node-array) - the node it wraps
- [The 17 wallpaper groups](wallpaper-groups) - repeat with a symmetry group rather than a plain grid
