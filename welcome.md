# Welcome to Locus Studio

*What Locus Studio is, who it's for, and how its two windows fit together.*

Locus Studio is an application for designing **geometric patterns** parametrically.
It was built from scratch to replace a Rhino + Grasshopper + Orbi workflow with a
single tool that speaks the language of pattern directly — symmetry groups, exact
construction, and clean vector output for cutting.

## The two-window idea

Everything in Locus lives in one of two workspaces, and they're linked live:

- **The Modeling window** is a dynamic-geometry canvas in the spirit of *Zirkel und
  Lineal* (Z.u.L.) and *Compass and Ruler* (C.a.R.). You place points and build with
  segments, lines, rays, circles, arcs, bisectors, tangents, and booleans — each one
  a real construction that stays editable. Drag a defining point and everything built
  from it updates.

- **The Nodes window** is a dataflow graph in the spirit of Grasshopper, hand-built
  on canvas. Typed sockets carry data along wires from node to node — a slider into a
  circle radius, a grid into an array — and the result materializes back into the
  Modeling window.

You'll move between them constantly. A good mental model: **the Modeling window is
where you draw and decide; the Nodes window is where you parameterize and repeat.**

## What it's for

The end goal is **pattern for fabrication**. Locus knows about the 17 wallpaper
symmetry groups, can scatter tiles under controlled randomness, and can drive
geometry from an image to make halftone-style fields. Finished designs export as
**SVG** — clean, exact vector paths ready for a fiber laser.

## What geometry looks like here

Locus keeps geometry as **exact lines and arcs**, not polylines approximating
curves. Its boolean kernel returns true arcs from union, intersect, and difference.
In practice that means corners meet where they should and curves stay smooth at any
zoom — which matters when the output is a cut path.

## Where to go next

- **[Installing & launching](install)** — get the app running.
- **[A tour of the interface](interface-tour)** — what's on screen.
- **[Your first pattern](first-pattern)** — a full walkthrough.
- **[Core concepts](core-concepts)** — the ideas the rest of the
  manual assumes.
