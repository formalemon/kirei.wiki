# Troubleshooting

## First, where to look

Parts started by niri have nowhere to print, so to see what one says, stop
it and run it in a terminal:

```sh
pkill -x kirei-bar; kirei-bar               # its warnings and errors print here
# Ctrl+C, then give it back to niri:
niri msg action spawn -- kirei-bar
```

A mistake in `config.toml` (an unknown key, a value of the wrong kind)
prints as `kirei-bar: warning: …` when the part starts.

Every part answers `--help`, and most have a `status`:
`kirei-shot status`, `kirei-dusk status`, `kirei-keyring status`,
`kirei-ctl theme apply` (which says how each program stands).

## A part isn't there

Parts that run all the time are started by niri at login
(`spawn-at-startup` in `config/niri/kirei/<part>.kdl`). If one isn't
running:

```sh
pgrep -a kirei                               # what is running
niri msg action spawn -- kirei-bar           # start one, as niri would
```

Starting through `niri msg action spawn` keeps it out of your terminal's
session, so closing the terminal doesn't take it with it.

If none of kirei's keys work, niri may not be including kirei's pieces:

```sh
cat ~/.local/state/kirei/niri-kirei.kdl      # should list config/niri/kirei/*.kdl
niri validate                                # is the config sound?
```

Run `./install` again to rewrite the list.

## After updating, nothing changed

Running parts keep the program they started with. Log out and in, or
restart the part (above). Check the new build is in place with
`kirei --version`.

## `./install` says SKIPPED

Something that isn't kirei's is where kirei wants to put a link: your own
`~/.config/niri`, say. kirei never overwrites it. Move it aside (`mv
~/.config/niri ~/.config/niri.mine`) and run `./install` again.

## The screenshot picker

- **Esc or a right-click always leaves it.**
- It opens on the screen with the focus.
- It remembers the last region you took, but never the whole screen: a
  click selects the whole screen, and dragging anywhere then draws a new
  region.
- Pressing Print while it's open closes it.

## A recording won't start, or won't stop

- Recording needs `ffmpeg`. Its own messages go to
  `$XDG_RUNTIME_DIR/kirei-shot-ffmpeg.log`.
- `kirei-shot status` says whether one is rolling. `kirei-shot stop` stops it.
- The sound is the default output's monitor (PipeWire). If the recording is
  silent, check `kirei-ctl volume output` shows the output you expect.

## The theme didn't reach a program

`kirei-ctl theme apply` re-applies the theme everywhere and says, program
by program, what it did. A program that isn't installed is passed over.
Drop a name from `[ctl] theme_targets` to have kirei leave that program
alone. Firefox needs a profile to exist before `./install` can dress it.

## The control centre has no Wi-Fi or Bluetooth

kirei speaks to **iwd** and **BlueZ** directly. NetworkManager or wpa_supplicant
alone won't show up: `systemctl status iwd bluetooth`.

## Power profiles do nothing

Switching the platform profile needs the udev rule in
`config/system/udev/90-kirei-power-profile.rules` (step 8 of
`config/system/README.md`). Without it, `kirei-ctl profile set` is refused
and the lock screen can't hold the low-power profile.

## The login screen doesn't come up

Ctrl+Alt+F2 gives a text login. From there:

```sh
journalctl -b -1 -t kirei-greet               # what went wrong last boot
sudo systemctl disable greetd && systemctl reboot   # the console login back
```

See [[Boot and Login]].

## Starting over with kirei's state

Everything kirei remembers is in `~/.local/state/kirei/`. Deleting a file
there resets that one thing (`shot` the screenshot picker, `views.toml`
Files' per-folder views, `settings.toml` what was chosen in Settings).
Deleting the directory resets it all; kirei writes it again as it runs,
and `./install` restores the theme.

## Reporting it

If none of this helps, [open an issue](https://github.com/formalemon/kirei/issues/new/choose).
The bug form asks for `kirei --version`, `niri --version`, and what the
part printed. Read them before pasting: they can hold file names,
network names or window titles.
