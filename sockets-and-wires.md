<!-- breadcrumb -->
<table width="100%"><tr>
<td align="left" width="100%">

[Home](Home) › Sockets & wires

</td>
<td align="right" nowrap>

‹ Previous: [How the node graph works](overview) | Next: [Adding & connecting nodes](adding-nodes) ›

</td>
</tr></table>

# The Nodes Window

<!-- /breadcrumb -->

# Sockets & wires

*How the node graph encodes data types — the socket colours and shapes, and what a wire's colour and thickness tell you.*

Every connection in the node graph carries **typed** data, and Locus encodes that type into how the socket and its wire *look*. Once you can read the colours and shapes, you can trace what any wire is carrying without clicking anything.

## Socket types — colour and shape

Each data type has its own **colour** and its own **shape**, so you can tell types apart even at a glance (and even if colour is hard to distinguish). A **wire is drawn in the colour of the type it carries**, so both ends and the line between them match.

<p align="center"><img src="images/diagrams/socket-types-legend.png" width="640" alt="The nine socket types, each shown with its shape and colour"></p>

| Type | Colour | Shape | What it carries |
|---|---|---|---|
| **Number** | `#9aa6b8` cool grey | small filled dot | a plain value |
| **Boolean** | `#e06c75` red | rounded square | an on/off flag |
| **String** | `#c792ea` purple | rounded capsule | text |
| **Point** | `#6aa6ff` blue | filled square | a position |
| **Curve** | `#f0a24e` amber | hollow ring | a line or contour |
| **Region** | `#5fd08a` green | diamond | a filled area |
| **Color** | `#ff8fd0` pink | triangle | an RGBA colour |
| **Any** | `#8c98ad` muted grey | hollow circle | a flexible socket that takes whatever you give it |
| **Trigger** | `#e8c547` yellow | button pad | a pulse that fires a node (a [Weave](node-weave)'s Calculate) |

## Wire colour follows the value

Because a wire takes its colour from the type it carries, colour-coding tells you the *flow* at a glance. The **Any** socket is the interesting case: it **adopts the type of whatever passes through it**. Wire a region into an `any` socket and that socket and its wire read as a region (green); wire in points and they read blue. The colour you see is the *live* type — so an `any` wire still tells you exactly what it's carrying.

## Wire thickness — one value vs. a list

Colour tells you *what type* a wire carries; **thickness tells you *how many*.** A wire carrying a **single value** is a thin line. A wire carrying **more than one thing** — several points, a whole set of tiles — is drawn **thick**, as a translucent casing around a solid core.

<p align="center"><img src="images/diagrams/wire-thickness-legend.png" width="260" alt="A thin wire (a single value) above a fat wire (a list — translucent casing around a solid core)"></p>

A fat wire is your cue that a **list** is moving down that connection, not a single item — which matters because one operation placed on a list applies across every item in it.

> [!TIP]
> If a wire looks heavier than its neighbours, it's carrying a list. Fat wires downstream of a node like [Collect](node-collect) or an [Array](node-array) tell you the list survived the operation.

## Related

- [How the node graph works](overview) — nodes, sockets, wires, and live evaluation
- [Adding & connecting nodes](adding-nodes)
- [Data-type reference](data-types)
