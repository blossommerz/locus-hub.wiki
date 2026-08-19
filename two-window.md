<!-- breadcrumb -->
<table width="100%"><tr>
<td align="left" width="100%">

[Home](Home) › Two-window mode

</td>
<td align="right" nowrap>

‹ Previous: [Bake](bake) | Next: [The 17 wallpaper groups](wallpaper-groups) ›

</td>
</tr></table>

# Bridging Modeling & Nodes

<!-- /breadcrumb -->

# Two-window mode

*Open the Modeling and Nodes windows as separate windows that stay in sync.*

<p align="center"><img src="images/diagrams/two-window.png" width="100%" alt="Two app windows side by side. The Modeling window holds the hand-drawn construction (a hexagon with its defining points) and owns the construction; the Nodes window holds the node graph (Slider → Array → Preview) and owns the node graph. A two-way dashed link labeled in sync runs between them — only the inputs travel across, and each window regenerates its geometry locally."></p>

By default the Modeling and Nodes panes share one window, split by a divider. You can
also open them as **two separate windows** — useful on a small screen (a large model
window plus a small node window for tweaking sliders) or across two monitors.

## Opening a second window

From the **Window** menu, choose **Open Node Editor in New Window**. The node editor
opens in its own window and the main window switches to showing just the model — both
kept in sync.

The classic single-window layout is unchanged; two-window mode is purely additive.

## How the two windows stay in sync

Each window runs the full app and computes its own geometry; only the compact
**inputs** travel between them — the node graph and the hand-drawn construction. The
generated geometry (like a halftone field) is regenerated locally in each window, not
sent over the wire.

Ownership is split so edits never clobber each other: the **node window owns the
node graph**, the **model window owns the construction**, and each only broadcasts its own
side. Add a slider in the node window and watch the model react; draw a point in the
model window and the node graph sees it.

## Good to know

- The **File** menu lives only on the model window — it owns the document, so there's
  one save owner.
- The macOS menu bar follows whichever window is focused.

> [!CAUTION]
> **Desktop feature, still maturing**
> Two-window mode is a desktop-app feature (a second browser tab is the dev-mode
> equivalent). A few refinements — undo across windows, cross-window drag-and-drop — are
> still in progress. Confirm current behavior against the build.
