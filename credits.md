<!-- breadcrumb -->
[Home](Home) > Credits

< Previous: [Glossary](glossary)

# Reference

<!-- /breadcrumb -->

# Credits

*The open-source projects Locus Studio is built on, and the people behind them.*

Locus Studio stands on work other people gave away. Some of it does the hardest arithmetic in the app; some of it is the reason the app has windows and menus at all. This page names each piece, says plainly what Locus uses it for, and credits its authors.

## Geometry

- **[linesweeper](https://github.com/jneem/linesweeper)** - the robust plane sweep behind Union, Intersect, Difference and Split, working directly on curves so arcs stay arcs. By Joe Neeman. MIT or Apache-2.0.
- **[cavalier_contours](https://github.com/jbuckmccready/cavalier_contours)** - the arc-aware Offset that stays clean on thin shapes, and the noding step behind Auto Region. By Jedidiah Buck McCready. MIT or Apache-2.0.
- **[kurbo](https://github.com/linebender/kurbo)** - the curve mathematics both of the above stand on. By the Linebender project. Apache-2.0 or MIT.
- **[polygon-clipping](https://github.com/mfogel/polygon-clipping)** - fills the inside of regions on screen, and answers "is the pointer inside this shape". By Mike Fogel. MIT. It brings with it **robust-predicates** by Vladimir Agafonkin (Unlicense) and **splaytree** by Alexander Milevski (MIT).

## Node editor

- **[Graphviz](https://graphviz.org)**, through its WebAssembly build **[@hpcc-js/wasm-graphviz](https://github.com/hpcc-systems/hpcc-js-wasm)** - the layout engine behind Tidy, which untangles a node graph in one click. Graphviz is by AT&T Labs Research and its contributors, under the Eclipse Public License 1.0; the WebAssembly build is by HPCC Systems, Apache-2.0.

## Interface and languages

- **[i18next](https://www.i18next.com)** and **i18next-icu** - how Locus speaks English, Spanish, German, French, Italian, Turkish and Portuguese from one set of strings, with the right plural in each. By the i18next contributors. MIT.
- **[marked](https://marked.js.org)** - renders the Help pages you are reading from their source text. By the Marked contributors. MIT.

## Desktop app

- **[Tauri](https://tauri.app)** - the shell that makes Locus a native macOS and Windows application: windows, menus, file dialogs, remembering where you left a window, and logging. Including its dialog, opener, window-state and log plugins. By the Tauri Programme within the Commons Conservancy. Apache-2.0 or MIT.
- **[serde](https://serde.rs)** and **serde_json** - how designs are written to and read from disk. By David Tolnay and contributors. MIT or Apache-2.0.

## Licensing

- **[ed25519-dalek](https://github.com/dalek-cryptography/curve25519-dalek)** - checks the signature on a license key in the desktop app. By the dalek cryptography project. BSD-3-Clause.
- **[TweetNaCl.js](https://tweetnacl.js.org)** - the same check in the browser build. By Dmitry Chestnykh and Devi Mandiri. Unlicense, which is to say the public domain.
- **[RustCrypto sha2](https://github.com/RustCrypto/hashes)** - hashes a machine identity, so a license can bind to a computer without anything about that computer being sent anywhere. By the RustCrypto developers. MIT or Apache-2.0.
- **[machine-uid](https://github.com/Hanaasagi/machine-uid)** - reads that machine identity. By Hanaasagi. MIT.

## Built with

Locus Studio is written in TypeScript and Rust, built with Vite and wasm-bindgen, and compiled with the Rust and TypeScript toolchains.

## Thank you

To everyone who wrote, maintains and gives away the projects above: thank you. Locus would be a much smaller program without you, and a much slower one to build.

The complete inventory, every component and the full text of every license, ships with the application as `THIRD_PARTY_NOTICES.md`.
