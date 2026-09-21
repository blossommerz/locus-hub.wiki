<!-- breadcrumb -->
[Home](Home) > Nodes

< Previous: [Select](menu-select) | Next: [Basics of visual programming](visual-programming) >

# Modeling Menus

<!-- /breadcrumb -->

<h1><img src="images/icons/menu-nodes.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Nodes menu</h1>

*The Nodes menu - where the node editor lives: beside the model, in its own window, or out of the way.*

The three items are the node editor's **placement**, and one of them is always checked. Choosing one moves the editor; there is no separate open or close command.

<img src="images/icons/cmd-nodes-docked.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Docked](two-window)** - both panes in one window, split by a divider. This is the layout Locus starts in.

<img src="images/icons/cmd-nodes-separate.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Separate Window](two-window)** - the node editor gets its own window and the model window shows just the model. Useful on a small screen, or across two monitors.

<img src="images/icons/cmd-nodes-closed.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Closed](two-window#closed)** - the model window on its own. **The graph keeps running**: it is still evaluated by this window's engine, so anything it realizes stays live on the canvas and keeps updating as you draw.

Your choice is remembered between launches, so Locus opens the way you left it.

> [!TIP]
> A separate node window's own close button docks it rather than shutting the graph down, so closing it by hand lands you back in the Docked layout.

< Previous: [Select](menu-select) | Next: [Basics of visual programming](visual-programming) >

## Related

- [Two-window mode](two-window) - how the two windows stay in sync, and who owns what.
- [Basics of visual programming](visual-programming) - what the node editor is for.
