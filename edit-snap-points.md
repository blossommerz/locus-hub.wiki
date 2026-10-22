<!-- breadcrumb -->
[Home](Home) > [Edit](menu-edit) > Snap to Points

< Previous: [Reference in Nodes](edit-reference-nodes) | Next: [Snap to Objects](edit-snap-objects) >

# Modeling Menus

<!-- /breadcrumb -->

<h1><img src="images/icons/cmd-edit-snap-points.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Snap to Points (command)</h1>

*While dragging, snap a point onto existing points.*

<p align="center"><a href="images/diagrams/node-edit-snap-points-effect.png"><img src="images/diagrams/node-edit-snap-points-effect.png" width="420" alt="A dragged point snapping onto an existing point, marked with a gold filled dot and outer ring."></a></p>

**Menu:** Edit > Snap to Points  |  **In depth:** [Canvas basics](canvas)

One of the four snap toggles, and the strongest of them. With it on, a point you are dragging jumps onto existing points as you come near, and a **gold dot with a ring** shows you which point it will land on before you let go.

It is on by default, and it applies while you **drag**. Placing a new point has its own rules, described on [Point](draw-point).

## It outranks the other snaps

When several things are within reach of the cursor, the order is fixed, and points come first.

1. An existing **point**, or a spline **anchor**.
2. A spline **handle** that is on screen.
3. An **intersection** of two objects.
4. A **guide crossing** an object.
5. An **alignment** with other points.
6. A **guide** on its own.

So a point wins over a crossing even when the crossing is nearer, which is deliberate: an existing point is a thing somebody put there, and landing exactly on it is almost always what was meant.

## A spline's handles are targets too

A drag also lands on the **handles** of a spline, not only on points and
anchors. When you are shaping a curve against its neighbor, the length and
direction of a handle are the design, and lining two of them up by eye is the
thing a snap exists to prevent.

Three limits keep it honest:

- **Only handles that are on screen.** A handle is drawn for a spline that is
  selected or open for editing, and nothing snaps to a control point nobody can
  see. An anchor carries no such limit, since an anchor is a real point on the
  outline whether its marker is drawn or not.
- **An anchor within reach wins.** Where both are near the cursor, the anchor
  takes it, because the outline passes through the anchor and merely leans
  toward the handle.
- **The handle you are dragging is left out**, along with any others traveling
  with it, or a handle would pin itself where it already was.

## Two details that save time

**Hidden points still catch.** The construction under a figure is usually hidden, and snapping to it is how you keep building on it, so hiding something does not take it out of the snap set. If a drag keeps landing somewhere you cannot see, a hidden point is why.

**A point cannot snap to its traveling companions.** When a drag moves several points at once, all of them are left out of the snap set, so the group cannot collapse onto itself and a point cannot chase its own old position.

Guides snap to points too, with the same priority: drag a guide and it lands on a point or a crossing rather than wherever the cursor stopped.

## When to turn it off

For placing something deliberately close to a point without joining it. Points snap from a few pixels away, and at a tight zoom that is a real distance, so a deliberate near miss needs the toggle off rather than a steady hand.

Turn it back on afterward. Most of what makes a construction hold together is points landing exactly on other points, and this is the toggle that does it.

< Previous: [Reference in Nodes](edit-reference-nodes) | Next: [Snap to Objects](edit-snap-objects) >
