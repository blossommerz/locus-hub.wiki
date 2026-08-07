# Core concepts

*The ideas the rest of the manual assumes — construction vs. graph, exact geometry, associativity, and the compass-and-straightedge law.*

A handful of ideas run through everything in Locus. Understanding them once makes the
rest of the manual click.

## Construction vs. graph

Locus has **two ways to make geometry**, and they're complementary:

- **Construction** (Modeling window) — you build objects by hand, each defined
  relative to others: a midpoint *of* two points, a tangent *to* a circle, an
  intersection *of* two lines. It's direct and visual.
- **Graph** (Nodes window) — you describe geometry as a flow of data through nodes.
  It's parametric and repeatable: one slider can drive a hundred copies.

Neither replaces the other. You typically **draw a motif by construction** and then
**repeat and vary it in the graph**.

## Everything is associative

Objects remember how they were defined. A perpendicular bisector *knows* it bisects a
particular segment; move the segment and the bisector moves. In the graph, changing an
upstream value re-evaluates everything downstream. You rarely edit geometry directly —
you edit the **definitions**, and the geometry follows.

## Exact lines and arcs

All geometry is **analytic** — real lines and arcs with exact math behind them, not
polylines pretending to be curves. The boolean kernel (union / intersect / difference)
returns **true arcs**, so cut paths stay smooth and corners meet cleanly at any zoom.

## The compass-and-straightedge law

The Modeling canvas follows one design law:

> Nothing in the construction that a **compass and straightedge** couldn't do.

No typing in an angle, no protractor, no numerically-placed vertices. This is a
deliberate constraint that keeps constructions honest and, for pattern work, exact.
It has real consequences — for example, **most regular polygons can't be built this
way at all** (see [Regular polygons & the C&R principle](regular-polygons)).

> [!NOTE]
> **The graph is a parametric layer**
> The compass-and-straightedge law governs the **construction** canvas. The **node
> graph** is a parametric layer that intentionally goes further — offsets, booleans,
> arbitrary-angle rotation and arrays, grids, image-driven fields. Think of the canvas
> as the pure construction and the graph as the machine that repeats and varies it.

## Units

Locus works internally in millimeters — the scale of the physical pieces it's built
to cut. Where measurements surface, they're in that fabrication-minded scale.

## The bridge

The two windows exchange geometry through two nodes:

- **Realize** takes the graph's geometry and makes it *real* in the model.
- **Reference** takes a model object and feeds it *into* the graph.

Everything you build ultimately flows across this bridge. See
**[Bridging Modeling & Nodes](realize)**.
