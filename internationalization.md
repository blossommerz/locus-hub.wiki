<!-- breadcrumb -->
<table width="100%"><tr>
<td align="left" width="100%">

[Home](Home) › Language & i18n

</td>
<td align="right" nowrap>

‹ Previous: [Themes](themes) | Next: [Keyboard shortcuts](shortcuts) ›

</td>
</tr></table>

# Preferences & Language

<!-- /breadcrumb -->

# Language & internationalization

*How to switch the language of Locus's interface, and what to expect from its translation coverage.*

Locus can show its interface in more than one language. Menus, the command palette, tooltips, and the Layers panel all draw their text from translated catalogs rather than being hardcoded, so the whole app can switch between languages together.

At present Locus ships:

- English
- Spanish
- A QA "pseudo-language" used for testing (not meant for everyday use)

## Choosing your language

1. Open **Settings…** from the app menu (or press **⌘,**).
2. Find the language row and open the dropdown.
3. Pick a language, or choose **System default** to follow whatever language your Mac is set to.

When you change the language, Locus reloads the window so every menu, label, and tooltip rebuilds in the new language. This is a deliberate, one-time refresh — not an error.

## How the default is chosen

If you haven't picked a language yourself, Locus follows your system language. If it doesn't have a translation for that language, it falls back to English. Once you make an explicit choice in Settings, that choice sticks until you change it (or switch back to System default).

## What gets translated

When you switch languages, the change reaches the surfaces you interact with most:

- The menu bar and its items
- The command palette
- Tooltips on the toolbar
- Object-type labels in the Layers panel
- Dialogs and status messages

Because these all draw from the same translated catalogs, they switch together rather than one at a time.

> [!NOTE]
> Adding a new language is a content-only task for the Locus team — no app rebuild is required — so the list of available languages may grow over time.

> [!CAUTION]
> **Confirm against the build**
> Internationalization is an evolving system, and not every string in the app is translated yet. Some newer or less-common text may still appear in English regardless of your language choice. Confirm coverage against the version you're running.
