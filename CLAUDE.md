# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A workspace of self-written replacements for the user's day-to-day system software ("hackable" tools — see `README.md`). It ships in two shapes at once: as **separate apps** — every tool builds and runs standalone on any Linux desktop, speaking only standard protocols so it can pair with third-party counterparts — and as **an entire distro**, `hos/`, which packs the toolset onto a bootable live ISO with `hsmd` as init (packages and kernel from the Void repositories, everything above them hos's own). Keep both audiences in mind: a tool must never grow a hard dependency on its siblings, and workspace-level changes should consider what lands on the ISO.

It is not one codebase: each subdirectory is an **independent git repository** with its own `CLAUDE.md` containing the build commands, architecture, and style rules for that project. Always read the subproject's `CLAUDE.md` before working in it; this file only orients you across them.

| Project | What it is |
|---|---|
| `hed/` | Terminal text editor in C, plugin-first architecture, tree-sitter highlighting, swappable vim/emacs/vscode keymaps |
| `hterm/` | SDL2 terminal emulator; SDL-free emulator core (`term.c`) with headless tests via `make check` |
| `hwm/` | Scrollable-column (niri-style layout, dwm-style construction) X11 tiling window manager |
| `hws/` | Niri-style workspace/window overview overlay for X11 (EWMH client, live composited thumbnails) |
| `htray/` | System tray + status bar overlay for X11 (XEmbed, single file) |
| `hnd/` | Desktop notification daemon (org.freedesktop.Notifications over raw libdbus, single file) |
| `hbg/` | Root-window background setter/rotator: cover-scales images from a directory onto each monitor, esetroot pixmap protocol, SIGUSR1 skips (single file, vendored stb_image) |
| `hmenu/` | Rofi-style launcher (centered X11 window, item lists from shell commands, matching delegated to `fzf --filter`, single file) |
| `hsm/` | Runit-style service supervisor (daemon `hsmd` + client `hsm`), in progress |
| `hml/` | Mail in one binary: IMAP/Maildir sync with mbsync-compatible on-disk state (shares `~/.mail` with mbsync), SMTP send with local delivery for `@hai` addresses (into `~/.mail/hai/<name>/`, hai's message bus), and a notmuch-style search index (`hml new`/`search`/`count`/`tags`, SQLite FTS5) |
| `hstt/` | Speech-to-text dictation: hotkey-toggled mic recording, transcription by a pluggable engine (local whisper.cpp, or the OpenAI realtime API streamed over a websocket with live typing), types into the focused X11 window via XTEST; a `models[]` capability table in config.h says which model detects the end of speech |
| `hweb/` | Vim-like WebKitGTK browser: one window per process, modal keys, request headers via a web-process extension, JS injection, events on stdout / commands on stdin or a per-window control socket driven by `hwebc` (chrome-dumper's automation surface: click/type/select/scroll/highlight/dump in `auto.js`, real synthesized mouse and key input, screenshots) |
| `hai/` | Hackable AI: agentic loop + harness in C for any OpenAI-compatible model (tool calling, SSE), daemon `haid` + client `hai`, talks by voice through hstt and piper, conversations stored as mail (one Maildir per agent, `~/.mail/hai/<name>/`: inbox in `new/`, every session a thread in `cur/`; `hml send main@hai` starts a run, replies go to `user@hai`), child agents (`delegate` spawns a second haid with its own address and talks to it by mail), skills as markdown, `make check` tests |
| `hos/` | The distribution: the hackable tools as a bootable live ISO (`make iso`, no sudo — root work runs in a user namespace). A rootfs from the Void repositories via xbps (`PACKAGES`, hos's own base list), hos's static C initramfs init (`init/`, finds the medium by label, loads drivers by modalias), its own boot scripts, gettys, boot menu (grub-mkrescue) and installer (`hos-install`); no void-mklive, dracut, base-system or runit-void. Sources on the ISO at `/usr/src/hackable` with binaries symlinked into `/bin`. Not in the root Makefile fan-out (network, minutes) |
## Shared conventions

All projects follow the same suckless-style ethos, so cross-project habits transfer:

- Pure C11, minimal dependencies, `-pedantic -Wall -Wextra` builds that must stay warning-free — the compiler flags are the linter.
- Configuration is compiled in: every project keeps its settings in a `config.h` included by the main source file (hed's is `src/config.h`). Changing structure means editing source and recompiling. Exception in progress: hmenu pilots `vendor/hconf.h`, a tiny shared reader that overlays values from `~/.config/hackable/<tool>.conf` onto the config.h defaults (env vars still win); validate with `<tool> --check`. hstt adopted it second (model/engine switching without a rebuild). If the pilot holds, the other tools adopt the same pattern.
- `make` builds, `make install` symlinks into `~/.local/bin` (no sudo), `make clean` cleans. The root `Makefile` fans these out across all projects (`make`, `make install`, `make <project>`); hed is the one exception — its symlink install target is `install-dev`, which the root makefile uses.
- Only hed (`make test`), hterm (`make check`), hwm (`make check`, layout core only) and hai (`make check`) have test suites. The X11 projects are otherwise verified by running them (hwm and hweb can be driven under Xephyr; see their CLAUDE.md).
- `vendor/stb_ds.h` is the shared dynamic-array vendored dependency where one is needed.
- Prefer deleting features to adding flags; keep code small and readable. Formatting is uniform: every repo carries the same `.clang-format` (hed's — 4-space indent, attached braces, 160 columns, sorted includes; hed's `fmt` plugin runs plain `clang-format -i`), so run `clang-format -i` on files you touch.

## Cross-project relationships

These tools are developed against each other and run together as the user's live desktop session: `hwm` is the WM, `hterm` the terminal, `hed` the editor, `htray`/`hws` are EWMH companions to `hwm`. Consequences:

- A bug observed in one tool may belong to a sibling (e.g. terminal rendering issues seen in hed may be hterm's or hwm's fault); fixes sometimes land in the neighbor repo.
- Rebuilding can go live immediately: a running `hwm` watches its own binary and re-execs after `make` replaces it. Be aware of this before rebuilding hwm on the user's machine.
- `hws`, `htray`, and `hwm` interoperate purely through EWMH root-window messages — they must stay WM/client-agnostic, not grow private protocols.
- `hai` and `hml` meet only on standard formats, and hai only through its mail client (`hai/post.h`, an API whose names are aliases for the client the build picks): the default `hml` client writes mail through a sendmail-shaped command (`hml send -t`) and keeps the inbox and the sessions as the plain Maildirs hml indexes (format in `hai/MAIL.md`), asking hml only for search. hml's local delivery for `@hai` addresses is what makes the bus, and its index is how sessions are searched. hai links nothing of hml's.
- hed is a third party to that bus on the same terms: its `mail` plugin reads hai's sessions because they are Maildirs hml indexes, and its `hai` plugin adds only what mail cannot show — the agent tree from `hai tree` — and mails turns with `hml send -t`. No socket protocol between hed and haid; the contract is `hai/MAIL.md` plus hml's index.
- `hws` yields its keyboard/pointer grab (and stops re-raising) while an override-redirect `_NET_WM_WINDOW_TYPE_DIALOG` window is mapped — that is how `hmenu` works on top of the overview. It keys on the EWMH window type, not on hmenu specifically; any grabbing popup that sets DIALOG gets the same courtesy.
