<!-- breadcrumb -->
[Home](Home) > [Transform](nodes-transform) > Mirror

< Previous: [Scale](node-scale) | Next: [Offset](node-offset) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-mirror.png" width="60" alt="Mirror node icon">&nbsp;&nbsp;&nbsp;Mirror (node)</h1>

*Reflect geometry across an axis line through Axis Start -> Axis End; Add OG keeps the original alongside the mirror.*

<p align="center"><a href="images/diagrams/node-mirror-effect.png"><img src="images/diagrams/node-mirror-effect.png" width="520" alt="Mirror effect: an input shape reflected across the axis into its handed twin - the original in neutral ink, the reflection in accent, and the axis running from Axis Start to Axis End."></a></p>

<p align="center"><a href="images/diagrams/node-mirror.png"><img src="images/diagrams/node-mirror.png" width="334" alt="Mirror node diagram"></a></p>

**Category:** [Transform](nodes-transform) | **Add menu:** Transform > Mirror


## Inputs

- **Geometry** (any): the shape to reflect.
- **Axis Segment** (any): a segment to mirror across; wire this *or* the two Axis points below. A wired segment takes priority over the points.
- **Axis Start** (point): first point defining the mirror axis, used when no Axis Segment is wired; defaults to the origin.
- **Axis End** (point): second point defining the mirror axis; defaults to the Y-axis.
- **Add OG** (on/off): also keep the original alongside the mirror.

## Outputs

- **Geometry** (any): the reflected copy (plus the original with Add OG), each its own group.

## What it is for

Reflects geometry across an axis, giving you the flipped copy.

Wire an Axis Segment, or set Axis Start and Axis End, and the segment wins if both are given. Left alone, the axis is the Y axis. Add OG keeps the original alongside the reflection, which is what you want when the mirror is half of a symmetric motif rather than a replacement.


< Previous: [Scale](node-scale) | Next: [Offset](node-offset) >

## Related

- [MirrorVariant](node-mirrorvariant): reflect a different member of a Collection per copy instead of one fixed shape.
- [Transform nodes](nodes-transform)
