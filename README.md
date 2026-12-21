# hackable

The [Base42](https://42.mk) hackable desktop: self-written replacements
for the day-to-day system software we use, in the suckless spirit —
small C programs, compiled-in configuration, minimal dependencies,
`-Wall -Wextra -pedantic` clean.

It comes in two shapes:

- **A distro.** [hos](https://github.com/42dotmk/hos) is the hackable
  tools as a bootable live ISO, from the kernel up: hos's own init,
  initramfs, boot scripts, service manager and installer over packages
  and a kernel from the Void repositories — the whole desktop as an
  operating system, sources included.
- **Separate apps.** Every tool lives in its own repository, builds on
  its own, and runs on any Linux desktop. They interoperate only through
  standard protocols (EWMH, XEmbed, D-Bus, OSC escape sequences,
  sendmail-compatible SMTP), so each one can replace — or be replaced
  by — its third-party counterpart. Use one, a few, or all of them.

This meta-repo ties the pieces together. The submodule pins are a
**known-good set**: these exact commits run together as a live desktop
session, and are what a hos ISO is built from.

## The tools

| Project | What it is |
|---|---|
| [hed](https://github.com/42dotmk/hed) | Terminal text editor, plugin-first architecture, tree-sitter highlighting, swappable vim/emacs/vscode keymaps |
| [hterm](https://github.com/42dotmk/hterm) | SDL2 terminal emulator; SDL-free emulator core with headless tests |
| [hwm](https://github.com/42dotmk/hwm) | Scrollable-column (niri-style layout, dwm-style construction) X11 tiling window manager |
| [hws](https://github.com/42dotmk/hws) | Niri-style workspace/window overview overlay for X11 (EWMH, live composited thumbnails) |
| [htray](https://github.com/42dotmk/htray) | System tray + status bar overlay for X11 (XEmbed, single file) |
| [hnd](https://github.com/42dotmk/hnd) | Desktop notification daemon (org.freedesktop.Notifications over raw libdbus, single file) |
| [hbg](https://github.com/42dotmk/hbg) | Background setter/rotator: cover-scales images onto each monitor, esetroot pixmap protocol (single file) |
| [hmenu](https://github.com/42dotmk/hmenu) | Rofi-style launcher (item lists from shell commands, matching delegated to `fzf --filter`, single file), with the `hmenu-xbps`, `hmenu-pass`, `hmenu-askpass` and `hmenu-wifi` helpers |
| [hml](https://github.com/42dotmk/hml) | Mail in one binary: IMAP/Maildir sync with mbsync-compatible on-disk state, SMTP send with local delivery for `@hai` addresses, notmuch-style search index (SQLite FTS5) |
| [hstt](https://github.com/42dotmk/hstt) | Speech-to-text dictation: hotkey-toggled recording, transcription by a pluggable engine (local whisper.cpp, or the OpenAI realtime API streamed with live typing), types into the focused window |
| [hweb](https://github.com/42dotmk/hweb) | Vim-like WebKitGTK browser: one window per process, modal keys, events on stdout / commands on stdin or a per-window control socket, driven by `hwebc` (or `import hweb`): click, type, scroll, dump the DOM or the page text, screenshot |
| [hai](https://github.com/42dotmk/hai) | Hackable AI: agentic loop in C for any OpenAI-compatible model (tool calling, SSE streaming), daemon + client, speaks and listens through piper and hstt. Conversations are Maildirs (mail to `main@hai` starts a run), children delegate by mail, skills as markdown; a Go port lives beside the C in the same repo (`make go`) |
| [hsm](https://github.com/42dotmk/hsm) | Runit-style service supervisor (daemon `hsmd` + client `hsm`), runit's on-disk protocols so `sv` works too; runs as PID 1 on hos |

## The distro

[hos](https://github.com/42dotmk/hos) turns the toolset into a bootable
live ISO: packages and kernel from the Void repositories (xbps), and
above them hos's own — a static C init in an initramfs it builds itself,
`hsmd` as pid 1 with hos's boot scripts, a grub menu, an installer — with
the tools' sources on the ISO at `/usr/src/hackable` and binaries
symlinked into `/bin`. Boot it, edit the source, `make`, and you are
running your change. The ISO is described by `PACKAGES`, `SERVICES`,
`IGNORE`, `overlay/` and `init/`; no void-mklive, no dracut.

```sh
cd hos
make iso     # build the ISO (no sudo: root work runs in a user namespace)
make qemu    # boot the newest ISO under kvm
```

## The apps, on your existing desktop

```sh
git clone --recursive https://github.com/42dotmk/hackable
cd hackable
make            # build every project
make install    # symlink everything into ~/.local/bin (no sudo)
make hwm        # or build (and cd hwm && make install) just one
```

Each subproject's own README covers its usage and per-project install
(where it has one — see below). Nothing here assumes the rest of the
set is present.

## Conventions

- Pure C11, minimal dependencies; the compiler flags are the linter.
- Configuration is compiled in (`config.h`): change the source,
  recompile. Three tools add a thin overlay for settings worth changing
  without a rebuild — `hmenu` (the pilot), `hstt` and `hai` read
  `~/.config/hackable/<tool>.conf` over the compiled defaults through
  `vendor/hconf.h`; each answers `<tool> --check` to show the effective
  configuration. The rest of the set may follow.
- `make` builds, `make install` symlinks into `~/.local/bin`,
  `make clean` cleans — in every repo. (hed's own `make install` is a
  system install; `make install-dev` is the symlink one, and the root
  `Makefile` uses it.)
- The tools interoperate only through standard protocols, so each
  remains usable with third-party counterparts.

## Working on the repo

Each tool is an independent git repository, pulled in here as a
submodule: `git status` at the top shows which pins moved, not the
changes inside them. `git log` shows the known-good set. hos is not in
the root `Makefile` (it builds a whole ISO from the network, minutes not
seconds); build it from `hos/`.

```sh
make <project>                 # build one
make -C <project> install      # install one
make -C <project> check        # its suite, where it has one (hed: make test)
make uninstall                 # remove all the symlinks
```

Per-project test suites: `hed` (`make test`), `hterm`, `hwm` (layout
core) and `hai` (mail client, agent loop, wire format; `make go-check`
for the Go port) have one. `hsm` has no unit tests — hos's `vmtest.py`
boots the ISO under qemu for it. Everything else is checked by running
it.

Every tool answers `NAME -h`, and the ones with runtime config answer
`NAME --check`. Subprojects without a README (htray, hnd, hstt, hweb,
hbg) are documented by `-h`, their `config.h` and their `CLAUDE.md`.
