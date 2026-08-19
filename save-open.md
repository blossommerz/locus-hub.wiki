<!-- breadcrumb -->
<table width="100%"><tr>
<td align="left" width="100%">

[Home](Home) › Saving & opening

</td>
<td align="right" nowrap>

‹ Previous: [The .locus file](locus-format) | Next: [Exporting SVG](export-svg) ›

</td>
</tr></table>

# Saving, Exporting & Files

<!-- /breadcrumb -->

# Saving & opening

*Create, open, save, and merge Locus designs from the File menu.*

All file commands live in the **File menu** on the Modeling side of the window. From there you start new designs, reopen old ones, save your work, and pull another design into the one you're editing.

## The basics

- **New** — start a fresh, empty design.
- **Open** — load an existing `.locus` design.
- **Save** — write your current design back to its file.
- **Save As** — write a copy under a new name, leaving the original untouched.

In the desktop app these open the standard macOS Finder panels, so saving and opening feel like any other Mac program — you pick the folder and name yourself, anywhere on your disk.

## Open Recent

The File menu keeps a **Open Recent** list of the designs you've opened lately, most recent first. It's the quickest way back into whatever you were working on, and it finds those files wherever they were saved.

## Append — merging another design in

**File ▸ Append…** brings the contents of another saved `.locus` design *into* the document you already have open, instead of replacing it. The incoming design arrives wrapped in its own group, named after the file, so it stays tidy and easy to move or delete as a unit.

A few things worth knowing:

- Hand-drawn, point-based geometry comes in **live and editable** — you can keep adjusting it.
- Node-generated geometry comes in **frozen at its current shape** — the other design's node graph is not imported, only the resulting geometry (the same way importing an SVG brings in outlines, not a recipe).
- If any incoming names clash with objects you already have, the whole appended design gets a single number suffix so nothing collides — your existing work is never renamed or disturbed.

Appending is one undo step, and the new group is selected when it lands, so you can immediately reposition it.

> [!TIP]
> Append is the way to build a composite from parts — pull in a motif you saved earlier and arrange it alongside your current construction. It's the `.locus` counterpart to [importing SVG artwork](import).

## In the browser dev version

If you're running Locus in a browser rather than the desktop app, there are no native Finder panels. Instead the app saves into a local project folder and lists your saved designs by name in the File menu, where Save, New, and Open work from that list. Append works the same way, with its own list beside Open.

## Related

- [The .locus file](locus-format)
- [Importing artwork](import)
