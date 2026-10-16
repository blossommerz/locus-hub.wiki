<!-- breadcrumb -->
[Home](Home) > CLI commands

< Previous: [CLI server](cli-server) | Next: [Keyboard shortcuts](shortcuts) >

# CLI

<!-- /breadcrumb -->

# CLI commands

*Every command a program can send to the CLI server, what it takes, and what it does.*

> [!IMPORTANT]
> **Under construction.** The CLI server is being built, and this list is being
> built with it. Commands may be added, renamed, or changed. Nothing here is a
> promise about the finished feature.

## How a command is sent

A program sends one command at a time: a name, such as `model.circle`, and a set of parameters. The answer comes back before the next one goes out.

The running app can list all of this itself. **`describe` returns the same set of commands you see below**, along with the names of every node type, so a program never has to work from a copy that may have drifted. Treat the app's own answer as the current one, and this page as the explanation.

See [CLI server](cli-server) for turning it on, the soft lock, and the current limits.

## Reading the tables

- Parameters in **bold** are required. The rest are optional.
- `name` is optional everywhere it appears. Give one and the new object carries it in the Layers panel.
- A parameter that names an object takes a name or an id of something already in the document, not a coordinate. `at`, `to` and `near` are the exceptions: those are coordinates.
- Anything that changes the document has to go inside a transaction. Reading does not.

## Handshake and self-description

*Reading only.*

| Command | Parameters | What it does |
|---|---|---|
| `hello` | **protocolVersion**, client | Opens the conversation. Answers with the protocol and app version, the open document, and whether it has unsaved changes. |
| `describe` | none | Lists every command with its parameters, plus the names of all node types. |
| `describe.node` | **type** | Full detail for one node type. |

## The document

*Neither changes the drawing; `document.save` writes a file.*

| Command | Parameters | What it does |
|---|---|---|
| `document.state` | none | The open document, whether it has unsaved changes, and how many objects and nodes it holds. |
| `document.save` | none | Saves in place. Refuses on a document that has never been saved, since that would open a Save As dialog no program can answer. |

> [!CAUTION]
> **Saving is not usable yet.** `document.save` is in the command list and the
> protocol describes it, but saving from a program does not work in this build.

## Reading the model

*Reading only.*

| Command | Parameters | What it does |
|---|---|---|
| `model.summary` | none | A survey of the drawing. |
| `model.find` | kind, name, in, style, visible, limit, fields | Searches. Each parameter narrows the result: by kind, by name, by the group something sits in, by style, by whether it is visible. `limit` caps how many come back and `fields` picks which parts of each. |
| `model.get` | **ref** | One object in full. |
| `model.check` | none | A consistency check over the whole drawing. |

## Reading the node graph

*Reading only.*

| Command | Parameters | What it does |
|---|---|---|
| `graph.summary` | none | A survey of the node graph. |
| `graph.node` | **ref** | One node in full. |
| `graph.wires` | none | Every connection in the node graph. |
| `graph.trace` | **ref**, depth | Walks back from one node through everything that feeds it. `depth` limits how far back. |

## Transactions

| Command | Parameters | What it does |
|---|---|---|
| `txn.begin` | **name**, timeoutMs | Opens a transaction. `name` is what the undo entry will be called. `timeoutMs` sets the time limit: 30 seconds by default, 5 minutes at most. |
| `txn.commit` | **txnId** | Commits everything in the transaction, as a single undo entry. |
| `txn.abort` | **txnId** | Rolls the whole transaction back. |

## Points

*All of these change the document.*

| Command | Parameters | What it does |
|---|---|---|
| `model.point` | **at**, name | Places a free point at a coordinate. |
| `model.midpoint` | a, b, of, name | The midpoint of two points, or of a segment. One form or the other, never both. |
| `model.glider` | **host**, **at**, name | A point pinned to a host and free to slide along it. `at` only says where to start; the point lands at the nearest spot on the host. |
| `model.divide` | **parts**, a, b, of | Divides a segment, or the span between two points, into equal pieces. `parts` is how many pieces, so it makes one fewer points than that, and the answer lists every one. |
| `model.intersect` | **a**, **b**, **near**, name | The crossing of two objects. `near` is a hint saying which crossing you meant; the point itself is exact and remembers its branch, so it survives a drag. |
| `model.movePoint` | **point**, **to** | Moves a free point. It says which reason it refuses for: locked, managed by the node graph, or a point whose position is computed rather than stored. |

## Lines and rays

*All of these change the document.*

| Command | Parameters | What it does |
|---|---|---|
| `model.segment` | **from**, **to**, name | A segment between two points. |
| `model.line` | **from**, **to**, name | An infinite line through two points. |
| `model.ray` | **from**, **through**, name | A ray from one point through another. |
| `model.perpBisector` | **from**, **to**, name | The perpendicular bisector of two points. |
| `model.perpendicular` | **base**, **through**, name | Perpendicular to `base`, through a point. |
| `model.parallel` | **base**, **through**, name | Parallel to `base`, through a point. |
| `model.angleBisector` | **vertex**, **arm1**, **arm2**, name | The bisector of the angle at `vertex`. |
| `model.tangent` | **from**, **circle**, near, side, name | A tangent from a point to a circle. Two exist, so give `near` (a coordinate saying which) or `side` (1 or -1). With neither, it refuses rather than picking one for you. |

## Circles, arcs and ellipses

*All of these change the document.*

| Command | Parameters | What it does |
|---|---|---|
| `model.circle` | **center**, **through**, name | A circle through a point. |
| `model.compassCircle` | **center**, **radiusOf**, name | A circle whose radius is taken from another object, the way a compass carries a span. |
| `model.circleTangentTo` | **center**, **target**, side, name | A circle on a center, tangent to a target. Two satisfy it, one each side, and `side` picks. A wrong value is refused rather than rounded to the nearer answer. |
| `model.arc` | **center**, **start**, **end**, ccw, name | `ccw` is the sweep direction, and it decides which arc you get rather than only its orientation. Counter-clockwise by default. |
| `model.ellipse` | **center**, **major**, **minor**, name | An ellipse from its two axis points. |
| `model.ellipseArc` | **center**, **major**, **minor**, **start**, **end**, ccw, name | Part of an ellipse. `ccw` works as it does for an arc. |

## Polygons and rectangles

*All of these change the document.*

| Command | Parameters | What it does |
|---|---|---|
| `model.rectangle` | **from**, **to**, name | Axis-aligned, from two opposite corners. |
| `model.rectangleDirected` | **from**, **to**, **width**, name | One edge from `from` to `to`, then a width square to it, so this one is not axis-aligned. A negative width puts it on the other side. |
| `model.square` | **from**, **to**, name | A square on one edge. |
| `model.polygon` | **from**, **to**, **sides**, mode, name | `mode` says what the two points mean: `edge` (they are one side), `vertex` (`from` is the center and `to` a corner), or `midpoint` (`from` is the center and `to` an edge middle). Defaults to `edge`, and a wrong value is refused, since the wrong reading gives a polygon of the wrong size without any error. |

## Dimensions

*All of these change the document.*

| Command | Parameters | What it does |
|---|---|---|
| `model.dimension` | **a**, **b**, **offset**, name | Calls out the distance between two points. Nothing is built between them. `offset` is how far off that line the dimension sits, and its sign puts it on one side or the other. |
| `model.dimensionRadiusPoints` | **center**, **rim**, **offset**, diameter, leaderDist, name | A radius called out from two loose points. `diameter` shows it as a diameter instead. |
| `model.dimensionRadiusCircle` | **target**, **offset**, diameter, leaderDist, name | Reads the radius off a circle or arc that is already there and follows it, so changing the circle changes the dimension. The two-point form cannot do that. |
| `model.dimensionAngle` | **vertex**, **arm1**, **arm2**, **offset**, name | Calls out the angle at `vertex`. |

## Changing what is there

*All of these change the document.*

| Command | Parameters | What it does |
|---|---|---|
| `model.rename` | **ref**, **name** | Renames one object. |
| `model.hide` | **targets** | Hides one or more objects. |
| `model.show` | **targets** | Shows them again. |
| `model.delete` | **targets** | Deletes one or more objects. |
| `model.group` | **members**, **name** | Makes a new group. If one member already sits inside another, it refuses rather than flattening the nesting that was there. |
| `model.groupAdd` | **targets**, **group** | Moves objects into a group that already exists, taking them out of the old one on the way in. A group name that is not already there is refused rather than quietly becoming a second group of that name. |
| `model.mirror` | **targets**, **axis** | Reflects every target across one axis in a single call. They share one map of points, so a corner used by two targets is reflected once and reused. |

## Driving the node graph

*Both of these change the document.*

| Command | Parameters | What it does |
|---|---|---|
| `graph.setParam` | **node**, **key**, **value** | Sets one parameter on one node. A node name that matches more than one node is reported as ambiguous rather than resolved to the first match. |
| `graph.evaluate` | none | Runs the node graph, and says whether work is still pending. |

## Windows

*Neither changes the drawing.*

| Command | Parameters | What it does |
|---|---|---|
| `window.state` | none | Which windows are open. It also warns when the node editor is in its own window, because changes made from outside can be lost there. |
| `window.nodes` | **placement** | Moves the node editor: `docked` in the main window, `separate` in its own, or `closed`. |

## What is not here

- **Styling.** A program cannot set how something looks.
- **A working save.** `document.save` is listed, but it does not work in this build.
- **A command to type.** Scripts are the interface today. There is no `locus` command at a prompt yet.

< Previous: [CLI server](cli-server) | Next: [Keyboard shortcuts](shortcuts) >
