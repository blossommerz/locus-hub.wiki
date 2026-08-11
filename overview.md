# How the node graph works

*Understand nodes, sockets, wires, and live evaluation in Locus Studio.*

In Locus Studio you build a pattern by wiring together small building blocks called **nodes**. Each node does one job — makes a number, rotates a shape, gathers items into a list — and you connect them so that the result of one feeds into the next. The whole arrangement is your recipe, and it stays live: change one value and everything that depends on it updates.

## Nodes and sockets

Every node has **input sockets** on its left and **output sockets** on its right. Wires carry a value out of one node's output and into another node's input. An input holds a single wire — connecting a new one replaces whatever was there before. When an input has no wire, it falls back to the value you type into it directly, so many nodes are usable without wiring anything in.

Connections can't loop back on themselves. The graph always flows forward, from sources toward results.

## Typed sockets and wire colours

Sockets are **typed** so that only compatible things connect. Each type carries its own colour *and* shape, and a **wire is drawn in the colour of the type it carries** — so both ends and the line between them are colour-coded, and you can read the flow at a glance:

- **Number** — a plain value · cool grey `#9aa6b8`, a small filled dot
- **Boolean** — an on/off value · red `#e06c75`, a rounded square
- **String** — text · purple `#c792ea`, a rounded capsule
- **Point** — a position · blue `#6aa6ff`, a filled square
- **Curve** — a line or contour · amber `#f0a24e`, a hollow ring
- **Region** — a filled area · green `#5fd08a`, a diamond
- **Color** — an RGBA colour · pink `#ff8fd0`, a triangle
- **Any** — a flexible socket that accepts whatever you give it · muted grey `#8c98ad`, a hollow circle

An **any** socket adopts the type of whatever flows through it. If a region passes through, that socket and its wire read as a region (green); if a list of points passes through, they read as points (blue). The colour you see is the *live* type, so you can trace what a wire is actually carrying just by looking at it — no need to click anything.

## Wire thickness: single values vs. lists

Colour tells you *what type* a wire carries; thickness tells you *how many*. A wire carrying a single value is drawn as a thin line. When a wire carries more than one thing — several points, several tiles — it's drawn **thick**, with a translucent casing around a solid core. A fat wire is your cue that a whole list is moving down that connection, not a single item. This matters because one operation placed on a list applies across every item in it.

> [!TIP]
> If a wire looks heavier than its neighbours, it's carrying a list. Fat wires downstream of a node like Collect or Rotate tell you the list survived the operation.

## Live evaluation

The graph recomputes as you work. Behind the scenes it's a one-way flow — nothing feeds back into itself — and Locus only recalculates the parts that changed. Edit a value and just that node and everything **downstream** of it refresh; the rest is left untouched, so even a large graph stays responsive.

## Getting geometry in and out

Nodes work with abstract values, so your drawn geometry has to cross into the graph and back. A **Reference** node pulls a shape from your model into the graph as something the nodes can operate on, and a **Realize** step sends the graph's result back out into your model as finished geometry. See [Realize and Reference](realize) for how that hand-off works.
