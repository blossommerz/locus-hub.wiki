# Installing & launching

*Running the Locus Studio desktop app on macOS, and running from source for development.*

Locus Studio runs as a native **macOS app** (wrapped with Tauri), and can also run
in a browser from source during development.

## The macOS app

Locus Studio ships as **Locus Studio.app**.

1. Move **Locus Studio.app** to your Applications folder (or anywhere you like).
2. The app is currently **unsigned**, so the first time you open it macOS will warn
   that it's from an unidentified developer. **Right-click the app ▸ Open**, then
   confirm. You only need to do this once — afterward it opens normally.

> [!NOTE]
> **First launch only**
> The right-click ▸ Open step is a one-time Gatekeeper handshake for unsigned apps.
> Double-clicking works for every launch after that.

## Running from source (developers)

If you're working on Locus itself, you can run it from the project folder. You need
**Node.js 20 or newer** (check with `node -v`).

```bash
npm install      # one time — pulls Vite + TypeScript
npm run dev      # starts a dev server at http://localhost:5173
```

Open that URL to use Locus in the browser. Scroll to zoom, drag the background to
pan, and drag the divider to resize the split between the two panes.

To build and run the native app from source you'll also need the **Rust toolchain**
(`rustc` / `cargo`) and Xcode command-line tools:

```bash
npm run tauri dev     # native window with live reload (first run compiles Rust — slow)
npm run tauri build   # produces Locus Studio.app and a .dmg
```

> [!CAUTION]
> **Browser vs. desktop differ in a few places**
> Some behaviors are desktop-only. Saving and opening use native Finder panels in the
> app; in the browser dev server, designs save to a local `locus/` folder instead.
> Native menus and multi-window mode also only exist in the desktop app. Where it
> matters, pages in this manual note which mode they're describing.

## Keeping files out of Dropbox's way

If the project lives in a Dropbox-synced folder, the `node_modules` directory
(thousands of files) should **not** sync. It's already excluded from Git; to also
tell Dropbox to skip it, run this once from the project folder:

```bash
xattr -w com.dropbox.ignored 1 node_modules
```
