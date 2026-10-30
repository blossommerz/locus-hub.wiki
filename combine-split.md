<!-- breadcrumb -->
[Home](Home) > [Combine](menu-combine) > Split Regions

< Previous: [Difference](combine-difference) | Next: [Split Curves](combine-split-curves) >

# Modeling Menus

<!-- /breadcrumb -->

<h1><img src="images/icons/cmd-bool-split.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Split Regions</h1>

*Shatter overlapping regions into a group of separate, editable regions.*

**Menu:** Combine > Split Regions  |  **In depth:** [Regions & booleans](regions-booleans)

Select two or more overlapping regions, or click them in turn, then run Split. Every piece of overlap becomes a region of its own, and the results arrive as a group you can pull apart, restyle, or delete one piece at a time.

**A spline comes back as a curve.** A shape that goes through Split comes back as
the curves it is, not as a long run of tiny straight pieces, so the pieces stay
editable as drawn. Where a curve cannot be recovered the straight pieces are
kept, so the worst case is the old result and never a wrong curve.

> [!IMPORTANT]
> **Split is a bake, not a live operation.** Unlike [Union](combine-union), [Intersect](combine-intersect) and [Difference](combine-difference), the pieces do not track their sources. Move the originals and the pieces stay where they are. To take the change, run Split again. See [Baking](bake).

< Previous: [Difference](combine-difference) | Next: [Split Curves](combine-split-curves) >
