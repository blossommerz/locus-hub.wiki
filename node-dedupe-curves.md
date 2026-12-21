<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Dedupe Curves

< Previous: [Dedupe](node-dedupe) | Next: [Weld Vertices](node-weld-vertices) >

# Node Library

# Dedupe Curves (node)

Consolidate overlapping coverage on the same straight line or circle, even
when the source curves have different endpoints or were split in different
places.

**Category:** [Data](nodes-data) | **Add menu:** Data > Dedupe Curves


## What it does, and how it differs from Dedupe

[Dedupe](node-dedupe) asks whether one shape is a copy of another. Dedupe
Curves asks a different question: how much of each line and circle the
drawing actually covers.

An arc running from 0 to 90 degrees and another running from 45 to 135 on the
same circle are two different curves. Neither is a copy of the other, and yet
the 45 degrees they share is represented twice. No comparison between whole
shapes finds that at any tolerance, which is why raising Dedupe's tolerance
does not help.

Dedupe Curves files every line and arc under its **carrier** — the infinite
line it lies on, or the circle given by its center and radius — and merges
the intervals each carrier is covered by. Because the comparison is between
intervals rather than between curves, it also catches partial overlap, and
the same span split at different points by different operations.

Direction is ignored: an arc traversed one way and the same arc traversed the
other are one interval. Pieces that meet end to end on a shared carrier are
run together into a single curve, so the result is the longest run available
rather than a set of fragments.


## Inputs

| Port | Meaning |
|---|---|
| **Geometry** | Geometry whose curve coverage will be consolidated |
| **Tolerance** | Carrier-matching tolerance, editable; default `0.05` |


## Outputs

| Port | Meaning |
|---|---|
| **Geometry** | Consolidated line and arc intervals, with unsupported geometry carried through |
| **Merged** (number) | Number of redundant curves removed |
| **Splines** (number) | Number of cubic spline curves passed through without consolidation |

Loose points and rays pass through unchanged.


## Tolerance

Carrier geometry can differ by a small amount after geometric operations, so
two curves that lie on the same circle in principle may report centers and
radii that disagree slightly. Tolerance decides how close two lines, or two
arc centers and radii, must be before they are treated as the same carrier.

The default is `0.05`. A smaller value keeps near-but-distinct carriers
separate; a larger value can combine geometry intended to stay distinct. The
useful range is above the disagreement left by whatever produced the geometry
and below the smallest feature worth keeping.

A node already present in a saved drawing keeps the tolerance it was saved
with. Changing the default in a later version does not reach it, so a node
that appears to do nothing after an update may simply be running on its old
value. Set **Tolerance** on that node directly.


## Limits

Lines and circular arcs are consolidated. Cubic splines pass through
unchanged, because a spline has no canonical line or circle to file it under:
two splines tracing one path may carry entirely different control points,
split points and directions. Each skipped spline is counted on **Splines**,
so a result built from splines does not appear more complete than it is.

The output is curve geometry representing the merged intervals. Merging moves
where an interval begins and ends, so the original closed-shape grouping is
not preserved once intervals from several inputs have been combined.


## Measured example

A test pattern of 109 curves became 30 once redundant coverage was
consolidated, with total curve length falling from 3052.7 to 1794.4 units.


< Previous: [Dedupe](node-dedupe) | Next: [Weld Vertices](node-weld-vertices) >

## See also

- [Dedupe](node-dedupe): drop duplicate shapes that occupy the same place
- [Weld Vertices](node-weld-vertices): join vertices that sit a hair apart
- [Split Curves](node-split-curves): the opposite operation, cutting curves at their crossings
