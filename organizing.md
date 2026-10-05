<!-- breadcrumb -->
[Home](Home) > Keeping the node graph tidy

< Previous: [Sliders & number inputs](sliders) | Next: [Lists & collections](lists-collections) >

# The Nodes Window

<!-- /breadcrumb -->

# Keeping the node graph tidy

*Groups, relays, auto-layout, and other tools for a legible node graph.*

A pattern recipe grows quickly. These tools keep a dense node graph readable - all of them are cosmetic, so none of them changes what your pattern evaluates to.

## Groups

Wrap a set of nodes in a **Group**: a colored, labeled box drawn behind them that fits itself around its members. Press **⌘G** to group your selection and **⌘⇧G** to remove a group (on Windows, use **Ctrl** wherever these pages show **⌘**). Recolor or rename it from its label chip or right-click menu. Groups are saved with your file, and moving a group carries its members with it.

> [!NOTE]
> A Group here is purely a visual backdrop for organizing the canvas. It's different from a cluster, which collapses nodes into one reusable node - see [Clusters](clusters).

## Relays

A **Relay** is a small pass-through capsule that reroutes and labels a wire without changing its value. Double-click a wire to splice one in, then right-click it to Insert, Rename, or Delete. Use relays to give a long connection a name, or to bend it cleanly around other nodes. A new relay arrives already named after the node feeding it, so splicing one into a long wire labels that connection without you typing anything; rename it when the upstream name is not what you want the wire called.

A relay is the one node you cannot add from the node menu - splicing a wire is the only way to make one - which is why it lives here rather than in the [node library](node-library). It carries whatever the wire carries and passes it through unchanged, so adding or removing one never alters a result.

## Tidy Layout

<p align="center"><a href="images/diagrams/asanoha-recipe.png"><img src="images/diagrams/asanoha-recipe.png" width="100%" alt="Five stages, left to right: a compass-circle construction holding a small triangle A-E-C; that triangle offset inward to a thin rib; the triangle rotated into a three-fold unit; rotated again into a six-fold rosette; and the rosette tiled into a continuous asanoha field."></a></p>

<p align="center"><a href="images/diagrams/organizing-before.png"><img src="images/diagrams/organizing-before.png" width="100%" alt="A tangled node graph: cards overlapping and stacked on top of one another, short wires doubling back on themselves, no clear direction of flow."></a></p>

<p align="center"><a href="images/diagrams/organizing-after.png"><img src="images/diagrams/organizing-after.png" width="100%" alt="The same node graph after Tidy: the same cards and wires arranged in clean left-to-right layers, source nodes on the left flowing through Offset, Rotate, Segment and Array: Directed to a Preview on the right, with the wires routing cleanly between layers."></a></p>

Press **⌘L** to auto-arrange the whole node graph. Locus lays the nodes out in clean left-to-right layers with generous spacing so the wires have room to breathe and route around each other. It's one step, so a single **⌘Z** reverts it if you don't like the result.

Here's what that's worth on a real recipe. The node graph below builds an *asanoha* (hemp-leaf) pattern - one triangle, offset into a thin rib, rotated into a six-fold rosette, then tiled across the plane:

*Construction -> offset -> rotate x3 -> rotate x6 -> array - a dozen or so nodes.*

No single step is hard to wire. But nodes dropped onto the canvas as the idea takes shape - a slider here, a reference there, wherever there's room - pile up fast. Built in a hurry and left where it grew, that same recipe looks like this:

*Before - the recipe wired in a hurry: cards overlapping, wires doubling back on each other.*

One **⌘L**, and the same nodes and the same wires fall into clean left-to-right layers:

*After **⌘L** - the same nodes and the same wires, in clean left-to-right layers.*

## Wire waypoints

You can shape a wire by hand:

- **Alt-click** a wire to drop a waypoint on it.
- **Drag** a waypoint to reshape the curve; the wire flows smoothly through it.
- Select a waypoint and press **Delete** to remove it.

Move a single node and its waypoints stay put while the ends follow the sockets. Move a whole group or multi-selection and the interior hand-routed wires travel along with the nodes.

## Select upstream and downstream

To grab a whole branch, use **⌘U** to add everything feeding *into* your selection (upstream) and **⌘⇧U** to add everything that *depends on* it (downstream). Both are also in a node's right-click menu. Handy for selecting a sub-recipe before grouping or moving it.

## Marquee a bundle of wires

Drag a marquee across the node graph and you normally sweep up nodes. But when the box catches **no node at all**, it selects the **wires** it crosses instead - so you can rubber-band a loose bundle of connections and delete them in one move, without hunting each one down. Start the drag on empty canvas, draw the box over just the wires you want, and press **Delete** to cut them.

## Lock a node

Right-click a node and choose **Lock** to hold it in place. A locked node can't be moved or edited, so a part of the graph you've settled stays put while you work around it.

Locking is **dependency-aware and reaches across into the model**: locking a node also locks the model objects that node drives through a Reference. While the node is locked, those objects can't be moved or edited out from under it on the canvas - the recipe and the geometry it produces stay in step. Unlock the node and they're free again.

## Undo for the node graph

The node editor keeps its **own** undo history, separate from the model's - up to 100 steps. A whole drag or edit counts as a single step, and every kind of change is covered: adding, deleting, wiring, editing a value, grouping, and reshaping waypoints. Use **⌘Z** to undo and **⌘⇧Z** to redo while the Nodes pane is active.

## Disable a node

Right-click a node and choose **Disable** to bypass it without deleting it. A disabled node greys out with a dashed edge and simply passes its input straight through to its output, as if it weren't there - great for comparing a pattern with and without one step. Right-click again and choose **Enable** to switch it back on.

> [!TIP]
> Nodes that take several inputs - like the boolean operations - pass all of them through when disabled, so bypassing one never silently drops part of your geometry.

## Unwire a node

**Unwire** pulls a node out of a wire without deleting it: whatever feeds the node's first input is joined straight to its first output's destinations, so the flow closes up as if the node had stepped aside. It's the exact inverse of dropping a node onto a wire. You'll find it on a node's right-click menu, next to Disable.

Unwire keeps the node - it only detaches it from the pass-through path, leaving it on the canvas to drag onto another wire rather than rebuild. A source wired into one of its *other* inputs (a Slider on an Offset's Distance, say) travels with it. And the rejoin is type-checked like a hand-drawn wire: if the node's input and output are different types - Length takes geometry and gives a number - its neighbors are left unconnected rather than mis-wired.

< Previous: [Sliders & number inputs](sliders) | Next: [Lists & collections](lists-collections) >
