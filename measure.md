# Measuring

*Read distances, lengths, angles, and radii back out of your geometry as live values.*

Most of the time you feed numbers into a construction and geometry comes out. Measuring runs the other way: it reads a number back **out** of the geometry you've already built. Instead of hand-deriving a length or an angle you could simply measure, you point at the geometry and let Locus report it.

Because everything stays parametric, a measured value is live. When the construction it reads from moves, scales, or is reshaped, the measurement recomputes on its own. Measure the second-vertex span of a regular hexagon and you get its exact value; nudge the hexagon and the reading follows.

There are four kinds of measurement.

### Distance

Point to two points. Distance reports the straight-line gap between them.

### Length

Point to a piece of geometry. Length reports the total length of its curves added together — a straight edge counts as its span, a curved edge as its true arc length, and a closed shape includes the edge that closes it. Loose points on their own contribute nothing.

### Angle

Give it three points: one arm, the corner (vertex), and the other arm. Angle reports the interior angle at the corner, in degrees from 0 to 180. These are the same degrees the Rotate control uses, so a measured angle can drive a rotation directly.

### Radius

Point to a circle or an arc and Radius reports its radius exactly. Point to a straight edge instead and it reports that edge's length.

### Working cleanly with measurements

The reliable way to use measurements is one-directional: **measure upstream, consume downstream.** Read a value from an early part of your construction, then feed it forward into later parts — never back into the same geometry it came from. Kept that way, your measurements stay stable and predictable as the design changes.

> [!NOTE]
> Each of these four also exists as a node on the graph side (in the Data group), so you can wire a measured value straight into the parametric flow of a design rather than just reading it on the canvas.

> [!TIP]
> Since a measurement updates itself, use one as a live check while you tune a design — watch the number react as you drag, instead of re-measuring by hand each time.
