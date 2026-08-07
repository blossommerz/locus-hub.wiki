# Your first pattern

*A short hands-on walkthrough — build a small construction, then drive it from the node graph.*

This two-part walkthrough builds a small construction by hand and then feeds it into the node graph. It assumes a fresh, blank document, and precision doesn't matter yet — the goal is to feel how the pieces connect.

## Part 1: Your first construction

Part 1 shows the two ideas that make Locus tick: geometry stays **associative** — it updates the moment its inputs move — and a point can be **pinned to a curve** so it slides along it.

### Draw two points and a circle

1. Choose **Draw ▸ Points** and click twice on the canvas to drop two points. Then press **Esc**.

> [!IMPORTANT]
> **Press Escape between commands.** Escape does two things: it finishes the tool you're in, *and* it clears your current selection. That second part matters — most Locus commands will pick up whatever geometry you already have selected and use it as their input if they can, so a leftover selection can quietly feed into your next command and change what it does. Pressing **Esc** first gives each command a clean slate. Build the habit now: **command → Escape → next command.**

2. Choose **Draw ▸ Circle: Center Point**. Click the first point to set the center, then the second point to set the radius — a circle appears, passing through that second point. Then press **Esc**.

### Watch it stay connected

Grab either point and move it. The circle follows — drag the center and the whole circle slides; drag the outer point and the circle grows or shrinks. That's **associativity**: the circle remembers it's defined by those two points, so it updates whenever they do.

### Pin a point to the circle

1. Press **Esc** to clear any selection, then choose **Draw ▸ Segment**.
2. Click the point that sits **on** the circle, then click **anywhere along the circle itself** for the segment's far end. Because that second click lands on the circle, Locus binds the new point to it — a **glider** — and draws a segment between the two points. Then press **Esc**.

### Watch the glider stay locked

Grab the new point and move it. Instead of moving freely, it **slides along the circle** — it's locked to that curve, not to a fixed spot in space.

Now drag the original outer point again to resize the circle. The glider stays on the circle as it changes size — it's attached to the curve, so it travels wherever the curve goes.

That's the whole idea in one small sketch: every object remembers what defines it, and a point can ride a curve wherever that curve leads.

## Part 2: Using your geometry in nodes

Part 1 stayed in the Modeling window. Part 2 sends that geometry across into the Nodes window, where you can repeat and transform it — and it all stays connected to the construction you drew.

### Send the geometry into the graph

1. Press **Esc** to clear your selection. Then **Shift-click** the circle's **center point** and the **segment** you drew, so both are selected.
2. Choose **Edit ▸ Reference in Nodes**. Two nodes appear in the Nodes window, one for each object. Each carries a small **notch on its left edge** — the mark that it came from the Modeling window. (These are **[Reference](reference)** nodes: live pointers back to your construction.)

### Rotate it in the graph

1. Click into the Nodes window, then choose **Transform ▸ Rotate** to drop a Rotate node.
2. Drag from the **geometry** socket on your segment's node into the **geometry** socket on the Rotate node. Then drag the **center point's** node into the Rotate node's **center** socket.
3. Rotate spins the segment around that center point — by a set **angle**, repeated a set **count** of times.

### See what a node is doing

Click the **Rotate** node. Its result lights up in the Modeling window, so you can see the rotated copies. Double-click the node to change the **angle** and **count**, and watch the highlight update as you do.

Click off the node and the highlight disappears. That's the general rule: **select any node at any time to preview its output**, highlighted in the model — it's how you check what each step is producing.

### Keep the preview on screen

1. To keep a result visible even when nothing is selected, choose **Display ▸ Preview** to add a Preview node.
2. Plug the geometry flowing out of **Rotate** into the **Preview** node. The rotated copies now stay shown in the Modeling window on their own.

### It's all still live

Go back to the Modeling window and drag one of your points. The circle resizes, the segment and its glider follow, and the rotated copies update right along with them — the whole chain stays connected, from the first point you placed all the way through the node graph.
