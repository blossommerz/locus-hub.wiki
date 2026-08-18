<!-- breadcrumb -->
[Home](Home) › Field-aware nodes

# Image-Driven Fields

<!-- /breadcrumb -->

# Field-aware nodes

*Which node inputs accept a value field, so an image can drive them per item.*

A **value field** is a number that varies across space (see
[The halftone pipeline](pipeline)). Certain node inputs accept a field in
place of a single number — when they do, the node samples the field **once per item**,
so every shape in a list gets its own value based on its position.

## Inputs that read a field

- **Scale** — factor per item (about each item's centroid). The canonical halftone
  driver.
- **Offset** — offset distance per item.
- **Circle** — radius per item.
- **Rotate** — angle (in degrees) per item.
- **Rectangle** — directed width per item.
- **Place** — the rotation and scale applied to each stamp, sampled at each target
  point.

## How to tell

If a numeric input accepts a field, wiring a field into it "just works" — the value
becomes per-item instead of uniform. Wire a plain number instead and the input behaves
normally (the same value everywhere).

> [!CAUTION]
> **The list grows**
> More inputs become field-aware over time (fillet/chamfer radius, array spacing, and
> others have been discussed). Confirm the current set against the build when finalizing
> this page.
