<!-- breadcrumb -->
[Home](Home) > [Combine](nodes-combine) > Auto Region

< Previous: [Region: Points](node-polygon) | Next: [Union](node-union) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-auto-region.png" width="60" alt="Auto Region node icon">&nbsp;&nbsp;&nbsp;Auto Region (node)</h1>

*Turn a pile of crossing curves into every enclosed region at once - the automatic sibling of Region.*

<p align="center"><a href="images/diagrams/node-auto-region.png"><img src="images/diagrams/node-auto-region.png" width="334" alt="Auto Region node diagram"></a></p>

**Category:** [Combine](nodes-combine) | **Add menu:** Combine > Auto Region

## Inputs

- **Geometry** (any): the curves to close into regions. They needn't meet end to end: a realized tiling, a net of crossing lines, overlapping shapes - anything with enclosed areas.
- **Tolerance** (number, editable): endpoints closer together than this are welded before the faces are found (default 0.001).

## Outputs

- **Regions** (region): every enclosed face, each handed back as its own filled region.

## What Auto Region does

Where [Region: Curves](node-region) needs a single, tidy closed loop, **Auto Region** takes a messy pile of curves and finds *all* the regions in it automatically. It **nodes every crossing** (splitting curves where they meet), **welds** endpoints within Tolerance, and returns **every enclosed face** as its own filled region. Curves that dangle and bound nothing are ignored, and **arcs stay arcs** - no sampling.

It's the same operation as the modeling canvas's paint-bucket [Fill](regions-booleans), except it hands back *all* the faces at once instead of just the one you click.

## Seam marks ride through

An edge you marked with [Mark as Seam](node-mark-as-seam) is still marked on the other side. That matters because [Weld Seams](node-weld-seams) only dissolves edges that carry the mark, so a drawing that loses its marks here has nothing left to dissolve, and two regions divided by a marked edge could never be fused.

The mark survives in both of the ways it can be disturbed:

- **A crossing that splits a marked edge** marks **each piece**. Auto Region nodes every crossing, so a seam that runs past another line is divided into parts, and a part that came off a seam is a seam.
- **Where two coincident copies of an edge meet**, a mark on **either one** marks the join. Tiles abutting along a shared edge each bring their own copy, and only one of them needs the mark.

Unmarked edges are left unmarked. Auto Region never adds a seam of its own.

< Previous: [Region: Points](node-polygon) | Next: [Union](node-union) >

## A spline comes back as a curve

A spline that goes through this comes back as **the curve it is**, not as a long
run of tiny straight pieces. On the canvas the difference was hard to see; in an
export one curve was dozens of segments. A shape of one curve and three straight
edges comes back as three edges and one curve.

Where a curve cannot be recovered the straight pieces are kept, so the worst
case is the old result and never a wrong curve.

## Related

- [Region: Curves](node-region): the manual sibling: one closed loop of edges -> one region.
- [Group by Shape](node-group-by-shape): sort the resulting regions into groups of the same shape.
- [Regions & booleans](regions-booleans): the modeling-view Fill and the region model.
