<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Explode

< Previous: [Data](nodes-data) | Next: [Compare](node-compare) >

# Node Library

<!-- /breadcrumb -->

# Explode (node)

*Take a shape apart into the inputs of whatever made it.*

**Category:** [Data](nodes-data) | **Add menu:** Data > Explode

## Inputs

- **Geometry** (any): the shape, or group of shapes, to take apart.

## Outputs

The sockets are not fixed. They follow whatever is wired in, because exploding is the inverse of constructing and different shapes are built from different things.

## What it is for

Constructing runs one way: points and numbers go in, a shape comes out. Explode runs it backwards and hands you what the shape was built from, so you can build something new on the same foundations without redrawing them.

The sockets change to match. A circle drawn from a center and a point on it gives those two points back. The same circle drawn from a center and a radius gives a point and a number instead. A segment gives its two ends. It handles segments, lines, rays, arcs, circles, ellipses, elliptical arcs and polygons.

A shape with no record of how it was made is measured instead, so you still get something usable.

## Groups peel one layer

Wire a group in and Explode takes off a single layer rather than flattening it.

- A group all of one kind gives that kind's sockets, each carrying a list.
- A mixed group gives one socket per kind present, and each of those is itself a group. Wire it into another Explode to go a layer deeper.

## Replaces the six per-type nodes

Explode Segment, Line, Ray, Arc, Circle and Rectangle / Polygon are **retired**. They are gone from the menus, but they still load, so documents built with them keep working. Use Explode for anything new: it answers for every shape and takes a group apart a layer at a time.

< Previous: [Data](nodes-data) | Next: [Compare](node-compare) >
