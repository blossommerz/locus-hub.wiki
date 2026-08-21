<!-- breadcrumb -->
[Home](Home) › Core concepts

‹ Previous: [Licensing & activation](licensing) | Next: [Interface tour](interface-tour) ›

# Getting Started

<!-- /breadcrumb -->

# Core concepts

*The ideas the rest of the manual assumes — construction vs. node graph, exact geometry, associativity, and the compass-and-straightedge law.*

A handful of ideas run through everything in Locus. Understanding them once makes the
rest of the manual click.

## Construction vs. node graph

Locus has **two ways to make geometry**, and they're complementary:

- **Construction** (Modeling window) — you build objects by hand, each defined
  relative to others: a midpoint *of* two points, a tangent *to* a circle, an
  intersection *of* two lines. It's direct and visual.
- **Node graph** (Nodes window) — you describe geometry as a flow of data through nodes.
  It's parametric and repeatable: one slider can drive a hundred copies.

Neither replaces the other. You typically **draw a motif by construction** and then
**repeat and vary it in the node graph**.

## Everything is associative

Objects remember how they were defined. A perpendicular bisector *knows* it bisects a
particular segment; move the segment and the bisector moves. In the node graph, changing an
upstream value re-evaluates everything downstream. You rarely edit geometry directly —
you edit the **definitions**, and the geometry follows.

## Exact lines and arcs

All geometry is **analytic** — real lines and arcs with exact math behind them, not
polylines pretending to be curves. The boolean kernel (union / intersect / difference)
returns **true arcs**, so paths stay smooth and corners meet cleanly at any zoom.

## The compass-and-straightedge law

The Modeling canvas follows one design law:

> Nothing in the construction that a **compass and straightedge** couldn't do.

No typing in an angle, no protractor, no numerically-placed vertices. This is a
deliberate constraint that keeps constructions honest and, for pattern work, exact.

> [!NOTE]
> **The node graph is a parametric layer**
> The compass-and-straightedge law governs the **construction** canvas. The **node
> node graph** is a parametric layer that intentionally goes further — offsets, booleans,
> arbitrary-angle rotation and arrays, grids, image-driven fields. Think of the canvas
> as the pure construction and the node graph as the machine that repeats and varies it.

## Units

Locus works internally in millimeters — the real-world size of the finished piece.
Where measurements surface, they're at that real-world scale.

## The bridge

<p align="center"><a href="images/diagrams/realize-reference-bridge.png"><img src="images/diagrams/realize-reference-bridge.png" width="100%" alt="Dataflow across the Modeling | Nodes divide: a drawn object in the Modeling window is pulled into the node graph by a Reference node (a live pointer, model → node graph), flows through node operations, and reaches a Realize node whose output is sent back into the model as realized geometry the node graph manages (node graph → model). Reference and Realize are the two opposite-direction bridges between the windows."></a></p>

The two windows exchange geometry through two nodes:

- **Reference** takes a model object and feeds it *into* the node graph.
- **Realize** takes the node graph's geometry and makes it *real* in the model.

Everything you build ultimately flows across this bridge. See
**[Bridging Modeling & Nodes](realize)**.

## Related

- [Community & support](community) — ask questions, share your work, and get a license.
