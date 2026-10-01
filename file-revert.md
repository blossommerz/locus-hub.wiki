<!-- breadcrumb -->
[Home](Home) > [File](menu-file) > Revert to Saved

< Previous: [Save As](file-save-as) | Next: [Import Image](file-import-image) >

# Modeling Menus

<!-- /breadcrumb -->

<h1>Revert to Saved (command)</h1>

*Throw away every change since the last save and reload the file from disk.*

**Menu:** File > Revert to Saved  |  **In depth:** [Saving & opening](save-open)

The design goes back to exactly what is on disk. Everything done since the last [Save](file-save) is gone.

It asks first, because there is nothing to take back afterward: **Revert to the last saved version? Unsaved changes will be lost.**

## When it does nothing

- **Nothing has been saved yet.** There is no file to go back to, and the command says so rather than pretending: *This design hasn't been saved yet, nothing to revert to.*
- **Nothing has changed since the last save.** The design already matches the file, so the command returns quietly.

## Where to find it

Reverting is a desktop command. The browser build has no file on disk behind the design, so it is not offered there, the same way [Open](file-open) and [Append](file-append) are not.

On the desktop it is in both places: the File menu inside the window, and File in the menu bar.

## Undo does not come back from a revert

This is the part worth knowing before you use it. Reverting reloads the document, and reloading clears the [undo history](edit-undo-redo) in both windows. The steps you reverted past are not sitting on the undo stack waiting; they are gone.

So Revert to Saved is the wrong tool for stepping back a little way. Undo is for that. Revert is for the other case: the file on disk is right, what is on screen has gone somewhere you do not want, and going back one step at a time is not worth it.

## What stays the same

The design keeps its path and its name. Reverting is not Open: you are not switching documents, you are reloading the one you have, so nothing changes in [Open Recent](file-open-recent) and the title bar does not move.

## If you switch documents mid-revert

Reading the file takes a moment, and in that moment you could open something else. If you do, the revert is abandoned rather than applied to whatever is now on screen, and it says so: *Revert cancelled: a different design is open now.*

The check is stricter than it looks, and deliberately so. Matching the file path alone is not enough, because New followed by Save As onto that same path gives a different design with the same path. The command pins the document itself, not just where it lives.

< Previous: [Save As](file-save-as) | Next: [Import Image](file-import-image) >

## Related

- [Saving & opening](save-open): what a .locus file holds and how saving works.
- [Undo and Redo](edit-undo-redo): the right tool for stepping back a few actions.
- [Save](file-save): the command Revert to Saved measures everything against.
