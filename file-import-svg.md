<!-- breadcrumb -->
[Home](Home) > [File](menu-file) > Import SVG

< Previous: [Import Image](file-import-image) | Next: [Export Selected as SVG](file-export-svg) >

# Modeling Menus

<!-- /breadcrumb -->

<h1><img src="images/icons/cmd-file-import-svg.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Import SVG (command)</h1>

*Bring in an SVG as exact outline paths.*

**Menu:** File > Import SVG  |  **In depth:** [Importing artwork](import)

Brings an SVG in as baked outline paths: the real lines, arcs and Beziers, not a re-traced approximation of them.

What arrives is a **path**, named `Pth`, and a path cannot be edited. [Convert to Spline](edit-convert-to-spline) makes an editable [spline](splines) from it and keeps the original, hidden.

Baked means the paths arrive as finished geometry rather than as a live construction, so they have no parents to edit back through.

It adds to the design you have open rather than replacing it. See [Append](file-append) for the same idea with a `.locus` file.

< Previous: [Import Image](file-import-image) | Next: [Export Selected as SVG](file-export-svg) >
