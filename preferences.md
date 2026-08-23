<!-- breadcrumb -->
[Home](Home) › Preferences

‹ Previous: [Versioning](versioning) | Next: [Themes](themes) ›

# Preferences & Language

<!-- /breadcrumb -->

# Preferences

*Set your working units, tune how the command palette sorts, and keep your view settings between sessions.*

Locus keeps a small set of preferences that shape how the app looks and behaves as you work. You reach them from **Settings…** in the app menu, or with **⌘,** (**Ctrl+,** on Windows).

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

### The node graph is always millimeters

The working unit relabels the **modeling** side only. The node graph does not follow it — **node number inputs are always in millimeters**, whatever your working unit. Nothing on the node side is unit-aware, because a node's numbers aren't all lengths: Count X and Spacing X sit side by side, and Seed, Index, and Angle aren't lengths at all. There's no sensible single unit to relabel them with, so they stay in mm.

That's fine as long as you're working in mm. But the moment your working unit is *not* mm, the two panes show numbers that look alike and mean different things — a `25` in the Layers panel is 25 inches, while a `25` on a node is 25 millimeters. So Locus says so, plainly: a warning stripe appears across the top of the node pane, just under its icon bar, reading

> ⚠ Node values are in Millimeters — working unit is Inches

drawn in your theme's Selection Highlight so it's hard to miss. It's only there while the working unit isn't mm — switch back to millimeters and it clears itself. You can also dismiss it with the **×** on the stripe; it stays dismissed for the rest of that run of the app (closing and reopening the node window won't bring it back), and re-arms on a genuine relaunch or when you next leave mm.

## Nudge step

When the modeling pane is focused and you're not typing in a field, the arrow keys move selected free points by a small step. Hold **Shift** to move ten times as far. You set the base step in Settings, expressed in your current working unit (default 0.1).

## Auto-save interval

How often Locus writes a background **recovery snapshot** of your work, in seconds — **default 120**. The snapshot is a safety net taken off to the side; it never touches your saved `.locus` file, and if the app quits unexpectedly the next launch offers to restore the recovered work. See [Saving & opening](save-open) for the full picture.

Auto-save is a **licensed feature** — the interval applies when your copy of Locus is licensed.

## Tick length

Two settings, in millimeters, set the default length of the marks the [compass & straightedge](compass-straightedge) tools drop — one for **compass** (arc) ticks and one for **straightedge** (line) ticks. This is only the starting length; you can resize any tick afterward with the Up/Down arrows.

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
