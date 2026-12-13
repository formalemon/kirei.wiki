# Control Centre

`kirei-ctl` is two things in one: **a panel** (`Mod+C`, or rest the
pointer on the bar's readings) and **a command line** for everything the
panel does, for keys and scripts. It talks to the services themselves:
iwd for Wi-Fi, BlueZ for Bluetooth, PipeWire for sound, `/sys` or logind
for brightness, dconf for dark or light. It never shells out to another
program.

![the control centre](https://raw.githubusercontent.com/formalemon/kirei/main/docs/control-centre.png)

## The panel

`kirei-ctl --page NAME` opens it on a page (an open panel turns to it):
`settings`, `wifi`, `bluetooth`, `sound`, `displays`, `theme`.

- **The first page**: Wi-Fi and Bluetooth, sliders for brightness and
  volume, and the machine's state. **Tap the brightness row** for the
  night light: the sun turns to a moon and the level goes ember.
- **Settings**, beside it: the theme, Do not disturb, and when to lock,
  darken and sleep. These go to `settings.toml` (see [[Configuration]]).
- **Wi-Fi**: networks in range, connect (it asks for a passphrase when
  needed), forget.
- **Bluetooth**: known and nearby devices, pair, connect, forget. Pairing
  codes are asked by `kirei-auth` (see [[Passwords, Polkit and the Keyring]]).
- **Sound**: the output's volume and each playing application's, the
  microphone's level, and which devices to use.
- **Displays**: each screen on or off, its size and refresh rate, its
  scale, and variable refresh. niri applies each at once. What you set is
  kept in `~/.local/state/kirei/outputs.kdl`, which niri reads first.
- **Theme**: the two palettes, and what follows them.

## The command line

### Wi-Fi (iwd)

```sh
kirei-ctl wifi                      # radio, connection, networks in range
kirei-ctl wifi on | off
kirei-ctl wifi scan
kirei-ctl wifi connect "NAME"       # asks for the passphrase if needed
kirei-ctl wifi disconnect
kirei-ctl wifi forget "NAME"
```

### Bluetooth (BlueZ)

```sh
kirei-ctl bluetooth                 # radio and known devices
kirei-ctl bluetooth on | off
kirei-ctl bluetooth scan [SECONDS]  # 8 by default
kirei-ctl bluetooth connect DEVICE  # pairs first if new
kirei-ctl bluetooth disconnect DEVICE
kirei-ctl bluetooth forget DEVICE
```

DEVICE is a name, the start of one, or an address.

### Sound (PipeWire)

```sh
kirei-ctl volume                    # output, and each application's
kirei-ctl volume 40 | up | down [STEP]
kirei-ctl volume mute | unmute | toggle
kirei-ctl volume app firefox 30     # one application
kirei-ctl volume output [NAME]      # list outputs, or play through one
kirei-ctl mic [N | up | down | mute | unmute | toggle]
kirei-ctl mic input NAME
```

A device NAME can be any distinctive part of it.

### Hardware

```sh
kirei-ctl power                     # battery, profile, temperature, fans, brightness
kirei-ctl brightness [N | up | down [STEP]]
kirei-ctl brightness keyboard [N | up | down]
kirei-ctl profile                   # the platform profile and the choices
kirei-ctl profile set performance | next
```

Switching profiles needs the udev rule in `config/system/udev/` (see [[Installing]]).
The *performance* profile turns on *rich* motion when `[motion] style =
"auto"`.

### Quiet and awake

```sh
kirei-ctl dnd on | off | toggle | 1h | 2h30m
kirei-ctl awake on | off | toggle | 45m
```

### Clipboard and colour

```sh
kirei-ctl copy "some text"          # copy, and hold it until something else is
kirei-ctl colour                    # pick from the screen: hex copied, and said
```

### Theme and cursor

See [[Themes and Wallpapers]]: `theme [list | current | set ID | next |
apply | show [ID]]`, `cursor [list | set NAME [SIZE] | size N]`.

## Configuration

```toml
[ctl]
width = 340
theme_targets = ["niri", "alacritty", "neovim", "gtk", "fonts", "cursor", "firefox", "qt", "flatpak", "console"]
```
