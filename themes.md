<!-- breadcrumb -->
[Home](Home) > Themes

< Previous: [Preferences](preferences) | Next: [Screencast mode](screencast-mode) >

# Preferences & Language

<!-- /breadcrumb -->

# Themes

*Recolour the app's accent - node headers, ports and wires, points, region outlines and the interface highlights - from a preset palette or one swatch at a time.*

Locus draws a single **accent colour** through the whole interface: the fill on node headers, the ports and wires in the node graph, the default point marker and region outlines in the model, the ruler cursor, and the focus rings and primary buttons in the chrome. The **Themes** dialog lets you change that accent - either by switching to a ready-made palette or by hand-editing individual pieces.

The default theme is **Blueprint**, a cyanotype blue. The palette Locus used before is preserved as **Harbor**.

> [!NOTE]
> **Themes are cosmetic.** Changing a theme only affects colours on screen - it never changes your geometry, your file, or anything that exports. The bright **gold selection highlight** is deliberately *not* part of the theme: selected objects stay gold under every palette so selection always reads clearly.

## Opening the Themes dialog

Choose **Themes...** from the **app menu** (the "Locus Studio" menu at the far left of the menu bar) - it sits directly under **Settings...**.

> [!TIP]
> In the browser build, which has no native menu bar, press **⌘⇧,** (Cmd-Shift-comma; Ctrl-Shift-comma on Windows) to open Themes.

## Picking a preset

At the top of the dialog is a **Preset** dropdown. Choosing one recolours **every** part of the accent at once - the change applies the moment you select it. Each strip below shows that palette's four defining colours, in order: **Node header | Selected header | Ports & wires | Value-curve line**.

| Preset | Colours |
| --- | --- |
| **Blueprint** | <a href="images/themes/blueprint.png"><img src="images/themes/blueprint.png" width="380" alt="Blueprint theme swatches"></a> |
| **Harbor** | <a href="images/themes/harbor.png"><img src="images/themes/harbor.png" width="380" alt="Harbor theme swatches"></a> |
| **Graphite** | <a href="images/themes/graphite.png"><img src="images/themes/graphite.png" width="380" alt="Graphite theme swatches"></a> |
| **Sage** | <a href="images/themes/sage.png"><img src="images/themes/sage.png" width="380" alt="Sage theme swatches"></a> |
| **Lavender** | <a href="images/themes/lavender.png"><img src="images/themes/lavender.png" width="380" alt="Lavender theme swatches"></a> |
| **Terracotta** | <a href="images/themes/terracotta.png"><img src="images/themes/terracotta.png" width="380" alt="Terracotta theme swatches"></a> |
| **Sandstone** | <a href="images/themes/sandstone.png"><img src="images/themes/sandstone.png" width="380" alt="Sandstone theme swatches"></a> |
| **Merlot** | <a href="images/themes/merlot.png"><img src="images/themes/merlot.png" width="380" alt="Merlot theme swatches"></a> |
| **Royal** | <a href="images/themes/royal.png"><img src="images/themes/royal.png" width="380" alt="Royal theme swatches"></a> |
| **Magenta** | <a href="images/themes/magenta.png"><img src="images/themes/magenta.png" width="380" alt="Magenta theme swatches"></a> |
| **Synthwave** | <a href="images/themes/synthwave.png"><img src="images/themes/synthwave.png" width="380" alt="Synthwave theme swatches"></a> |
| **Toxic** | <a href="images/themes/toxic.png"><img src="images/themes/toxic.png" width="380" alt="Toxic theme swatches"></a> |
| **Fire&Ice** | <a href="images/themes/fireice.png"><img src="images/themes/fireice.png" width="380" alt="Fire&Ice theme swatches"></a> |
| **Ultraviolet** | <a href="images/themes/ultraviolet.png"><img src="images/themes/ultraviolet.png" width="380" alt="Ultraviolet theme swatches"></a> |
| **Circuit** | <a href="images/themes/circuit.png"><img src="images/themes/circuit.png" width="380" alt="Circuit theme swatches"></a> |

## Editing individual colours

Below the preset dropdown, the accent is broken into named swatches grouped by the area of the app they affect. Click any swatch to open the colour picker and set that piece on its own:

- **Nodes**: *Node header*, *Selected header*, *Ports & wires*, *Value-curve line*
- **Modeling**: *Points*, *Region outline*, *Ruler cursor*
- **Interface**: *Accent / focus*, *Deep accent*, *Buttons*

Editing any single swatch switches the Preset dropdown to **Custom** - you've stepped off the preset and made the palette your own. To get back to a named palette, just choose it from the dropdown again; that resets all the swatches to its values.

> [!TIP]
> There is no **Save** button, and you don't need one. Every change - a preset swap or a single swatch - applies **live**: the canvases repaint and the interface updates as you go. Press **Esc**, click **Close**, or click outside the panel when you're done.

## What sticks, and where

Your theme is remembered **per machine** (it's stored in the app's local settings on this computer), so it comes back the way you left it next time you launch Locus. Because it lives with the app and not the document, a `.locus` file carries none of your theme - open the same file on another machine and it shows that machine's theme, and sending a file to someone else never changes their colours.

> [!CAUTION]
> **Confirm against the build.** The Themes system is new (added in v0.1.238). The set of presets and swatches is expected to grow, so check the exact options against the version you're running.

< Previous: [Preferences](preferences) | Next: [Screencast mode](screencast-mode) >
