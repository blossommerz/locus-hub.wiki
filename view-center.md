<!-- breadcrumb -->
[Home](Home) > [View](menu-view) > Center in View

< Previous: [Zoom to Fit](view-zoom-to-fit) | Next: [Show Grid](view-show-grid) >

# Modeling Menus

<!-- /breadcrumb -->

<h1><img src="images/icons/cmd-view-center.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Center in View (command)</h1>

*Pan so your selection sits in the middle, at the zoom you already have.*

**Menu:** View > Center in View  |  **In depth:** [The canvas](canvas#panning-and-zooming)

Center is the quieter half of [Zoom to Fit](view-zoom-to-fit). Zoom to Fit decides a new zoom for you; Center keeps the zoom you chose and only slides the view across. Use it when you are working at a magnification you want to stay at and have simply drifted off to one side.

It centers on **your selection**, using the bounds of the whole selection rather than one object. With nothing selected it does nothing and says so in the status bar, which is a prompt rather than a failure: pick something first.

The command works the same way in both windows. The modeling window centers on the objects you have selected; the node editor, from its [own View menu](menu-node-view), centers on the nodes you have selected. Neither window gives it a keyboard shortcut.

To bring everything back into view rather than one part of it, that is [Zoom to Fit](view-zoom-to-fit), which frames the whole drawing or the whole node graph.

## In the modeling window

Center keeps clear of the Layers panel the same way Zoom to Fit does: it centers the selection in the part of the canvas the panel is not covering, so a centered object does not end up half behind it.

> [!NOTE]
> Center changes the view and nothing else. It does not move the objects it
> centers on, and it leaves your selection exactly as it was.

< Previous: [Zoom to Fit](view-zoom-to-fit) | Next: [Show Grid](view-show-grid) >
