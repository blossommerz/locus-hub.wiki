# The Layers panel

*Search, reorder, lock, and organize the objects in your construction.*

The Layers panel is your workspace for keeping a busy construction under control — finding a specific object, reordering the stack, locking things you don't want to touch, and folding groups open and closed.

> [!NOTE]
> The Layers panel and the [Objects panel](objects-panel) are the same list of everything in your construction, viewed for organization rather than editing. This page covers the organizing tools; grouping, styling, and renaming live on the Objects panel page.

## Searching by name

A search field sits at the top of the panel. Type into it and the list filters live to objects whose name contains what you typed — case doesn't matter. Matches are highlighted and their parent groups stay visible for context, so you can see where each result sits in the tree. Buried matches surface even if their group was collapsed, and the tree restores itself when you clear the search.

A count shows how many objects matched, and an × button clears the field.

> [!TIP]
> Press Enter to select every current match on the canvas at once. Hold ⌘ (or Ctrl) and press Enter to add the matches to whatever you already have selected.

## Reordering and moving items

Drag a row to move it — and if you've selected several rows, the whole selection travels together. As you drag, drop lines show exactly where the items will land: before or after a row, or inside a group. You can drop items into a specific slot inside an open group, or drag them all the way out to the top level.

Order in this list is also draw order: an item higher in the stack paints over the ones below it, both its fill and its outline. Reordering is how you control what covers what.

## Locking objects

Each object has a padlock, just to the left of its eye. Click it to lock the object: a locked object can't be moved, nudged with the arrow keys, edited, or deleted directly. It stays selectable, though, so you can always click it and unlock it again.

An open shackle means unlocked; a closed shackle means locked. Locking is handy for a background frame or a reference shape you want to build against without nudging by accident. If you've selected several objects, clicking one padlock locks or unlocks the whole selection.

> [!NOTE]
> Objects owned by the node graph don't have a padlock — the graph controls them.

## Expanding and collapsing groups

Any row that contains other things — a group, a region, a boolean result — shows a disclosure chevron. It points right when the row is collapsed and rotates to point down when it's open.

Click the chevron to open or close that one level. To open a group and everything nested inside it in one move, hold Option while you click. This lets you drill into a deeply nested structure quickly, or fold a finished group away to keep the list short.

## How visibility flows down groups

Hiding a group hides everything inside it on the canvas — but it does this without changing each member's own show/hide setting. So when you unhide the group, exactly what was showing before comes back, including any single item you'd hidden on its own beforehand.

The eye on each row toggles that row's own setting. If a member is set to visible but its group is hidden, its eye appears muted — a reminder that a hidden parent is currently suppressing it. Unhide the group and the member returns.
