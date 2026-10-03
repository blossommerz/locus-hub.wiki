<!-- breadcrumb -->
[Home](Home) > [Construct](nodes-construct) > Perpendicular Bisector

< Previous: [Parallel](node-parallel) | Next: [Angle Bisector](node-angle-bisector) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-perpendicular-bisector.png" width="60" alt="Perpendicular Bisector node icon">&nbsp;&nbsp;&nbsp;Perpendicular Bisector (node)</h1>

*The line perpendicular to segment AB through its midpoint.*

<p align="center"><a href="images/diagrams/node-perpendicular-bisector-effect.png"><img src="images/diagrams/node-perpendicular-bisector-effect.png" width="440" alt="Points A and B joined by segment AB; the node draws the line through AB's midpoint at 90 degrees to it, with equal tick marks on the two halves and a right-angle mark at the midpoint."></a></p>

<p align="center"><a href="images/diagrams/node-perpendicular-bisector.png"><img src="images/diagrams/node-perpendicular-bisector.png" width="334" alt="Perpendicular Bisector node diagram"></a></p>

**Category:** [Construct](nodes-construct) | **Add menu:** Construct > Perpendicular Bisector

There are two ways to hand it the segment to bisect, and you use **one or the other**: wire a ready-made **Segment**, or give it the two endpoints as **Point A** and **Point B**. If a segment is wired, it takes priority and the two point inputs are ignored; with nothing on Segment, the node falls back to A and B.

## Inputs

- **Segment** (curve): a segment (or any geometry containing straight segments) whose endpoints set the segment to bisect. Built this way, the bisector tracks those endpoints as they move. Every straight segment wired in yields its own bisector.
- **Point A** (point) / **Point B** (point): the fallback, used only when no segment is wired: the bisector crosses the midpoint of A->B at a right angle. Point lists pair index-for-index, one line per pair.

## Outputs

- **Line** (curve): the perpendicular bisector line.

## What it is for

Every point on this line is the same distance from both ends of the segment, which is what makes it the classical way to find a center. Cross the bisectors of two chords and you have the center of the circle they belong to.

It is also the axis to reflect across when you want two points to swap places, so it feeds [Mirror](node-mirror) when the symmetry comes from the geometry rather than from an axis you drew.


< Previous: [Parallel](node-parallel) | Next: [Angle Bisector](node-angle-bisector) >

## Related

- **In the modeling view:** [Line: Perpendicular Bisector](construct-perpendicular-bisector) - construct the same perpendicular bisector directly on the canvas.
