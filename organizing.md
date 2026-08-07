# Keeping the graph tidy

*Groups, relays, auto-layout, and other tools for a legible node graph.*

A pattern recipe grows quickly. These tools keep a dense graph readable — all of them are cosmetic, so none of them changes what your pattern evaluates to.

## Groups

Wrap a set of nodes in a **Group**: a coloured, labelled box drawn behind them that fits itself around its members. Press **⌘G** to group your selection and **⌘⇧G** to remove a group. Recolour or rename it from its label chip or right-click menu. Groups are saved with your file, and moving a group carries its members with it.

> [!NOTE]
> A Group here is purely a visual backdrop for organising the canvas. It's different from a cluster, which collapses nodes into one reusable node — see [Clusters](clusters).

## Relays

A **Relay** is a small pass-through capsule that reroutes and labels a wire without changing its value. Double-click a wire to splice one in, then right-click it to Insert, Rename, or Delete. Use relays to give a long connection a name, or to bend it cleanly around other nodes.

## Tidy Layout

Press **⌘L** to auto-arrange the whole graph. Locus lays the nodes out in clean left-to-right layers with generous spacing so the wires have room to breathe and route around each other. It's one step, so a single **⌘Z** reverts it if you don't like the result.

## Wire waypoints

You can shape a wire by hand:

- **Alt-click** a wire to drop a waypoint on it.
- **Drag** a waypoint to reshape the curve; the wire flows smoothly through it.
- Select a waypoint and press **Delete** to remove it.

Move a single node and its waypoints stay put while the ends follow the sockets. Move a whole group or multi-selection and the interior hand-routed wires travel along with the nodes.

## Select upstream and downstream

To grab a whole branch, use **⌘U** to add everything feeding *into* your selection (upstream) and **⌘⇧U** to add everything that *depends on* it (downstream). Both are also in a node's right-click menu. Handy for selecting a sub-recipe before grouping or moving it.

## Undo for the node graph

The node editor keeps its **own** undo history, separate from the model's — up to 100 steps. A whole drag or edit counts as a single step, and every kind of change is covered: adding, deleting, wiring, editing a value, grouping, and reshaping waypoints. Use **⌘Z** to undo and **⌘⇧Z** to redo while the Nodes pane is active.

## Disable a node

Right-click a node and choose **Disable** to bypass it without deleting it. A disabled node greys out with a dashed edge and simply passes its input straight through to its output, as if it weren't there — great for comparing a pattern with and without one step. Right-click again and choose **Enable** to switch it back on.

> [!TIP]
> Nodes that take several inputs — like the boolean operations — pass all of them through when disabled, so bypassing one never silently drops part of your geometry.
