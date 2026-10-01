<!-- breadcrumb -->
[Home](Home) > [Edit](menu-edit) > Ungroup

< Previous: [Group](edit-group) | Next: [Copy](edit-copy) >

# Modeling Menus

<!-- /breadcrumb -->

<h1><img src="images/icons/cmd-edit-ungroup.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Ungroup (command)</h1>

*Dissolve the selected group(s), freeing their members.*

<p align="center"><a href="images/diagrams/node-edit-ungroup-effect.png"><img src="images/diagrams/node-edit-ungroup-effect.png" width="470" alt="A group's three members shown individually highlighted, the enclosing folder gone."></a></p>

**Menu:** Edit > Ungroup  |  **In depth:** [The Layers panel](layers-panel)

Ungroup dissolves the folder and hands its members back, each selectable on its own again. The objects are untouched; only the folder goes.

The freed members come back selected, so whatever you wanted them individually for is one gesture away.

## Where the members land

Not always the top level, which is the part the old description got wrong. If the group you dissolved was **itself inside another group**, its members land in that parent, at the slot the dissolved group occupied. Ungrouping one layer of nesting does not throw its contents out to the root of the tree.

That is what you want almost always: a folder inside a folder is usually organizing, and dissolving the inner one should leave the outer one intact.

## Node-built groups cannot be ungrouped

A group made by the node graph, the folder a Realize node fills with its output, is **managed**, and Ungroup does nothing to it. Not a refusal, not an error, simply nothing.

The reason is that the group is not really a folder there, it is the node's own record of what it built. Dissolving it would leave objects whose owner no longer knows it owns them.

When you want those objects loose and hand-editable, [Bake](edit-bake) is the command for it: it turns the node output into free geometry and hides the node-owned copy, which is the honest version of what ungrouping a managed group would be trying to do.

## Groups are not dependencies

Worth saying on this page because ungrouping is when people discover it. A group is a folder in the [Layers panel](layers-panel), not a construction relationship. Nothing in a group depends on the group, and nothing depends on a group for its position or its size.

So ungrouping cannot break a construction. Whatever was built on the members is still built on the members, and it does not notice that the folder around them is gone.

< Previous: [Group](edit-group) | Next: [Copy](edit-copy) >
