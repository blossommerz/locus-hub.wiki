<!-- breadcrumb -->
[Home](Home) > [Combine](nodes-combine) > Compound Path

< Previous: [Stability Sweep](node-stability-sweep) | Next: [Flatten Splines](node-flatten-splines) >

# Node Library

<!-- /breadcrumb -->

# Compound Path (node)

*Make one compound shape out of however many closed loops arrive.*

**Category:** [Combine](nodes-combine) | **Add menu:** Combine > Compound Path

## Inputs

- **Geometry** (any): the loops to compound.

## Outputs

- **Region** (region): one shape, with the nested loops reading as holes.

## What it is for

The node twin of [Make Compound Path](edit-compound-paths). Loops arriving from anywhere, separate branches, a list, several mirrored copies of one motif, become **one** shape, and their directions are then settled so the nested ones read as holes rather than as a second solid.

That second half is not a bonus. Two rings that both run the same way combine into a blob, and the hole is the whole reason for compounding them.

- **Open runs enclose nothing and are dropped**, as are points. [Region: Curves](node-region) is what closes runs that meet end to end, and handing them here instead is the mistake to watch for.
- **One shape carries one fill.** Every piece takes the style of the first loop that has one, so a compound whose hole is a different color from its outline is not a thing you can build.

< Previous: [Stability Sweep](node-stability-sweep) | Next: [Flatten Splines](node-flatten-splines) >

## Related

- [Make Compound Path](edit-compound-paths): the same job on the modeling side
- [Region: Curves](node-region): close runs that meet end to end
- [Correct Path Direction](node-correct-path-direction): settle directions without compounding
- [Regions & booleans](regions-booleans): what a hole is