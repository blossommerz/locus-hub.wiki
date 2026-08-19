<!-- breadcrumb -->
<table width="100%"><tr>
<td align="left" width="100%">

[Home](Home) › Construction macros

</td>
<td align="right" nowrap>

‹ Previous: [Field-aware nodes](field-nodes) | Next: [The .locus file](locus-format) ›

</td>
</tr></table>

# Macros

<!-- /breadcrumb -->

# Construction macros

*Capture a construction as a reusable recipe, then stamp it anywhere with a few clicks.*

A macro is a **reusable recipe** for something you build on the construction canvas. Draw a small assembly once — a bezel, a scalloped edge, a rivet-and-loop, whatever you find yourself repeating — turn it into a macro, and from then on you can stamp fresh copies with a couple of clicks. Each stamp stays **live and associative**: move one of the points you clicked to place it and the stamp updates, just like any other construction.

## Defining a macro

You define a macro from something you've already built. The idea is to tell Locus which points are the **inputs** (the anchors you'll click when stamping) and which shapes are the **result** you want reproduced.

1. **Select the input points** — the handful of points the recipe hangs off. These become the macro's parameters.
2. **Enter the isolation view.** Locus dims everything except the objects that actually descend from those points, so you see only what the macro can affect. Anything unrelated is greyed out and can't be picked by mistake.
3. **Click the result shapes** you want the macro to produce. These are the targets — the finished geometry the recipe rebuilds each time.
4. **Name it, and confirm.** You give the macro a name, and can add a short prompt for each input so that when you replay it later, Locus tells you what to click for each one.

Locus captures just the steps between your inputs and your targets — nothing unrelated comes along. Any point outside the recipe that it leaned on gets baked in so the macro is fully self-contained.

## Replaying a macro

Run a saved macro from the top-level **Macro** menu: **Macro ▸ Library** lists every macro you've saved — pick one to replay it. Locus then walks you through the inputs one at a time — one **click per parameter**, in order, showing the prompt you wrote:

- **Click an existing point** to anchor the stamp there, or
- **Click empty space** to drop a fresh point on the spot.

Once you've supplied every input, the macro **stamps** — it rebuilds the whole recipe against your clicked points as a live, associative copy. Move any of those anchor points afterward and the stamp follows. The whole placement, including any new points you dropped, counts as a **single undo step**.

> [!TIP]
> Because a stamp stays associative, macros are great for parts you'll want to tweak in place — place a dozen, then nudge the anchor points until each sits right, with the geometry updating as you go.

## Stamping several in a row

For placing many copies, the **Run Macro** repeating tool keeps going instead of stopping after one. Click the inputs, it stamps, and it immediately re-arms and asks for the next set — stamp after stamp — until you press **Esc** to stop.

Crucially, **each stamp is its own undo step**. Place nine copies and undo takes them back one at a time, nine to eight to seven, rather than wiping the whole batch at once.

## The macro library

Saved macros live in a **global, persistent library** on your machine — build a recipe once and it's available in **every** document from the **Macro ▸ Library** menu, not just the file you made it in. On the desktop app the library persists between sessions, so your macros are still there next time you open Locus.

A macro you define is also **embedded in the document** you made it in, so it travels with that file if you share it.

## Macro or cluster?

Both let you reuse work, but they operate on different layers:

- A **macro** is a recipe over the **construction canvas** — the sketch surface where you draw points, lines, and shapes by hand. You stamp it by clicking anchor points on the canvas.
- A **[cluster](clusters)** is a reusable bundle in the **node graph** — the wiring layer. You drop it in and connect its inputs and outputs like any other node.

Reach for a macro when you're repeating a hand-built construction; reach for a cluster when you're packaging a stretch of node wiring.

## Related

- [Clusters](clusters) — reusable bundles on the node-graph side.
