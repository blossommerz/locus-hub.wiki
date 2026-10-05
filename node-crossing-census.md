<!-- breadcrumb -->
[Home](Home) > [Combine](nodes-combine) > Crossing Census

< Previous: [Weave](node-weave) | Next: [Stability Sweep](node-stability-sweep) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-crossing-census.png" width="60" alt="Crossing Census node icon">&nbsp;&nbsp;&nbsp;Crossing Census (node)</h1>

*List every crossing in a lattice, with the angles the strands leave it at.*

<p align="center"><a href="images/diagrams/node-crossing-census.png"><img src="images/diagrams/node-crossing-census.png" width="334" alt="Crossing Census node diagram"></a></p>

**Category:** [Combine](nodes-combine) | **Add menu:** Combine > Crossing Census

A diagnostic. It draws no shapes and changes nothing. It answers one question: what does the solver actually see in this lattice, crossing by crossing.

Reach for it when [Weave](node-weave) comes back with fewer crossings than the picture obviously has, or with defects you cannot account for. The census is the same topology Weave works from, laid out where you can read it.

## Press Calculate

Like [Weave](node-weave), this node has a **Calculate** button and does nothing until you press it. The result is parked until you press it again, is not stored in the saved document, and needs the desktop app. The button reads Recalculate once something upstream has moved.

## Inputs

- **Calculate** (trigger): the button.
- **Geometry** (any): the lattice, broken at its crossings by [Split Curves](node-split-curves). Without that pass there are no meetings of ends to count and the census comes back empty.
- **Tol** (number, editable, 0.001): how close two ends must be to count as the same meeting point. The same meaning as Weave's Tol, with a tighter default, so a census run at the default is stricter than a weave run at its own.

## Outputs

- **Crossings** (point): one point per crossing found.
- **Report** (string): the list.

## What the Report says

The first line is the count. Then one line per crossing, giving the four directions the strands leave in, and two numbers, **pairA** and **pairB**: the angle between each pair of opposite arms.

Those two numbers are the point of the whole node.

- **Near 180** means the two arms of that pair really are opposite: the strand runs straight through the crossing, which is what a strand is supposed to do.
- **Far from 180** means the arms are skewed round, so what looks like two strands crossing is closer to a pinwheel. A weave can still be solved there, but the shadows will sit oddly, and this is usually the reason.

A crossing missing from the list is more informative still: it means the ends near it did not resolve into one meeting point, which is a Tol problem rather than a drawing problem. [Stability Sweep](node-stability-sweep) is how you fix that.

## What it counts, and what it does not

The census counts **four-end crossings only**. [Weave](node-weave) is more generous: it also reads an eight-end tangency meeting as a crossing when the eight ends fall into four tight pairs. Those never appear here.

So the two nodes disagreeing is not a bug and is worth knowing how to read: crossings that Weave reports as **v8-as-v4** are precisely the ones the census leaves out.

< Previous: [Weave](node-weave) | Next: [Stability Sweep](node-stability-sweep) >

## Related

- [Weave](node-weave): what the census is a diagnostic for.
- [Stability Sweep](node-stability-sweep): the other diagnostic, and where Tol comes from.
- [Split Curves](node-split-curves): the pass that has to run before either of them says anything.
