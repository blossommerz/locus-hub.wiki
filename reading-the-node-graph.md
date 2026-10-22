<!-- breadcrumb -->
[Home](Home) > The node graph from the command line

< Previous: [Boolean commands](boolean-commands) | Next: [Keyboard shortcuts](shortcuts) >

# CLI

<!-- /breadcrumb -->

# The node graph from the command line

*Sixteen commands reach the node editor rather than the drawing. They let you read a node graph, build one, rewire it, tidy it, and re-run it.*

> [!IMPORTANT]
> **Under construction.** The CLI is being built, and this page describes work
> in progress. What it is called, what it can do, and how it behaves are all
> still moving. Nothing here is a promise about the finished feature.

## The six that read and drive

Four of them only look:

    graph summary

A survey of the whole node graph.

    graph wires

Every connection in it.

    graph node \
      --ref "Polygon 1"

One node in full.

    graph trace \
      --ref "Polygon 1" \
      --depth 2

Walks back from one node through everything that feeds it, as far back as
`--depth` says.

Two of them change the document:

    graph set-param \
      --node "Polygon 1" \
      --key "sides" \
      --value 8

Sets one parameter on one node. The key is checked against the keys that node
really has, so a misspelled key is refused rather than accepted and quietly
ignored.

    graph evaluate

Runs the node graph and says whether work is still pending.

## The ten that build

A node graph can be built from the command line now. Each of these changes the
document, so each is one undo step.

    graph add-node \
      --type "polygon" \
      --at 240,120

Adds a node of that type. `--at` is optional; left out, the node is placed for
you.

    graph remove-node \
      --node "Polygon 1"

Takes a node out, along with the wires that ran to it.

    graph move-node \
      --node "Polygon 1" \
      --to 320,200

Moves a node. Positions are saved with the document, so this is a real edit
rather than a change of view.

    graph wire \
      --from "Polygon 1" \
      --from-port "curve" \
      --to "Region 1" \
      --to-port "edges"

Wires one output to one input. All four are required: a wire has two ends and
each end has a port.

**Ports are named by key, not by the label the editor draws.** Ask
`describe node` for a type's keys rather than reading them off the canvas.

An input holds **one wire at a time**, so wiring into an input that already has
one replaces it. That is an edit to a part of the graph you did not name, so the
reply reports what it replaced rather than letting it pass unseen.

    graph unwire \
      --to "Region 1" \
      --to-port "edges"

Unwires by naming the **destination only**. One wire per input is what makes
that enough. Naming an input that is not wired, or not an input at all, is
refused and says which.

    graph group \
      --members "Polygon 1,Region 1" \
      --label "outline"

Gathers nodes into a backdrop group. `--label` is optional, and the group is a
**label, not a box**: it names a set of nodes rather than enclosing them.

    graph ungroup \
      --group "outline"

Dissolves one group, leaving its members where they are.

    graph tidy

Lays the whole node graph out: moves every node and reroutes every wire.

    graph bus

**Bus Long Wires.** A wire that runs a long way is rerouted through a relay
node, so the graph reads without wires crossing half of it. Which wires qualify
depends on measured node sizes, so the app decides.

    graph unbus

The reverse: relays come out and each consumer is reconnected to its source.

With `--relays` naming relays, those are removed whoever placed them. **With
none named it sweeps only the relays Bus added**, so a blanket call cannot eat a
relay you placed by hand. That is the same guarantee the window gives, where the
command reads your selection instead.

A document that **already contains a cycle** refuses the whole sweep and changes
nothing, since the cycle is not something the call did wrong.

## Naming a node

Three things work as a reference, wherever a command takes `--ref` or `--node`:

- its **id**
- its **label**, if it has one
- its **type**, when only one node in the graph is of that type

An ambiguous reference is refused rather than guessed at, and the refusal lists
the candidates, so you can see what you have to choose between and name one of
them exactly.

## Changing a parameter, then seeing the result

`graph set-param` sets the value. It does not re-run anything by itself. Run
`graph evaluate` after it to push the change through the graph:

    graph set-param \
      --node "Polygon 1" \
      --key "sides" \
      --value 8

    graph evaluate

Each of those two is **one undo step**, because each changes the document. The
four reading commands make no undo step at all, and so does `describe node`.

> [!CAUTION]
> **Read the caution on the [CLI server](cli-server) page first.** With both the
> modeling window and the node editor open, changes made from outside the normal
> editing path can be lost while the two windows reconcile. That is being fixed,
> and until it is, it bears on anything you do here.

## Related

- [How the node graph works](overview): what a node graph is, in the window.
- [Adding & connecting nodes](adding-nodes): how one gets built, which is by hand.
- [CLI commands](cli-commands): the commands, what each takes, and what it does.
- [CLI server](cli-server): the lock, the transaction, and the caution above.

< Previous: [Boolean commands](boolean-commands) | Next: [Keyboard shortcuts](shortcuts) >
