<!-- breadcrumb -->
[Home](Home) > CLI commands

< Previous: [CLI server](cli-server) | Next: [Keyboard shortcuts](shortcuts) >

# CLI

<!-- /breadcrumb -->

# CLI commands

*Every command a program can send to the CLI server, what each parameter takes, and what the command does.*

> [!IMPORTANT]
> **Under construction.** The CLI server is being built, and this list is being
> built with it. Commands may be added, renamed, or changed. Nothing here is a
> promise about the finished feature.

## How a command is sent

A program sends one command at a time: a name, such as `model.circle`, and a set of parameters. The answer comes back before the next one goes out.

The running app can list all of this itself. **`describe` returns the same set of commands you see below**, along with the names of every node type, so a program never has to work from a copy that may have drifted. Treat the app's own answer as the current one, and this page as the explanation.

See [CLI server](cli-server) for turning it on, the soft lock, and the current limits.

## Parameter types

Every parameter below carries its type in brackets. There are nine.

| Type | What you pass |
|---|---|
| point | The name or id of a **point** already in the document. Not a coordinate. |
| object | The name or id of any object. |
| circle | The name or id of a circle; a few also accept an arc, and say so. |
| segment, line or ray | The name or id of one of those three. Nothing else can act as a direction or an axis. |
| group | The name or id of a group that already exists. |
| node | The name or id of a node in the node graph. A name matching more than one node is refused as ambiguous. |
| list | A list of names or ids. |
| coordinate | A pair of numbers, x and y, in document units. This is the one place a raw position is taken. |
| number / true or false / text | Plain values. |

## Reading the tables

- Parameters in **bold** are required. The rest are optional.
- `name` [text] is optional everywhere it appears. Give one and the new object carries it in the Layers panel.
- Anything that changes the document has to go inside a transaction. Reading does not.

## Handshake and self-description

*Reading only.*

| Command | Parameters | What it does |
|---|---|---|
| `hello` | **protocolVersion** [text]<br>client [text] | Opens the conversation. `protocolVersion` is the protocol the program speaks, and a different major version is refused. `client` is a name for the program. Answers with the protocol and app version, the open document, and whether it has unsaved changes. |
| `describe` | none | Lists every command with its parameters, plus the names of all node types. |
| `describe.node` | **type** [text] | Full detail for one node type, named as `describe` lists it. |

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
| `model.find` | kind [text]<br>name [text]<br>in [text]<br>style [text]<br>visible [true or false]<br>limit [number]<br>fields [list of text] | Searches. Each parameter narrows the result: by kind, by name, by the group something sits in (`in`), by style, by whether it is visible. `limit` caps how many come back; `fields` names which parts of each object to return. |
| `model.get` | **ref** [object] | One object in full. |
| `model.check` | none | A consistency check over the whole drawing. |

## Reading the node graph

*Reading only.*

| Command | Parameters | What it does |
|---|---|---|
| `graph.summary` | none | A survey of the node graph. |
| `graph.node` | **ref** [node] | One node in full. |
| `graph.wires` | none | Every connection in the node graph. |
| `graph.trace` | **ref** [node]<br>depth [number] | Walks back from one node through everything that feeds it. `depth` limits how far back. |

## Transactions

| Command | Parameters | What it does |
|---|---|---|
| `txn.begin` | **name** [text]<br>timeoutMs [number] | Opens a transaction. `name` is what the undo entry will be called. `timeoutMs` is the time limit: 30000 by default, 300000 at most. |
| `txn.commit` | **txnId** [text] | Commits everything in the transaction, as a single undo entry. |
| `txn.abort` | **txnId** [text] | Rolls the whole transaction back. |

## Points

*All of these change the document.*

| Command | Parameters | What it does |
|---|---|---|
| `model.point` | **at** [coordinate]<br>name [text] | Places a free point at a position. |
| `model.midpoint` | a [point]<br>b [point]<br>of [segment]<br>name [text] | The midpoint of two points, or of a segment. Give `a` and `b`, or give `of`, never both. |
| `model.glider` | **host** [object]<br>**at** [coordinate]<br>name [text] | A point pinned to a host curve and free to slide along it. `at` only says where to start: the point lands at the nearest spot on the host, not at `at` itself. |
| `model.divide` | **parts** [number]<br>a [point]<br>b [point]<br>of [segment] | Divides a segment, or the span between two points, into equal pieces. `parts` is how many pieces, so it makes one fewer points than that, and the answer lists every one. |
| `model.intersect` | **a** [object]<br>**b** [object]<br>**near** [coordinate]<br>name [text] | The crossing of two objects. `near` is a hint saying which crossing you meant; the point itself is exact and remembers its branch, so it survives a drag. |
| `model.movePoint` | **point** [point]<br>**to** [coordinate] | Moves a free point. It says which reason it refuses for: locked, managed by the node graph, or a point whose position is computed rather than stored. |

## Lines and rays

*All of these change the document.*

| Command | Parameters | What it does |
|---|---|---|
| `model.segment` | **from** [point]<br>**to** [point]<br>name [text] | A segment between two points. |
| `model.line` | **from** [point]<br>**to** [point]<br>name [text] | An infinite line through two points. |
| `model.ray` | **from** [point]<br>**through** [point]<br>name [text] | A ray from one point through another. |
| `model.perpBisector` | **from** [point]<br>**to** [point]<br>name [text] | The perpendicular bisector of two points. |
| `model.perpendicular` | **base** [segment, line or ray]<br>**through** [point]<br>name [text] | Perpendicular to `base`, through a point. |
| `model.parallel` | **base** [segment, line or ray]<br>**through** [point]<br>name [text] | Parallel to `base`, through a point. |
| `model.angleBisector` | **vertex** [point]<br>**arm1** [point]<br>**arm2** [point]<br>name [text] | The bisector of the angle at `vertex`. |
| `model.tangent` | **from** [point]<br>**circle** [circle]<br>near [coordinate]<br>side [number]<br>name [text] | A tangent from a point to a circle. Two exist, so give `near` (which one you meant) or `side` (1 or -1). With neither, it refuses rather than picking one for you. |

## Circles, arcs and ellipses

*All of these change the document.*

| Command | Parameters | What it does |
|---|---|---|
| `model.circle` | **center** [point]<br>**through** [point]<br>name [text] | A circle on a center, through a point. |
| `model.compassCircle` | **center** [point]<br>**radiusOf** [object]<br>name [text] | A circle whose radius is taken from another object, the way a compass carries a span. |
| `model.circleTangentTo` | **center** [point]<br>**target** [object]<br>side [number]<br>name [text] | A circle on a center, tangent to a target. Two satisfy it, one each side, and `side` (1 or -1) picks. A wrong value is refused rather than rounded to the nearer answer. |
| `model.arc` | **center** [point]<br>**start** [point]<br>**end** [point]<br>ccw [true or false]<br>name [text] | `ccw` is the sweep direction, and it decides which arc you get rather than only its orientation. Counter-clockwise by default. |
| `model.ellipse` | **center** [point]<br>**major** [point]<br>**minor** [point]<br>name [text] | An ellipse from its two axis points. |
| `model.ellipseArc` | **center** [point]<br>**major** [point]<br>**minor** [point]<br>**start** [point]<br>**end** [point]<br>ccw [true or false]<br>name [text] | Part of an ellipse. `ccw` works as it does for an arc. |

## Polygons and rectangles

*All of these change the document.*

| Command | Parameters | What it does |
|---|---|---|
| `model.rectangle` | **from** [point]<br>**to** [point]<br>name [text] | Axis-aligned, from two opposite corners. |
| `model.rectangleDirected` | **from** [point]<br>**to** [point]<br>**width** [number]<br>name [text] | One edge from `from` to `to`, then a width square to it, so this one is not axis-aligned. A negative width puts it on the other side. |
| `model.square` | **from** [point]<br>**to** [point]<br>name [text] | A square on one edge. |
| `model.polygon` | **from** [point]<br>**to** [point]<br>**sides** [number]<br>mode [text]<br>name [text] | `mode` says what the two points mean: `edge` (they are one side), `vertex` (`from` is the center and `to` a corner), or `midpoint` (`from` is the center and `to` an edge middle). Defaults to `edge`, and any other value is refused, since the wrong reading gives a polygon of the wrong size without any error. |

## Dimensions

*All of these change the document.*

| Command | Parameters | What it does |
|---|---|---|
| `model.dimension` | **a** [point]<br>**b** [point]<br>**offset** [number]<br>name [text] | Calls out the distance between two points. Nothing is built between them. `offset` is how far off that line the dimension sits, and its sign puts it on one side or the other. |
| `model.dimensionRadiusPoints` | **center** [point]<br>**rim** [point]<br>**offset** [number]<br>diameter [true or false]<br>leaderDist [number]<br>name [text] | A radius called out from two loose points. `diameter` shows it as a diameter instead. `leaderDist` is how far along the leader the text sits. |
| `model.dimensionRadiusCircle` | **target** [circle or arc]<br>**offset** [number]<br>diameter [true or false]<br>leaderDist [number]<br>name [text] | Reads the radius off a circle or arc that is already there and follows it, so changing the circle changes the dimension. The two-point form cannot do that. |
| `model.dimensionAngle` | **vertex** [point]<br>**arm1** [point]<br>**arm2** [point]<br>**offset** [number]<br>name [text] | Calls out the angle at `vertex`. |

## Changing what is there

*All of these change the document.*

| Command | Parameters | What it does |
|---|---|---|
| `model.rename` | **ref** [object]<br>**name** [text] | Renames one object. |
| `model.hide` | **targets** [list of objects] | Hides them. |
| `model.show` | **targets** [list of objects] | Shows them again. |
| `model.delete` | **targets** [list of objects] | Deletes them. |
| `model.group` | **members** [list of objects]<br>**name** [text] | Makes a new group. If one member already sits inside another, it refuses rather than flattening the nesting that was there. |
| `model.groupAdd` | **targets** [list of objects]<br>**group** [group] | Moves objects into a group that already exists, taking them out of the old one on the way in. A group that is not already there is refused rather than quietly becoming a second group of that name. |
| `model.mirror` | **targets** [list of objects]<br>**axis** [segment, line or ray] | Reflects every target across one axis in a single call. They share one map of points, so a corner used by two targets is reflected once and reused. |

## Driving the node graph

*Both of these change the document.*

| Command | Parameters | What it does |
|---|---|---|
| `graph.setParam` | **node** [node]<br>**key** [text]<br>**value** [whatever that parameter takes] | Sets one parameter on one node. `key` is checked against the keys that node really has, and an unknown one is refused rather than accepted and ignored. |
| `graph.evaluate` | none | Runs the node graph, and says whether work is still pending. |

## Windows

*Neither changes the drawing.*

| Command | Parameters | What it does |
|---|---|---|
| `window.state` | none | Which windows are open. It also warns when the node editor is in its own window, because changes made from outside can be lost there. |
| `window.nodes` | **placement** [text] | Moves the node editor. `placement` is `docked` (in the main window), `separate` (its own window), or `closed`. |

## What is not here

- **Styling.** A program cannot set how something looks.
- **A working save.** `document.save` is listed, but it does not work in this build.
- **A command to type.** Scripts are the interface today. There is no `locus` command at a prompt yet.

< Previous: [CLI server](cli-server) | Next: [Keyboard shortcuts](shortcuts) >
