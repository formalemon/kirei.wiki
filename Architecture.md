# Architecture

## One program, many processes

Everything is one Rust workspace, built into **one binary, `kirei`**.
Every part is a subcommand (`kirei bar`, `kirei ctl theme set …`), and
`./install` puts a `kirei-<part>` link to the binary on your PATH for
each.

A part is told apart by **the name it was started as**: `kirei-bar` runs
the bar. `kirei bar` starts itself again under that name. So every part
still **runs as a process of its own**: one part failing never takes
another down, and `ps` says which is which.

## Drawn in software

There's no toolkit and no GPU path. Each part is a Wayland client that
draws into shared memory with **tiny-skia**, on **layer-shell** surfaces
(the bar, cards, overlays) or a plain window (Files, the viewer, Settings).
Text is shaped and laid out by kirei-ui's own text engine. This keeps every
part small and fast to start, and makes every surface easy to render
offscreen in tests.

## The crates

| Crate | |
| --- | --- |
| `kirei` | the one binary: dispatches to each part by name |
| `kirei-core` | the foundation, deliberately tiny (serde + toml): palettes and themes, config, paths, motion and style tokens, the IPC words, state files shared between parts |
| `kirei-ui` | the interface layer: the layer-shell/window runtime (`App`, `run`), the software canvas, text, pictures, the cat, stickers, figures (kirei's icons, drawn in code), clipboard, input |
| `kirei-sys` | direct clients for the system: `/sys`, iwd, BlueZ, logind, dconf, PipeWire, notifications. Its rule: **speak to the kernel or the service itself, never to a CLI wrapper** |
| `kirei-fs` | files without a window: listing in two passes, sorting, MIME types, applications, search, thumbnails, trash, git, file operations with undo |
| `kirei-media` | sound and moving pictures: what a file holds, decoded by ffmpeg, played in time through PipeWire |
| `kirei-scene` | the voxel pictures (the pagoda, the terraces), computed so they're the same every build |
| `kirei-bar`, `kirei-ctl`, `kirei-launch`, `kirei-notify`, `kirei-shot`, `kirei-files`, `kirei-view`, `kirei-listen`, `kirei-play`, `kirei-clip`, `kirei-lock`, `kirei-power`, `kirei-dusk`, `kirei-wall`, `kirei-splash`, `kirei-auth`, `kirei-keyring`, `kirei-greet`, `kirei-settings`, `kirei-tutor` | the parts |
| `kirei-boot` | the boot menu, built for `x86_64-unknown-uefi` (not part of the `kirei` binary) |

## How parts talk to each other

Parts never depend on each other being there. Each works alone, and they
find each other in three ways:

1. **Words over a socket.** A part others may need to reach listens on a
   Unix socket in `$XDG_RUNTIME_DIR` named after it (`kirei-notify.sock`,
   `kirei-shot-film.sock`), for one word per connection: `close`,
   `toggle`, `stop`, `mute`. A part that isn't running is simply not
   told.
2. **One copy at a time.** A part that must not run twice holds a lock on
   `<part>.lock` there for as long as it runs. The kernel lets go when the
   process ends, however it ends, so a crash never leaves a part locked
   out. Running such a part again usually tells the running copy to close
   (that's how one key opens and closes the launcher).
3. **State files.** Small files in `~/.local/state/kirei/`: the theme, Do
   not disturb, keep-awake, the notification count, a recording rolling.
   The bar watches that directory and redraws when any of them changes.
   For example, `kirei-shot` writes `film` (when it started, where it's
   going, muted or not), and the bar shows the red mark and the time from
   it.

Beyond kirei, parts speak the desktop's standards: niri's IPC socket for
workspaces and windows, D-Bus for notifications, MPRIS, the Secret
Service, polkit, the portal, and Wayland protocols (layer-shell,
session-lock, screencopy, data-control, idle-notify).

## The theme, live

`kirei-ctl theme set` writes the new theme's id to the state directory.
Every running part watches it and redraws in the new palette at once.
Then kirei-ctl writes each program's colour file (niri, Alacritty, GTK,
Firefox, …) and tells the program that can be told (Alacritty and Neovim
reload, GTK 3 is sent a theme change). The palettes themselves are TOML in
`crates/kirei-core/themes/`, built into the binary.

## Config, layered

`kirei_core::Context::load()` reads `config.toml`, lays
`settings.toml` (the Settings window's choices) over it, resolves the
theme, and collects warnings for unknown keys. Each part takes its own
table with `ctx.section("bar")` into a struct with `deny_unknown_fields`,
whose `Default` matches `config.example.toml` (a test checks that they
agree).

## Privacy by construction

- Layer surfaces that show private things (notifications, the clipboard
  history, polkit and keyring cards) are blocked from screencasts by niri
  rules.
- The clipboard history lives in memory only.
- The keyring is sealed with the TPM and never keeps your password.
- kirei never runs anything as root: system steps are printed for you to
  read and run.
