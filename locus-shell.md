<!-- breadcrumb -->
[Home](Home) > Locus Shell

< Previous: [CLI server](cli-server) | Next: [CLI commands](cli-commands) >

# CLI

<!-- /breadcrumb -->

# Locus Shell

*A command line into a running Locus Studio. You get a `locus>` prompt and type commands at the document you have open.*

> [!IMPORTANT]
> **Under construction.** This page describes work in progress. What the shell
> can do and how it behaves are still moving, and nothing here is a promise
> about the finished feature.

**Locus Shell** is the program you install. **Locus CLI** is the command
language you type at its prompt, which [CLI commands](cli-commands) documents.
The program is one client of that language; the language is not renamed.

> [!NOTE]
> **macOS and Windows.** Linux is not offered as a download; the source route is
> in the repository. The installers appear on the
> [Releases](https://github.com/blossommerz/locus-hub/releases) page as each
> release is published.

## What you need first

- **Locus Studio running**, with a document open.
- **The CLI server started**, from Settings, under General. See [CLI server](cli-server).
- **Locus Shell installed**, which is a separate download from the app rather than something inside it, because the app and the shell are signed separately. See [Installing Locus Shell](#installing-locus-shell).

The shell finds the running app by itself, and there is no address to configure
and nothing to pass on the command line. What it reads is a small descriptor the
app writes, and three things about it are worth knowing:

- **The server does not start with the app.** It starts when you press Start in
  Settings, and nothing is listening until you do. That is deliberate: a socket
  that is always up is a surface that is always up.
- **The descriptor is removed when the server stops**, by pressing Stop as much
  as by quitting the app, so it never points at something nothing is listening
  on.
- **It is not a path on both platforms.** On macOS it is a socket path; on
  Windows the endpoint is a named pipe, which is not a path at all. That is why
  the descriptor exists rather than a location you could write down and keep.

## Installing Locus Shell

Locus Shell installs separately from Locus Studio, and it is a command rather
than an app: no icon, no window of its own, nothing to double-click. You install
it once, then type `locus-shell` in a terminal you already use.

**macOS.** Run `Locus Shell_<version>_<arch>.pkg` from the
[Releases](https://github.com/blossommerz/locus-hub/releases) page. The
installer is signed and notarized in the same pass as the app, so there is no
extra step to allow it, and it puts the command at `/usr/local/bin/locus-shell`.

**Windows.** Run `Locus Shell_<version>_x64-setup.exe` from the same page. The
installer is signed. It installs into your own user folder and adds that folder
to your PATH, so a terminal opened afterward finds `locus-shell` with nothing
further to set up. Early in a signing certificate's life, Windows may still show
a SmartScreen prompt on a signed download; that eases as the certificate builds
reputation.

**Linux** is not offered as a download. The source route is in the repository.

There is nothing to unpack and no permissions to change on either platform, and
neither needs a first-run step. Open a terminal, type `locus-shell`, and it
finds the running app by itself.

## A first run

Start it, and it prints what it connected to and which document is open. Then it waits:

    locus> model point --at 0,0 --name "origin"
      ok
      committed, one undo step

Type `help` for the shell's own commands, `describe` for the list of what the app accepts, and `quit` to leave.

## What one undo takes back

This is worth knowing before you type anything that changes the drawing.

- **One typed line is one undo step**, however much that line makes. A single
  `model spline` places a whole spline, and one undo takes the whole spline
  back rather than an anchor at a time.
- **A whole pasted block is one undo step**, not one per line.
- **If any line in a paste fails, nothing in the paste is kept.** The whole block rolls back.
- **A command that only reads makes no undo step at all.**
- **Comments and blank lines are skipped**, so a file full of them is safe.

## Pasting a saved file

A saved `.locuscli` file pastes in as it stands. The two forms both work at the prompt, so you do not have to convert anything:

    model point \
      --at 0,0 \
      --name "origin"

is what a file is written in, and the lower-level form the protocol uses works too. The shell carries no list of commands of its own: it asks the app at startup and hands anything it does not recognize to the app to read. That is why a new command never needs a new download of the shell.

> [!CAUTION]
> **Five commands will roll your whole paste back.** `new`, `pencil`, `save`,
> `fill` and `paint` are window features with no command behind them. Pasted,
> the app refuses the line, and because the paste is one transaction the refusal
> takes the entire block with it. You see the failure and then `rolled back,
> nothing was kept`.
>
> So a file pastes in cleanly **as long as it holds none of those five**. If it
> does, either delete those lines first or run the file through the runner
> instead, which skips them and carries on. This is why the eightfold example
> file produces nothing when pasted: its first two lines are `new` and `pencil`.

The runner can also translate a file for the prompt, and the output pipes in. The difference is worth knowing: **piping makes every line its own undo step, where pasting makes the whole block one.**

## Staying in control

While a client is working, the window takes a lock, and the lock gives way to you.

- **You are never locked out of looking.** Pan, zoom, select, inspect and read anything you like. Only changes are intercepted.
- **Your first edit cancels the client**, and the work is rolled back *before* your edit lands, so your change is never built on top of something about to disappear.
- **It also gives up on its own** after a time limit, and if the client disconnects or dies.
- **A rollback never restores over your own work.** If the document moved by a path the lock did not catch, the run cancels without restoring, so the client's objects survive and you can undo them yourself.

Nothing in the app announces that a client is working. There is no banner, no cancel button, and the Escape key does not stop a run.

## Two things to watch

**Close the Nodes pane for a command line session.** With the node editor in its own window, changes made from outside the normal editing path can be lost: both windows answer the same broadcast and the other one can replace the document wholesale, so writes land and then vanish. Asking the app about its windows returns a note saying so, specifically so a client finds out before it writes rather than forty commands later.

**Give things names of two letters or more.** Placed points are named automatically A, B and so on, then A1, B1, from a counter that does not check what is already taken. Name a point `O` by hand and it collides with the fifteenth automatic name; `C1` collides with the twenty-ninth. From then on every reference to that name is refused as ambiguous, including references in a script that worked yesterday, and the failure shows up a long way from its cause. This is a bug, already filed, not behavior to work around.

## Related

- [CLI server](cli-server): turning it on, and what the Settings row shows.
- [CLI commands](cli-commands): the commands you can write, and what each one takes.
- [Preferences](preferences): where the control lives, under General.

< Previous: [CLI server](cli-server) | Next: [CLI commands](cli-commands) >
