# Installing

kirei is for **Arch Linux** with the **niri** compositor, and nothing else.
It builds from source in one step.

## What you need

| | Package | Why |
| --- | --- | --- |
| required | `niri` | the compositor kirei is made for |
| required | `rust` (1.89 or newer) | kirei is built from your checkout |
| required | `curl`, `libarchive` | fetching and unpacking the pinned cursor and fonts |
| required | `ttf-nerd-fonts-symbols` | the glyphs behind every font, and the prompt's |
| recommended | `pipewire`, `wireplumber` | sound, volume, the microphone |
| recommended | `iwd` | Wi-Fi in the control centre |
| recommended | `bluez` | Bluetooth in the control centre |
| recommended | `ffmpeg` | screen recording, videos in the viewer, music |
| recommended | `xdg-desktop-portal` and a backend (`xdg-desktop-portal-gtk`) | Files as every app's file chooser |
| optional | `greetd` | the login screen (see [[Boot and Login]]) |
| optional | `plymouth` | the boot splash (see [[Boot and Login]]) |
| optional | `alacritty`, `neovim`, `firefox` | the terminal, editor and browser kirei dresses |

Everything kirei talks to (`/sys`, iwd, BlueZ, logind, PipeWire) it talks
to directly, over its own sockets and D-Bus, so there are no helper CLIs to
install. Power profiles are the firmware's own (`/sys/firmware/acpi/platform_profile`).
Switching them needs a udev rule, and mounting internal disks a polkit
rule, both in `config/system/`: step 8 of `config/system/README.md`.

## Install

```sh
git clone https://github.com/formalemon/kirei ~/kirei
cd ~/kirei && ./install
```

Then log in to niri, or, if you're already in it:

```sh
niri msg action load-config-file
```

and start the parts that run all the time (or simply log out and in):
`kirei-bar`, `kirei-notify`, `kirei-wall`, `kirei-clip`, `kirei-dusk`,
`kirei-auth`, `kirei-lock watch`.

## What `./install` does, step by step

It is safe to run again at any time. What is already right is left alone,
and **it never overwrites a file that isn't its own**: anything in the way
is reported as `SKIPPED` for you to move.

1. **Links the configs** into `~/.config`: `niri`, `alacritty`, `nvim`,
   `fontconfig`, and `~/.bash_profile`, `~/.bashrc`. They're symlinks to
   your checkout, so a `git pull` updates them.
2. **Writes the first colours** (Vapor Sunset's) from `config/theme/render`,
   for the moments before kirei has written its own.
3. **Makes directories** the configs expect: `~/Pictures/Screenshots`,
   `~/.local/bin`, and the shell's state directories.
4. **Fetches the cursor and fonts** from their authors' own releases:
   Bibata Modern Ice, Archivo, JetBrains Mono, Noto Color Emoji. Each is
   **pinned and checked against a SHA-256** written in the script, so a run
   today and a run in a year fetch the same bytes.
5. **Dresses Firefox**: links `userChrome.css`, `userContent.css` and
   `user.js` into every profile it finds. (No profile yet? Start Firefox
   once and run `./install` again.)
6. **Builds kirei** with `cargo build --release --locked -p kirei`, copies
   it to `~/.local/share/kirei/bin/kirei` (copied, not linked, so a build in
   progress never pulls the desktop out from under itself), and puts a
   `kirei-<part>` link for every part in `~/.local/bin`.
7. **Wires every part into niri**: writes
   `~/.local/state/kirei/niri-kirei.kdl`, the list of
   `config/niri/kirei/<part>.kdl` files niri includes. Each holds what that
   part starts, its keys and its window rules.
8. **Lets the parts take their places**: the keyring becomes the session's
   Secret Service, the viewer opens pictures and videos, the music player
   opens sound files, Files becomes every app's file chooser. Each only
   claims what you haven't given to something else. `kirei-greet enable`
   prepares the login screen and *prints* the lines root has to run:
   **kirei never runs anything as root.**
9. **Sets the theme**: Vapor Sunset, unless Strawberry Milk is already
   chosen, then applies it to every program that follows it.

## Updating

```sh
cd ~/kirei && git pull && ./install
```

Parts that are already running keep the old program until they restart.
The simplest way is to log out and in. To restart one by hand, for example
the bar:

```sh
pkill -x kirei-bar; niri msg action spawn -- kirei-bar
```

## Release builds

Each tagged release on GitHub carries a tarball with `bin/kirei`, a
`bin/kirei-<part>` link to it for every part, and the boot menu
(`kirei-boot.efi`), with a `.sha256` beside it. They link
nothing but the C library. `./install` builds from source and is the
supported way in. The tarball is for looking, or for machines without a
Rust toolchain.

## Removing kirei

Everything kirei put in your home is either a link to the checkout or in a
directory of its own:

- the links: `~/.config/{niri,alacritty,nvim,fontconfig,kirei}`,
  `~/.bash_profile`, `~/.bashrc`, `~/.local/bin/kirei*`
- the program: `~/.local/share/kirei/`
- what kirei writes as it runs: `~/.local/state/kirei/`
- the fonts and cursor: `~/.local/share/fonts/{Archivo,JetBrainsMono,NotoColorEmoji}`,
  `~/.local/share/icons/Bibata-Modern-Ice`

Before deleting, give back what the parts took on:

```sh
kirei-keyring disable
kirei-view disable
kirei-listen disable
kirei-files portal disable
kirei-greet disable      # prints how to go back to the console login
```

The system steps you may have done by hand (boot menu, splash, login
screen) each say how to undo them in `config/system/README.md`.
