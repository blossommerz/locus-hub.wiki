<!-- breadcrumb -->
[Home](Home) > [Construct](menu-construct) > Mirror

< Previous: [Scale & Rotate](transform-scale-rotate) | Next: [Select](menu-select) >

# Modeling Menus

<!-- /breadcrumb -->

<h1><img src="images/icons/cmd-tool-mirror.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Mirror (tool)</h1>

*Reflect the selected objects across an axis.*

<p align="center"><a href="images/diagrams/node-mirror-effect.png"><img src="images/diagrams/node-mirror-effect.png" width="440" alt="An L-shaped object on the left and its reflection on the right, mirrored across a dashed axis line drawn between an Axis Start point and an Axis End point."></a></p>

**Menu:** Construct > Mirror

Pick the object(s) or group to reflect - click them in the tool, or select them first - then click the **mirror axis**: a line, segment, or ray, or two points to define it. Locus reflects a copy of each target across that axis and selects the results, leaving the originals in place. The reflection is a real construction, so you can keep building on it.

## A spline reflects as a copy

Mirror reflects a [spline](splines), with one difference from every other kind:
the reflection is a **copy** and does not follow the original afterward.

The reason is the same one that runs through splines generally. Every other kind
is rebuilt on reflected **points**, which is what keeps it following; a spline's
anchors are records inside the path, with no points to hang a live reflection
off. Copying is what the model allows today, and it is what mirroring a motif
wants anyway.

The exception is a bound anchor, which does stay live, because the construction
point driving it reflects like any other point.

An imported path is not offered. Reflecting stored curves rather than anchors is
its own piece of work, and nothing has needed it.

< Previous: [Scale & Rotate](transform-scale-rotate) | Next: [Select](menu-select) >
