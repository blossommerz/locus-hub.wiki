<!-- breadcrumb -->
[Home](Home) › Bake

# Bridging Modeling & Nodes

<!-- /breadcrumb -->

# Bake — free the geometry

*Turn a node-made object into free, editable construction geometry.*

**Bake** takes an object the node graph created (via [Realize](realize)) and turns
it into **free, editable construction geometry** — detached from the node graph that made
it. It's the answer to "I like this node output; now let me edit it by hand."

## How it works

Select a realized (managed) object in the model and run **Bake** (Edit menu, palette,
or the model toolbar, next to Detach). Locus:

- **clones** the node's geometry into new free objects,
- tucks the defining points into a nested **"Scaffold"** sub-group so nothing is left
  loose (dragging the outer group carries the whole assembly),
- wraps it in a group named **"&lt;output&gt; (baked)"**, and
- **hides** the original node output (it reappears if you change the node graph inputs).

The bake is fully undoable.

## Bake vs. Detach

These are two different "cut it loose" operations, and the distinction matters:

- **[Detach](duplicate-detach)** severs an object from its **construction**
  lineage. It's construction-only — it deliberately skips node-owned (managed)
  objects.
- **Bake** severs a node-**made** object from the **node graph**.

The rule of thumb: **Detach cuts from the construction; Bake cuts from the node graph.**
