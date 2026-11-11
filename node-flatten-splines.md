<!-- breadcrumb -->
[Home](Home) > [Combine](nodes-combine) > Flatten Splines

< Previous: [Compound Path](node-compound-path) | Next: [Data](nodes-data) >

# Node Library

<!-- /breadcrumb -->

# Flatten Splines (node)

*Merge overlapping pieces into the single outline they draw.*

**Category:** [Combine](nodes-combine) | **Add menu:** Combine > Flatten Splines

## Inputs

- **Geometry** (any): the pieces to merge.

## Outputs

- **Geometry** (any): the merged outline, with the counters it keeps.

## What it is for

A motif drawn as four overlapping sub-splines becomes one. It is the node twin of [Flatten](flatten) on the modeling side.

- **It merges everything handed to it**, not group by group, and that is deliberate. The mirrored halves of a motif are separate regions that overlap each other, so merging within each region would leave the two halves unmerged. Feed it a whole pattern and it merges the whole pattern, which means it belongs **before** whatever repeats the motif rather than after.
- **Fewer than two closed pieces cannot overlap**, so a single piece comes straight back as it arrived.
- **Open runs pass through untouched.** Folding one would close it with an edge nobody drew.
- Where two mirrored halves meet, a merge can leave a sliver enclosing almost nothing. Anything that small draws nothing at all, so it is dropped rather than left to make one shape look like two.
- **Not the [Flatten](node-flatten) node**, which drops list structure and leaves the geometry alone.

## Do it before a Preview

[Preview](node-preview) fills by parity, so overlapping pieces cancel there and a shape previews with notches it does not have. Merging first is what makes the preview match the shape.

< Previous: [Compound Path](node-compound-path) | Next: [Data](nodes-data) >

## Related

- [Flatten](flatten): the same job on the modeling side
- [Union](node-union): merge two regions rather than everything at once
- [Compound Path](node-compound-path): one shape with holes, not one outline
- [Preview](node-preview): why parity matters