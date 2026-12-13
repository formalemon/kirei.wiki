# Design Language

kirei is one system: every surface follows the same few rules, and both
palettes use the same rules. The short version is in
[`DESIGN.md`](https://github.com/formalemon/kirei/blob/main/DESIGN.md);
this page explains the reasoning.

## Printed, not rendered

kirei started from a comment on a screenshot: *"looks so basic"*. Rounded
corners, a soft blurred shadow, a translucent pill bar. Each part was
fine, and none of it was anyone's own. kirei's answer is to look
**printed**: stickers on a page, not glass.

- **Ink.** Every surface has a 2 px ink outline: near-black `#0c0918` in
  Vapor Sunset, cocoa `#3d2830` in Strawberry Milk.
- **Hard shadows.** Depth is a solid offset shadow with no blur: 6 px for
  the control centre, 3 px for bar pieces and tiles. It's bubblegum pink
  in Vapor Sunset and ink in Strawberry Milk.
- **Windows** have a 3 px ink border. The focused one's border is the
  accent, and only it casts a shadow: 7 px, in ink, so it shows on either
  sky.
- **Never** blur, glow, or grey shadows. What sits behind text (the lock
  screen's wallpaper, the login's scene) is *quietened* towards the base
  colour, not blurred.

## Square, with one exception: the D

Corners are square: cards, dots, ticks and knobs alike.

The exception is **the D**: square where a surface meets the edge it came
from, fully round where it points into the screen. It's kirei's mark, used
for notifications, tags, the media row, and primary buttons. A screenshot's
size tag is a D, and so is the recording's timer and the "Take" button.

## Type

**Archivo** throughout, in three widths:

- condensed, heavy and uppercase for the clock, numbers and headings
- wide for names
- normal width for reading

**JetBrains Mono** in the terminal and the editor. Both are fetched,
pinned, by `./install`.

## Motion

### The stamp

Nothing fades in. A card **lands on its own shadow from 16 px up and to
the left**, in 220 ms on `cubic-bezier(.2,.8,.2,1)`, with no bounce. Cards
that open together follow 80 ms apart. Windows land on their ink shadow
and lift off it when closed. Notifications land from the top left and
peel off to the right. In the viewer each picture drops onto the mat.
Switching workspace stamps its number on a little tag beside the
workspace maps.

### Small things

- Hover lifts a surface 4 px and grows its shadow.
- A press pushes a button flat into its shadow.
- Leaving takes 150 ms.
- Bar pieces tilt a few degrees under the pointer. The workspace tiles fan
  out from the current one instead: those to its left dip left, those to
  its right dip right.

### Snappy and rich

| Style | When | Feel |
| --- | --- | --- |
| **snappy** | the default | every transition 100–220 ms, no bounce |
| **rich** | in the performance power profile, or chosen | half as long again, plus each part's signature: cards press into their shadow and their outline draws itself |

`[motion] style = "auto" | "snappy" | "rich"`, and `speed` scales every
duration. `enabled = false` means *still*: nothing moves that needn't,
not even the theme's sweep, the media wave or the charging stripes.

### Characters are not transitions

The cat and its world (the sea while music plays, a heart, the bell's
ring) keep their own pace and may overshoot. See [[The Cat]].

## No title bars

Windows are inked rectangles with flat shadows, set by niri. niri asks
apps not to draw their own decorations (`prefer-no-csd`), and apps that
draw one anyway are configured off where they allow it.

## Privacy is part of the design

What's for your eyes alone is **blocked from screen shares** by niri
layer rules: notifications, the clipboard history, polkit prompts and the
keyring's card. The clipboard history is kept in memory only, and what a
password manager marks secret is never read.
