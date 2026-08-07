# A tour of the interface

*The Modeling window, the Nodes window, the Objects panel, the menu bar, and the command palette.*

When Locus opens you get a **blank document** — no demo scene — split between the
two workspaces. Here's what's on screen.

## The Modeling window

The construction canvas, usually on the left. You draw here with tools: pick a tool
(from a toolbar, a menu, or the command palette), then click on the canvas to place
points and build objects. The canvas has an optional **grid** and **origin axes**
(toggled from the View menu). Scroll to zoom, drag the empty background to pan.

## The Nodes window

The dataflow graph, usually on the right. Nodes are boxes with **input sockets** on
one side and **output sockets** on the other; you drag a **wire** from an output to
an input to send data along it. The graph evaluates live — change a value upstream
and everything downstream recomputes.

## The Objects panel

A list of everything in your construction, with hierarchy. From here you can select
objects, **group** them, **rename** them, restyle them (stroke, fill, opacity),
**hide/show** them, and — for objects defined by other objects — **redefine their
sources**. Selection is two-way: selecting in the panel highlights on the canvas and
vice versa.

## The menu bar

On the desktop app, Locus drives the **real macOS menu bar**. The menus follow the
macOS convention — App, File, Edit, View, then the drawing and construction menus,
Window near the end. The menu bar is **context-sensitive**: it shows the Modeling
menus when the model window is focused and the Nodes menus when the node window is.

> [!NOTE]
> **File lives on the Modeling side**
> The **File** menu (new / open / save / export) belongs to the Modeling window — it
> owns the document. If you're using two windows, the node window has no File menu.

## The command palette

A searchable list of every command and node, with descriptions. It **learns the
order you use things**, floating your frequent commands to the top. When you can't
remember which menu something is under, the palette is the fastest way in.

## Next

Ready to build something? Head to **[Your first pattern](first-pattern)**.
