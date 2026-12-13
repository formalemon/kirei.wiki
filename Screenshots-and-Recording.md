# Screenshots and Recording

`kirei-shot`: one picker for both, built on wlr-screencopy.

## Taking a screenshot

`Print` or `Mod+Shift+S`. The screen is **held still** and **quietened**
towards the theme's base colour. What you drag over comes back to life,
with inked corner knobs and its size, in real pixels, on a little D tag. A
toolbar at the bottom (or the top, if the region reaches down there) has
*Shot* and *Film* and the D-shaped *Take* button.

Take it and **the shutter flashes**, the region lifts off the screen as a
print on its own shadow and is tossed into the corner, where "Screenshot
saved" lands with it. The PNG is saved and is **already on the
clipboard**. The notification's *Open* and *Show in Files* buttons take you
to it.

Other ways in:

| | |
| --- | --- |
| `Ctrl+Print`, `kirei-shot screen` | the whole screen with the focus, at once |
| `Alt+Print`, `kirei-shot window` | the focused window (niri's own shot, which works even when it's covered) |
| `kirei-shot --delay 3` | wait first |
| the launcher: "Screenshot" | |

## Recording the screen

`Shift+Print` or `Mod+Alt+S` opens the same picker set to **Film**, or
press `Tab` in the picker. Choose a region (or click for the whole
screen) and press Enter.

- The seconds are **counted in**, stamped one after another (3 by default).
- The region's corners stay marked **just outside** it, so the marks are
  never in the video. Above it, a tag shows a blinking dot and the time.
  A whole-screen recording shows nothing on screen at all.
- The bar shows a **red ring and the time it has run**.
- **Stop** it by pressing `Shift+Print` again, clicking the bar's mark,
  or `kirei-shot stop`.
- Out comes an **MP4** (H.264, BT.709 colour), announced with its first
  frame and its length.

### Sound

Recordings carry **the sound the machine plays** (the default output's
monitor, through PipeWire), never the microphone.

- In the picker, `m` or the speaker button chooses whether a recording
  **starts muted**.
- While it rolls, **mute or unmute** with `Mod+Alt+M`, a right-click on the
  bar's mark, or `kirei-shot mute`. A crossed-out speaker shows beside
  the time on the bar and on the region's tag. The silence is written into
  the sound track, so sound and picture stay in step.

## In the picker

| | |
| --- | --- |
| drag | choose a region |
| drag inside it / by a corner | move it / resize it |
| click | the whole screen (then drag anywhere to draw a new region) |
| `Enter`, `Space`, double-click inside | take it |
| `Tab`, `s` / `f` | shot or film |
| `m` | film with the machine's sound, or start muted |
| `a` | the whole screen |
| arrows | move the region a pixel (`Shift`: ten) |
| `Ctrl`+arrows | change its size |
| `Esc`, right-click | leave |

The picker remembers the last region you took and opens on it next time,
on the same size of screen. It never remembers the whole screen.

## Commands

```sh
kirei-shot                 # the picker (also: shot)
kirei-shot film            # the picker, set to film; stops a recording that's rolling
kirei-shot screen          # whole screen, at once
kirei-shot window          # the focused window
kirei-shot stop
kirei-shot mute            # toggle the recording's sound
kirei-shot status          # rolling, or still
```

## Configuration

```toml
[shot]
pictures  = "~/Pictures/Screenshots"   # "Screenshot from 2026-12-13 10-35-53.png"
videos    = "~/Videos/Recordings"
fps       = 60
countdown = 3      # 0 starts at once
quality   = 20     # x264 CRF: lower is better and bigger; 18 is all but lossless
```

## Limits

- The picker works on the screen with the focus.
- Hovering to pick a window isn't possible (niri doesn't say where tiled
  windows are). `Alt+Print` takes the focused one.
- Recording needs `ffmpeg`. Its messages go to
  `$XDG_RUNTIME_DIR/kirei-shot-ffmpeg.log`.
