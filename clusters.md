<!-- breadcrumb -->
[Home](Home) > Working with clusters

< Previous: [Inspect](node-data-box) | Next: [Input](node-cluster-input) >

# Clusters

<!-- /breadcrumb -->

<h1><img src="images/icons/clusters.png" width="60" alt="Clusters icon">&nbsp;&nbsp;&nbsp;Clusters</h1>

*Collapse a recipe into one reusable node you can edit, save, and stamp.*

A **cluster** collapses a whole sub-recipe into a single node. Instead of a tangle of a dozen nodes, you get one tidy node with just the sockets that matter - and you can reuse it across designs.

## Making a cluster

<p align="center"><a href="images/diagrams/cluster-before.png"><img src="images/diagrams/cluster-before.png" width="100%" alt="A node graph building a perpendicular bisector: a reference segment s1 feeds Explode Segment, whose Start and End points feed two Circle: Center Point nodes; the two circles feed Intersection Points, whose two points are pulled out by two Item at Index nodes and joined by a Line node."></a></p>

<p align="center"><a href="images/diagrams/cluster-after.png"><img src="images/diagrams/cluster-after.png" width="100%" alt="The same graph after Group Selection: the eight construction nodes are replaced by a single stacked cluster card labeled Perp Bisector with a Cluster tag, exposing just a Segment input and a Line output, wired from s1 to a Preview."></a></p>

Select the nodes you want to bundle and run **Group Selection** - from the **Cluster menu** (buttons at the top of the menu, both in the native menu bar and the in-window menu) or from the node search. Locus wraps them into one cluster node, keeping every connection to the rest of the node graph intact. To take it apart again, select the cluster and run **Ungroup Selection** - you get the original nodes back, wired exactly as before.

*Before - a perpendicular-bisector recipe: eight nodes turning one segment into the line that bisects it.*

*After **Group Selection** - the eight nodes collapse into one **Perp Bisector** cluster, showing only the sockets that matter: a **Segment** in, a **Line** out.*

## Editing inside a cluster

<p align="center"><a href="images/diagrams/cluster-inside.png"><img src="images/diagrams/cluster-inside.png" width="100%" alt="Inside the Perp Bisector cluster. A breadcrumb reading Root then Perp Bisector sits in the top-left. The construction runs left to right between two boundary nodes: a Segment Input node on the left and a Line Output node on the right, which declare the cluster's Segment and Line face sockets."></a></p>

**Double-click a cluster's body** to step inside and edit its child nodes in place. A breadcrumb trail (Root > Cluster > ...) across the top shows how deep you are; click a crumb or press **Esc** to pop back out. Clusters can nest, so you can descend through several levels.

*Inside the cluster - the breadcrumb (**Root > Perp Bisector**) shows where you are and gets you back out. The **Input** and **Output** nodes at either end are what declare the cluster's face sockets.*

Edits inside a cluster flow back out immediately - your pattern in the model window keeps updating as you work, and saving is always correct even mid-edit.

## Input and Output sockets

A cluster's sockets come from special **Cluster Input** and **Cluster Output** nodes that live inside it. Each Input pulls a value in from the parent; each Output pushes a result back out. Add them from the Cluster category while you're inside a cluster.

**A socket is named after what feeds it.** Making a cluster used to leave its
sockets reading `in1`, `in2`, `out1`. They now read like the thing on the other end
of the wire, **Series Values** or **Geometry**, the same labels a long wire gets
when it is sent down a relay bus. Both sides are named from the port the wire
leaves: an input's source sits outside the cluster, an output's sits inside it.
Two sockets that would end up with the same name are numbered, **Geometry 2**, and
a socket with nothing resolvable to name it after keeps the old `in1` or `out1`.

> [!NOTE]
> Working in a language other than English, a socket name can read half
> translated: the node half of the name comes through and the port half does not.
> It is filed.

**The order is a number, not a position.** Each Input and Output carries an **Order** value, and that number alone decides where its socket sits on the cluster's face, counting from the top. Renumber it and the socket moves. Dragging a node around inside the cluster does not reorder anything; it works the other way round, and [Tidy Layout](organizing) restacks them to match their numbers.

**Inputs and outputs are numbered separately**, so each face starts at 1.

A proxy carrying no number at all sorts to the **end** of its face. That is what you see in a drawing made before the numbers existed: opening one keeps every number the file already had and gives the rest a number each, counting on from the highest in use, in the top-to-bottom order they were already drawn in. So the face does not move when an older drawing opens; it just stops depending on the layout.

### Inline-editable inputs

If a cluster input feeds a plain number inside - a count, or the Deskew option below - its socket becomes **inline-editable**: double-click it and type a value, no wiring required. Inputs that carry geometry stay wire-only, since there's nothing to type for a shape.

An untouched socket shows the value it is **actually running on**. It used to draw **0** while the node inside quietly used its own default, which made a socket look unset when it was not. Where you will notice: the symmetry clusters' **Repeat** sockets read **3** rather than 0. They always arrayed 3. Only the number on the socket was wrong.

## Reuse across designs

Save a finished cluster once and stamp it into any file. **Right-click a cluster** to save it - **Save to Library** (keep it in Locus for reuse) or **Save to File** (write it out to share). A library cluster appears both in the node search as **Library: &lt;name&gt;** and under the **Cluster menu's Library flyout**, which lists every saved cluster ready to drop in. On the desktop app the library **persists between sessions**, so your saved clusters are there next time you open Locus.

Dropped instances are fully self-contained - the recipe travels inside the cluster, so a saved file carries everything it needs with no outside dependency.

### User vs. Library

The Cluster menu's Library flyout is split into two labeled sections:

- **User**: clusters you've saved yourself, on top.
- **Library**: the built-in clusters Locus ships with (the 17 wallpaper-group clusters and their `rand` variants, the compass-and-straightedge construction clusters, and two layout helpers, [Auto Mirror](auto-mirror) and [Auto Array](auto-array)), below.

A section is only shown when it has something in it. Saving your own cluster under a name that matches a built-in doesn't overwrite the built-in - your save is silently kept as your own (Locus renames it, adding "copy" if needed) so a shipped default can never be shadowed by a stale save, and a Locus update to a built-in cluster always reaches you.

## Deskew on wallpaper-group clusters

The wallpaper-group clusters whose lattice is slanted - p1, p2, cm, cmm, p3, p6, p3m1, p31m, and p6m - expose a **Deskew** input. Set it to **1** or **2** to straighten the repeat block so it sits square to the page rather than following the oblique or hexagonal lattice angle: 1 squares up `V1` (the columns), 2 squares up `V2` (the rows), and 0 leaves the block as the lattice makes it - the same three values as the Deskew pulldown on [Array: Directed](node-array-directed). The eight always-rectangular groups don't offer it, because their block is already square.

> [!CAUTION]
> **The presets named `p3m1` and `p31m` are swapped.** Each one builds the
> pattern the other is named for. Until that is corrected, a drawing that needs
> `p3m1` has to be started from the preset labeled `p31m`, and the other way
> round. What the two groups are is set out correctly in
> [Wallpaper groups](wallpaper-groups); it is the pair of labels on the presets
> that is the wrong way round.

## Symmetry-group clusters weld their tile edges

Every wallpaper-group cluster (all 17 groups, plain and `rand`) **welds coincident tile edges by default** - the seams where one repeated copy meets the next are dissolved into a single edge rather than left as two overlapping edges sitting on top of each other. That's what keeps a line-based export clean: no doubled lines to trace twice, no gap where floating-point rounding leaves a hairline crack between tiles.

The weld isn't exposed on the cluster's face - it's set on the internal tiling node. If you need the unwelded seams (say, to select and inspect individual tile edges), double-click into the cluster and turn Weld off on that node directly.

> [!CAUTION]
> **Confirm against the build**
> Which groups expose Deskew, whether weld is on by default, and the exact set of wallpaper-group clusters available, may differ in your version - check what's actually on the cluster in front of you.

## Cluster vs. Group

Two things sound similar but do different jobs:

- A **cluster** is functional: it packages real nodes into one reusable node with its own sockets, editable inside and saveable to the library.
- A **Group** is cosmetic: a colored backdrop that tidies the canvas without collapsing anything. See [Keeping the node graph tidy](organizing).

## The cluster Input and Output nodes

Inside a cluster, these two nodes declare its sockets - they're only available while you're editing a cluster.

<img src="images/icons/node-cluster-input.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Input](node-cluster-input)** - declare a cluster input socket.

<img src="images/icons/node-cluster-output.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Output](node-cluster-output)** - declare a cluster output socket.

< Previous: [Inspect](node-data-box) | Next: [Input](node-cluster-input) >
