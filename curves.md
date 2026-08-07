# Bézier curves & paths

*How Locus stores and displays smooth Bézier curves and baked multi-segment paths alongside its exact lines and arcs.*

Most of what you build in Locus is made from lines and arcs — the two shapes a compass and straightedge produce, and the two the geometry engine treats as exact. Alongside them, Locus can also carry **Bézier curves** and **paths**: smooth, freeform shapes that come in from outside the exact construction world. This page explains what they are and how they behave.

## Bézier curves

A cubic Bézier is the smooth curve you know from vector drawing apps. It runs between two endpoints, and its bend is shaped by two **handle points** that pull the curve toward them without the curve ever touching them. Move a handle and the curve flexes; the endpoints stay put.

In Locus, a Bézier curve is stored **exactly** — the endpoints and both handles are kept as precise coordinates, and they move, rotate, scale, and mirror faithfully with everything else in your design. When a curve takes part in an operation that needs straight-edge math — filling a region, offsetting, filleting — Locus quietly approximates it with a fine chain of short straight segments for that calculation only. Your stored curve stays smooth and exact; the flattening happens behind the scenes. And when you export to SVG, each curve is written back out as a true curve, so a round trip stays faithful.

> [!CAUTION]
> **Confirm against the build**
> Bézier curves are currently supported for **storing and displaying** geometry — the app can hold and draw them. Interactive tools for drawing a curve by hand or dragging its handles are not part of this stage yet. Treat curves as geometry that arrives already formed rather than something you sketch freehand, and confirm the current create/edit options against your build.

## The Path object

A **path** is a single self-contained shape that strings several segments together — any mix of straight lines, arcs, and Bézier curves — into one continuous outline. Think of it as a baked shape: it carries its own exact geometry rather than being pinned to a set of construction points, so it stands on its own the way a detached object does.

Because a path is self-contained, it saves and loads cleanly with the rest of your design, selects and deletes like any other object, and is picked up correctly when you zoom to fit. A closed path can be filled; an open one draws as an outline.

## How they sit with lines and arcs

Lines and arcs remain the exact backbone of Locus — they are what the construction tools produce and what every measurement and boolean operation reads directly. Bézier curves and paths ride alongside them as a way to bring in and hold smooth, freeform shapes without disturbing that exact core. When precision math is needed, curves are approximated just for that step; everywhere else, they stay smooth. This keeps the "draw exact geometry, add freeform where you need it" balance intact.
