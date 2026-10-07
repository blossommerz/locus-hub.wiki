<!-- breadcrumb -->
[Home](Home) > [Construct](nodes-construct) > Explode

< Previous: [Arrow Style](node-arrow-style) | Next: [Vertices](node-vertices) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-explode.png" width="60" alt="Explode node icon">&nbsp;&nbsp;&nbsp;Explode (node)</h1>

*Take a shape apart into the inputs of whatever made it.*

**Category:** [Construct](nodes-construct) | **Add menu:** Construct > Explode

## Inputs

- **Geometry** (any): the shape, or group of shapes, to take apart.
- **Kind** (pulldown, default **Auto**): Auto, Point, Segment, Line, Ray, Arc, Circle, Ellipse, Elliptical Arc, Shape. Which shape to read the input as.

## Outputs

On **Auto**, the sockets are not fixed. They follow whatever is wired in, because exploding is the inverse of constructing and different shapes are built from different things.

Pinned to a kind, the sockets **stop depending on the data**. They are there whether anything is wired in or not, and whatever arrives is read as that kind.

## Why you would pin the Kind

A cluster is edited with its inputs empty. So a node whose sockets only appear once data arrives has nothing to wire to while you are building, which made Explode almost unusable inside a cluster. Pinning the Kind is the fix: the sockets exist from the start, so you can wire them before any geometry is flowing.

Pinned to **Point**, every shape is read through one rule: give me its position. A segment hands back its start, a circle its center. That is exactly the rule the deprecated [Separate XY](node-separate-xy) used, which is why it is the replacement for it.

## What it is for

Constructing runs one way: points and numbers go in, a shape comes out. Explode runs it backward and hands you what the shape was built from, so you can build something new on the same foundations without redrawing them.

On Auto, because the sockets change, the node looks different for every kind of thing you feed it. The sections below show each one. In all of them the header stays the same neutral grey, because it is always the same node.

## A segment

<p align="center"><a href="images/diagrams/node-explode-kind-segment.png"><img src="images/diagrams/node-explode-kind-segment.png" width="334" alt="Explode with a segment wired in: Start and End points out."></a></p>

The two ends, as points.

## A line

<p align="center"><a href="images/diagrams/node-explode-kind-line.png"><img src="images/diagrams/node-explode-kind-line.png" width="334" alt="Explode with a line wired in: Point 1 and Point 2 out."></a></p>

The two points the line runs through. A line has no ends, so they are not called Start and End.

## A ray

<p align="center"><a href="images/diagrams/node-explode-kind-ray.png"><img src="images/diagrams/node-explode-kind-ray.png" width="334" alt="Explode with a ray wired in: Origin and Through points out."></a></p>

Where it starts, and a point it passes through. The far end runs on forever, so there is nothing there to hand back.

## An arc

<p align="center"><a href="images/diagrams/node-explode-kind-arc.png"><img src="images/diagrams/node-explode-kind-arc.png" width="334" alt="Explode with an arc wired in: Center, Start and End points plus a Radius number."></a></p>

Center, start and end as points, and the radius as a number. The radius comes out separately because it is a measurement, not a place.

## A circle

<p align="center"><a href="images/diagrams/node-explode-kind-circle.png"><img src="images/diagrams/node-explode-kind-circle.png" width="334" alt="Explode with a circle wired in: Center point and Radius number."></a></p>

Center and radius.

## An ellipse

<p align="center"><a href="images/diagrams/node-explode-kind-ellipse.png"><img src="images/diagrams/node-explode-kind-ellipse.png" width="334" alt="Explode with an ellipse wired in: Center, Major Axis and Minor Axis points."></a></p>

The three points that define it: center, major axis, minor axis. Not the hundreds of points it is drawn with, which would be useless to build on.

## An elliptical arc

<p align="center"><a href="images/diagrams/node-explode-kind-elliptical-arc.png"><img src="images/diagrams/node-explode-kind-elliptical-arc.png" width="334" alt="Explode with an elliptical arc wired in: Center, Major Axis, Minor Axis, Start and End points."></a></p>

The same three, plus where the arc starts and ends.

## A rectangle or polygon

<p align="center"><a href="images/diagrams/node-explode-kind-polygon.png"><img src="images/diagrams/node-explode-kind-polygon.png" width="334" alt="Explode with a polygon wired in: Corners as points and Edges as curves."></a></p>

Corners as points, edges as curves. Two views of the same shape, so you can build on whichever suits.

## A mixed group

<p align="center"><a href="images/diagrams/node-explode-kind-mixed.png"><img src="images/diagrams/node-explode-kind-mixed.png" width="334" alt="Explode with a mixed group wired in: Segments, Arcs and Points sockets, each holding a group."></a></p>

One socket per kind present, named in the plural, each holding a group of just that kind. The example shows segments, arcs and points; you get whichever kinds are actually there, in the order those kinds first appear in the group. So the sockets follow the group's own order rather than a fixed one, and rearranging what is inside the group rearranges them.

Explode peels one layer at a time rather than flattening. Wire one of these sockets into another Explode to go a layer deeper.

## Something a node made

<p align="center"><a href="images/diagrams/node-explode-kind-made.png"><img src="images/diagrams/node-explode-kind-made.png" width="334" alt="Explode with node-made geometry wired in: the maker's own inputs, here Count X, Count Y, Spacing X and Spacing Y."></a></p>

Geometry that came from a node is taken apart by that node's own record, so the sockets become the maker's inputs. The example is geometry from a Rectangular Grid, which gives back its counts and spacings. Those are things the shape alone could never tell you.

## A point

<p align="center"><a href="images/diagrams/node-explode-kind-point.png"><img src="images/diagrams/node-explode-kind-point.png" width="334" alt="Explode with a single point wired in: X and Y number sockets out."></a></p>

A point has no parts to take apart, but it does have a position, so that is what Explode
hands back: **X** and **Y**, as two numbers.

This is the same question [Separate XY](node-separate-xy) was built to answer, and asking it
through Explode means one node answers it alongside every other shape. Separate XY is
**deprecated** for that reason. It still loads, so documents built with it keep working, but use
Explode for anything new.

Empty geometry is the other end of the scale: nothing to report, so it passes through as
Geometry rather than failing.

## Replaces the six per-type nodes

Explode Segment, Line, Ray, Arc, Circle and Rectangle / Polygon are **deprecated**. They are gone from the menus, but they still load, so documents built with them keep working. Use Explode for anything new: it answers for every shape, including ellipses and elliptical arcs, which none of the six ever did.

One thing the deprecation note used to blur: Explode Rectangle / Polygon handed back a
shape's **edges**, and Explode does not, because those are different questions. Explode
answers what a shape was **built from**, which for a square is the two corners it was
drawn from. If you want its sides, take them from the **Edges** output on the node that
made the shape: [Square](node-square), the two [Rectangles](node-rectangle-directed),
[Region: Points](node-polygon) and both Regular Polygon nodes all hand back their region,
their edges and their corners together.

[Segment](node-explode-segment) | [Line](node-explode-line) | [Ray](node-explode-ray) | [Arc](node-explode-arc) | [Circle](node-explode-circle) | [Rectangle / Polygon](node-explode-polygon)

< Previous: [Arrow Style](node-arrow-style) | Next: [Vertices](node-vertices) >
