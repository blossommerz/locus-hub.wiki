<!-- breadcrumb -->
[Home](Home) > The .locus file

< Previous: [Field-aware nodes](field-nodes) | Next: [Saving & opening](save-open) >

# Saving, Exporting & Files

<!-- /breadcrumb -->

# The .locus file

*What Locus Studio stores in a saved design, and why it reopens exactly as you left it.*

A Locus design saves to a single, self-contained file. One file holds everything about the design - nothing lives in a sidecar or a separate library you have to keep next to it.

## What's inside

A `.locus` file stores three things together:

- **Your construction**: every point, line, circle, arc, region, and boolean you've drawn, exactly as placed.
- **Your node graph**: the generator side of the design: the nodes and the wires between them.
- **The bridge between them**: the links that record which node output produced which piece of geometry on the drawing.

Because all three travel together, a saved design is complete on its own. You can move it, back it up, or hand it to another machine, and it reopens as one intact document.

## Re-evaluation on open

Anything your nodes generate is recomputed when you open the file. The stored result is what you see immediately, but the node graph re-evaluates so the design is live again the moment it loads - ready to adjust, not frozen.

This is why a generated pattern comes back correct even after edits elsewhere in the node graph: the file remembers the recipe, not just the picture.

## A file carries the version that wrote it

**A newer build reads every older drawing. An older build will not read a newer
one.** Open a drawing saved by a later version and the older app refuses it and
says so by name: it reports that the file was written by a newer version, and which
version it reads up to. It does not open it halfway or drop anything quietly.

Going the other way has always been fine. The current build opens every older
drawing and converts what needs converting on the way in, so a file only ever moves
forward. Worth knowing if you keep two machines on different builds: save on the
newer one and the older one will turn the file down.

One visible side effect of the current format: a **node output** holding overlapping
filled shapes may stack the opposite way round to an older build, because a node
output follows the stacking of the document now rather than the order the graph
happened to build it in.

## The file extension

New designs save with the **`.locus`** extension.

Older designs saved as **`.locus.json`** still open normally - you don't need to convert them. When you save such a file again, keep whichever name you prefer; both are recognized.

> [!TIP]
> Treat the `.locus` file as the master. Exports like SVG or DXF are one-way, flattened snapshots for output - they don't carry your construction or node graph back. Keep the `.locus` if you'll want to edit the design later. See [Exporting SVG](export-svg) and [Exporting DXF](export-dxf).

< Previous: [Field-aware nodes](field-nodes) | Next: [Saving & opening](save-open) >

## Related

- [Saving & opening](save-open)
- [Versioning](versioning)
