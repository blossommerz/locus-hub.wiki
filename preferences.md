<!-- breadcrumb -->
<table width="100%"><tr>
<td align="left" width="100%">

[Home](Home) › Preferences

</td>
<td align="right" nowrap>

‹ Previous: [Versioning](versioning) | Next: [Themes](themes) ›

</td>
</tr></table>

# Preferences & Language

<!-- /breadcrumb -->

# Preferences

*Set your working units, tune how the command palette sorts, and keep your view settings between sessions.*

Locus keeps a small set of preferences that shape how the app looks and behaves as you work. You reach them from **Settings…** in the app menu, or with **⌘,**.

> [!TIP]
> Settings is for *behaviour* — units, nudge step, the command palette. To change the app's **colours**, use the separate **Themes…** dialog (just under Settings… in the app menu). See [Themes](themes).

> [!CAUTION]
> **Confirm against the build**
> The preferences system is still being built out. Expect the list of settings to grow, and confirm the exact options against the version you're running.

## Working units

Geometry in Locus is always stored in millimeters, but you choose the units you *see and type*. Pick from:

- Millimeters
- Inches
- Feet
- Meters

Changing the working unit only **relabels** the numbers in the Layers panel's X/Y fields — it never rescales your geometry. A circle that measures 25.4 mm simply reads as 1.0 in when you switch to inches. The change applies live: the panel re-labels in place, with no reload.

The same unit also drives the arrow-key nudge step (see below), so a default step of 0.1 reads as 0.1 mm in millimeters and scales naturally when you switch units.

## Nudge step

When the modeling pane is focused and you're not typing in a field, the arrow keys move selected free points by a small step. Hold **Shift** to move ten times as far. You set the base step in Settings, expressed in your current working unit (default 0.1).

## Tick length

Two settings, in millimeters, set the default length of the marks the [straightedge & compass](straightedge-compass) tools drop — one for **straightedge** (line) ticks and one for **compass** (arc) ticks. This is only the starting length; you can resize any tick afterward with the Up/Down arrows.

## Command sort cap

The command palette learns which commands you use most and floats them toward the top. Left unchecked, a command you once ran dozens of times could stay pinned at the top forever — even after you switch working modes.

The **command sort cap** limits how much any single command's history can weigh in that sort. Once a command hits the cap, extra uses stop pushing it higher, so the ordering stays responsive to what you're doing now.

- Default cap: 10
- Minimum: 1
- Saves live as you change it

If you had a command with a very high historical count from before, the cap applies on read too — so it won't stay stuck at the top after a mode switch.

## Auto-hide points

Off by default. When on, the points an operation *creates as a by-product* — the extra points that pile up as you draw curves — are hidden the moment the operation finishes, to keep a busy construction legible. They aren't moved or grouped: they stay exactly where they are, keep resolving and snapping, keep their Layers row, and come back from their own eye toggle.

Three rules keep it from hiding anything you meant to keep:

- Points that were already there before the operation are never touched.
- A created point that something *outside* the operation depends on stays visible — it's part of the drawing now, not scaffolding.
- An operation whose whole purpose is points — Point, Midpoint, Intersection — leaves them alone.

## Grid and axis display

Locus remembers your view settings — such as whether the grid and axes are shownsuch as whether the grid, axes, and point labels are shown — so your workspace comes back the way you left it between sessions.

> [!TIP]
> Most preferences apply the moment you change them. The one exception is language, which reloads the window so every menu and label rebuilds — see [Language & internationalization](internationalization).
