<!-- breadcrumb -->
<table width="100%"><tr>
<td align="left" width="100%">

[Home](Home) › Exporting DXF

</td>
<td align="right" nowrap>

‹ Previous: [Exporting SVG](export-svg) | Next: [Importing artwork](import) ›

</td>
</tr></table>

# Saving, Exporting & Files

<!-- /breadcrumb -->

# Exporting DXF

*Export your design as DXF for CAD, CAM, and machine interchange.*

DXF is the common exchange format for CAD and CAM tools and many machine controllers. Locus can export your selection as DXF in two flavors, so you can match whatever software or machine is on the other end.

## How to export

Select what you want, then choose **File ▸ Export ▸ DXF** and pick a flavor. Like SVG, only the selected objects are exported, and the file is written straight to disk — a Finder Save panel in the desktop app, or a direct download in the browser. The export is in millimetres.

## The two flavors

- **R12** — the older, most widely compatible flavor. Choose this for maximum compatibility with older CAD/CAM software and machine controllers. Curved paths (ellipses and Bézier curves) come across as fine multi-point outlines rather than true curves.
- **R2000** — a newer flavor that keeps curves **exact**: ellipses stay ellipses and Bézier curves stay true splines. Choose this when your downstream tool understands modern DXF and you want the smoothest possible geometry.

> [!TIP]
> If you're not sure what the receiving machine accepts, start with **R12** — it's the safe, universal choice. Move up to **R2000** when you need curves to stay mathematically exact and you know the other side supports it.

## Layers come across

Each object's top-level group name becomes its **layer** in the DXF file. Organizing your work into named groups before exporting gives you a tidy, layered file on the CAD/CAM side — no extra step needed.

## When to choose DXF over SVG

- Your CAD or CAM software expects DXF (many do).
- Your machine or CAD tool reads DXF but not SVG.
- You want the geometry organized onto named layers for a downstream toolchain.

For most uses and for handing art to illustration tools, [SVG](export-svg) is usually simpler. Both come out exact and in millimetres — the choice is about what the other program prefers.

> [!NOTE]
> You can also export a single node's geometry directly: right-click a node and choose **Export as… ▸ DXF (polyline)** or **DXF (spline)**, without realizing it onto the drawing first.

## Related

- [Exporting SVG](export-svg)
- [Importing artwork](import)
