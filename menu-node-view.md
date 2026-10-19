<!-- breadcrumb -->
[Home](Home) > View menu (Nodes)

< Previous: [Keeping the node graph tidy](organizing) | Next: [Lists & collections](lists-collections) >

# The Nodes Window

<!-- /breadcrumb -->

<h1><img src="images/icons/menu-view.png" width="60" alt="">&nbsp;&nbsp;&nbsp;View menu (Nodes)</h1>

*The node editor's own View menu - frame the node graph, and lay it out.*

This is a different menu from the modeling window's [View menu](menu-view), even though both are called View. The menu bar follows whichever window you have focused, so clicking into the Nodes window swaps the longer modeling View for this short one. Five commands, in two groups.

<img src="images/icons/cmd-view-extents.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Zoom to Fit](view-zoom-to-fit)** - zoom and pan so the whole node graph fits in the pane (**⌘9**).

<img src="images/icons/cmd-view-center.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Center](view-center)** - center the pane on the nodes you have selected, without changing zoom.

A separator, and then the three layout commands.

<img src="images/icons/cmd-view-tidy.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Tidy](organizing#tidy-layout)** - auto-arrange the whole node graph into left-to-right layers, with the wires routed between them (**⌘L**).

<img src="images/icons/cmd-view-bus-wires.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Bus Long Wires](organizing#buses)** - take every wire that skips a column and put it on a named relay lane, so it stops crossing the body of the node graph. Adds relay nodes.

<img src="images/icons/cmd-view-bus-dissolve.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Dissolve Bus Relays](organizing#buses)** - remove the relays Bus Long Wires added and reconnect each consumer straight to its source. A relay you placed by hand is left alone.

> [!NOTE]
> Laying the node graph out sits under View rather than Edit because none of it
> changes what the node graph produces. Tidy moves cards; the two bus commands
> add and remove relays, which are pass-throughs. All three are still ordinary
> edits, so **⌘Z** reverses any of them.

> [!NOTE]
> **Zoom to Fit** and **Center** are on the modeling window's View menu too,
> and both behave the same way on either side: Zoom to Fit frames everything,
> Center brings your selection to the middle. What changes is only what they
> act on, the drawing or the node graph, which follows whichever window you
> are working in. Both pages cover the two windows side by side.

< Previous: [Keeping the node graph tidy](organizing) | Next: [Lists & collections](lists-collections) >
