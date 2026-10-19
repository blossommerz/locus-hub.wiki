<!-- breadcrumb -->
[Home](Home) > [Data](nodes-data) > Cleanup

< Previous: [Mark as Seam](node-mark-as-seam) | Next: [Display](nodes-display) >

# Node Library

<!-- /breadcrumb -->

<h1><img src="images/icons/node-cleanup.png" width="60" alt="Cleanup node icon">&nbsp;&nbsp;&nbsp;Cleanup (node)</h1>

*Remove needle/sliver artifacts: weld coincident vertices, remove spikes (the whiskers a near-tangent boolean clip leaves), and drop contours below a minimum area.*

<p align="center"><a href="images/diagrams/node-cleanup-effect.png"><img src="images/diagrams/node-cleanup-effect.png" width="520" alt="A messy polygon with a thin whisker spike, cleaned into a tidy region in region orange."></a></p>

<p align="center"><a href="images/diagrams/node-cleanup.png"><img src="images/diagrams/node-cleanup.png" width="334" alt="Cleanup node diagram"></a></p>

Each pass toggles on/off.

**Category:** [Data](nodes-data) | **Add menu:** Data > Cleanup


## Inputs

- **Geometry** (any): the geometry to clean.
- **Tolerance** (number): the weld/whisker size; how close counts as coincident, in **mm**.
- **Weld Points** (on/off): merge coincident vertices.
- **Remove Spikes** (on/off): retract needle whiskers and overshoot spikes.
- **Spike** (number): the largest overshoot spike to retract, in **mm**.
- **Min Area** (on/off): drop contours below a minimum area.
- **Area** (number): the smallest contour area to keep, in **mm2**.
- **Blunt Tips** (on/off): flatten the sharpest tips across. See [Fillet](node-fillet#blunt-tips), which carries the same operation on a socket of its own.
- **Blunt** (number): the narrowest tip the drawing may keep, as a **width** in **mm**, not a distance back from the point.

## Outputs

- **Geometry** (any): the cleaned geometry.

## What it is for

Tidies up the debris booleans leave behind: vertices that should be one but are two, hair-thin spikes where two edges nearly touched, and slivers too small to matter. Run it before an export or before a [Weld](node-weld-vertices), when a shape looks right but behaves oddly.

Each pass has its own toggle and its own size, so you can turn on just the one you need and leave the rest alone.


< Previous: [Mark as Seam](node-mark-as-seam) | Next: [Display](nodes-display) >

## Related

- **In the modeling view:** [Clean Up: Merge Coincident Points](edit-cleanup) - run the same cleanup from the Edit menu.
