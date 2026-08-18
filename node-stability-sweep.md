<!-- breadcrumb -->
[Home](Home) › [Data](nodes-data) › Stability Sweep

# Node Library

<!-- /breadcrumb -->

<!-- assets pending: images/icons/node-stability-sweep.png, images/diagrams/node-stability-sweep.png -->
<h1><img src="images/icons/node-stability-sweep.png" width="60" alt="Stability Sweep node icon">&nbsp;&nbsp;&nbsp;Stability Sweep (node)</h1>

*Diagnostic: sweep the clustering tolerance and count nodes. A flat plateau is the tol to use. Press Calculate to run.*

<p align="center"><img src="images/diagrams/node-stability-sweep.png" width="334" alt="Stability Sweep node diagram"></p>

**Category:** [Data](nodes-data) · **Add menu:** Data ▸ Stability Sweep

[Weave](node-weave)'s crossing detection depends on a clustering **tolerance** — too small and coincident points never merge, too large and distinct ones collapse together. Stability Sweep runs that clustering across a range of tolerances and counts the resulting nodes at each step, emitting **(tol, node count)** points you can plot. A flat **plateau** in the plot is the stable range — read the tolerance off it and feed that to Weave.

## Inputs

- **Calculate** (trigger) — run the sweep.
- **Geometry** (any) — the seam contours to inspect.
- **Tol Min** (number) — low end of the tolerance range.
- **Tol Max** (number) — high end of the range.
- **Steps** (number) — how many tolerances to sample across the range.

## Outputs

- **Tol → Nodes** (point) — one point per step (x = tolerance, y = node count); plot these to see the plateau.
- **Report** (string) — the sampled values as text.

## Related

- [Weave](node-weave) · [Crossing Census](node-crossing-census)
- [Data nodes](nodes-data)
