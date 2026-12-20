# Contributing

Bug reports, ideas and pull requests are welcome. Use the
[issue forms](https://github.com/formalemon/kirei/issues/new/choose):
there's one for bugs, one for ideas, and one for the look (something that
doesn't match the [[Design Language]]).

## Building

```sh
cargo build --release -p kirei      # the desktop
./install                           # build, and put it in place
```

Rust 1.89 or newer (edition 2024). The release profile is what the desktop
runs. Debug builds are fine for tests but noticeably slower to draw.

## Testing

```sh
cargo test --workspace --all-features
cargo clippy --workspace --all-features --tests
```

`kirei-ui`'s own tests need `--all-features` (they use its PNG support).

The same two run on GitHub for every push and pull request (the **test**
workflow), in an Arch container with the fonts the snapshots were drawn
with: Adwaita and Symbols Nerd Font from pacman, and JetBrains Mono and
Noto Color Emoji fetched with the pins in `config/install`. If a snapshot
differs there, the run keeps the new pictures and their diffs as an
artifact called *snapshots*. A second job builds the release tarball and
checks every part answers through its link.

Tests that read the clock must hold at any hour in any timezone: the
runner is on UTC.

### Looking at what you drew

Most parts can render themselves offscreen in tests. Set `KIREI_PREVIEW`
to a directory and those tests write PNGs there:

```sh
KIREI_PREVIEW=/tmp/kirei cargo test -p kirei-bar --lib preview
KIREI_PREVIEW=/tmp/kirei cargo test -p kirei-shot --lib pick
```

Judge them **at 1x**: kirei is designed for a 1920×1080 panel at scale 1,
with a 36 px bar.

### Snapshots

Some renders are checked against reference PNGs (`crates/*/snapshots/`).
When a change is meant to alter one, the test fails and writes the new
render and a diff to `target/snapshots/`. **Look at them**, and if the new
one is right, bless it:

```sh
KIREI_BLESS=1 cargo test -p kirei-ui --all-features --test render
```

## House style

- **No rustfmt.** The code is formatted by hand. Match what's around you:
  wide lines where they read better, aligned tables in tests, and so on.
- **Comments say why**, in plain sentences, in the voice of the rest
  (`//! ` module docs explain what the thing is for).
- **Speak to services directly.** `kirei-sys` talks to `/sys`, sockets and
  D-Bus, never to another program's command line.
- **Every part works alone**, and with no config file.
- **The design rules are rules**: ink outlines, hard shadows, square
  corners except the D, the stamp, no blur. See [[Design Language]].
- **Respect motion settings**: `ctx.motion.apply(...)` for transitions, and
  nothing moves when motion is off.
- **Never run anything as root.** Print the command instead.

## Commits and pull requests

Short, plain commit subjects that say what changed for the person using
it ("Workspace tiles fan out from the current one"). One change per pull
request, with a screenshot or a short recording for anything visible.
`kirei-shot` makes both.

Anything a person would notice also gets a line or two in
[`CHANGELOG.md`](https://github.com/formalemon/kirei/blob/main/CHANGELOG.md),
under **Unreleased**, in the same commit.

## Releases

Move `CHANGELOG.md`'s **Unreleased** lines under a heading for the
version and the date, bump `version` in the workspace `Cargo.toml`, then
push a tag `vX.Y.Z` that matches it. The release workflow runs the tests first, then builds
`kirei` and the boot menu on the oldest Ubuntu runner, so the binaries run
on any newer glibc. `.github/pack` makes the tarball (`bin/kirei`, a
`bin/kirei-<part>` link for every part, `kirei-boot.efi`, the README, the
licence and the example config) and checks each part answers before
anything is published, with a checksum and notes listing the commits
since the last tag.
