# Your first pattern

*A short end-to-end walkthrough — draw a motif, drive it from the node graph, and array it.*

This walkthrough touches both windows and the bridge between them. It assumes a
fresh, blank document. Don't worry about precision yet — the goal is to feel how the
pieces connect.

> [!CAUTION]
> **Confirm against the current build**
> The exact tool names, menu locations, and node names below are drawn from the
> feature notes and should be checked against the running app while writing the final
> copy. The *shape* of the workflow is correct; some labels may have moved.

## 1. Draw a motif in the Modeling window

1. Pick the **Circle** tool (center + point) and draw a small circle near the origin.
2. Pick the **Segment** tool and draw a couple of lines across it.

You now have a small hand-built motif. Drag any defining point — notice everything
built from it follows. That's the construction staying live.

## 2. Send it to the node graph

1. Select your motif's objects in the **Objects panel**.
2. Run **Reference in Nodes** (Edit menu or command palette). A **Reference** node
   appears in the Nodes window, pointing at your selection — a live handle on that
   geometry inside the graph.

## 3. Repeat it parametrically

1. In the Nodes window, add a **Grid** node (a field of points) and an **Array** (or
   **Place**) node.
2. Wire your **Reference** into the array, and the **Grid** into its point input, so
   a copy of the motif lands on every grid point.
3. Add a **Realize** node at the end and wire the array into it. **Realize** makes the
   graph's result into real geometry back in the Modeling window.

## 4. Adjust and watch it flow

Add a **Slider** and wire it into the grid's spacing (or the motif's size). Drag the
slider — the whole field updates live. This is the core loop of Locus: **draw once,
parameterize in the graph, and let changes ripple through.**

## 5. Export

When you're happy, **File ▸ Export SVG** writes exact vector paths — the file you'd
use for cutting, plotting, or any vector tool. See **[Exporting SVG](export-svg)**.

## Where to go from here

- Learn the drawing tools: **[The Modeling Window](canvas)**.
- Learn the graph: **[The Nodes Window](overview)**.
- Understand the bridge: **[Bridging Modeling & Nodes](realize)**.
