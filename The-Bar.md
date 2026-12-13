# The Bar

![the bar, Vapor Sunset](https://raw.githubusercontent.com/formalemon/kirei/main/docs/bar-vapor-sunset.png)
![the bar, Strawberry Milk](https://raw.githubusercontent.com/formalemon/kirei/main/docs/bar-strawberry-milk.png)

`kirei-bar`, started by niri at login. One bar on every screen, coming
and going as screens are plugged in. Pieces float on a clear strip, each a
sticker on its own hard shadow. Left to right:

## 1. Workspace maps

Each workspace is **a tiny map of its window columns**, read live from
niri. The current one is a solid block of the accent with its columns cut
out of it. At rest only the current workspace shows. **Hover** and every
workspace opens out, the tiles fanning away from the current one.

- **Click a dot** to focus that window. While the pointer is on a dot the
  clock says the window's title.
- **Click a tile** to go to that workspace.
- Switching workspace stamps its number on a small tag beside the maps,
  with three stripes running out behind it.

## 2. The stage

In the middle, only while it has something to show:

- **the sea**, while anything plays (any MPRIS player: a YouTube tab,
  Spotify, mpv, kirei-listen). Rest the pointer there for the now-playing
  card, click to play or pause.
- **[[The Cat]]**, while the machine is kept awake.

## 3. Readings

One sticker for everything about the machine: Wi-Fi bars (stamped up one
after another) or a cable, the battery with its level, a moon while the
night light is on, the microphone when it's in use, a mark while the
screen is shared, and anything else out of the ordinary.

- **Scroll** on it to turn the volume. Volume and brightness changes show
  here for a moment as kirei's slider.
- **Rest the pointer** on it to open the control centre under it.
- **While recording** (see [[Screenshots and Recording]]): a red ring and
  the time it has run come first. **Click** it to stop the recording,
  **right-click** to mute or unmute its sound (a crossed-out speaker shows
  while muted).
- While sharing the screen, **click** the share mark to stop sharing.

## 4. The bell

A sticker of its own. Waiting notifications pile up under it as up to
three tilted stickers, and something new arriving rings it. **Click** for
the history (see [[Notifications]]). Its slash means Do not disturb is on.

## 5. The clock

Condensed numerals **cut out of a solid accent block**, as if stamped. Rest
the pointer there for the month (when nothing plays).

## Configuration

```toml
[bar]
height   = 36                   # pixels; the icons scale with it
position = "top"                # or "bottom"
clock    = "%a %-d %b  %H:%M"   # strftime
control_center = true           # open kirei-ctl when resting on the readings
now_playing    = true           # the sea, and the card under it
calendar       = true           # the month under the clock
opacity  = 0.9                  # how solid the stickers are
outputs  = []                   # screens to have a bar, by name; none: all
```

From the command line:

```sh
kirei-bar --output eDP-1            # one screen only (niri msg outputs)
kirei-bar --dropdown                # the month under the clock, open
```

## Fitting windows round it

`config/niri/kirei/bar.kdl` gives niri struts so windows sit 8 px under
the stickers and 8 px from the other edges, half the gap between windows.
Change them there if you change the bar's height.
