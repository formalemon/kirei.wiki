# Themes and Wallpapers

## Two palettes, and only two

| Role | Vapor Sunset (dark, default) | Strawberry Milk (light) |
| --- | --- | --- |
| base | `#1b1530` | `#fff4f5` |
| surface | `#261d40` | `#ffffff` |
| overlay | `#33285a` | `#f6d6dd` |
| muted | `#7e70a6` | `#9c7a84` |
| subtle | `#b0a3d4` | `#866670` |
| text | `#fbefff` | `#4a3239` |
| love | `#ff8fab` | `#d9667f` |
| gold | `#ffd3a5` | `#e0a94a` |
| rose | `#ffb3d9` | `#f4a3b5` |
| pine | `#7f9cf0` | `#5f9e97` |
| foam | `#9ff0e0` | `#9fd6cf` |
| iris | `#a5c8ff` | `#b9a8e8` |
| ink | `#0c0918` | `#3d2830` |
| shadow | `#ffb3d9` | `#3d2830` |

The roles are Rosé Pine's, so editors and tools that know Rosé Pine map
onto them. The palettes live in `crates/kirei-core/themes/`.

`[appearance] accent` picks which role marks focus and active things
(`rose` by default).

## Switching

```sh
kirei-ctl theme set strawberry-milk   # or vapor-sunset
kirei-ctl theme next
kirei-ctl theme current
kirei-ctl theme show vapor-sunset     # print a palette
```

Or **`Mod+Shift+L` / `Mod+Shift+H`**: the cat turns the page (below).
Or let the sun do it: `[dusk] day_theme` and `night_theme` (see
[[Night Light and Keep Awake]]).

## What follows a theme

`kirei-ctl theme set` recolours kirei at once, and with it every program
in `[ctl] theme_targets`:

| Target | What happens |
| --- | --- |
| `niri` | borders, focus ring, shadows: `~/.local/state/kirei/niri.kdl`, which niri includes and reloads |
| `alacritty` | colours and opacity, live in every open terminal |
| `neovim` | the theme, in every running Neovim |
| `gtk` | GTK 3 through kirei's own GTK themes (reloaded live), GTK 4 through an import; dark or light scheme set |
| `fonts` | fontconfig and GTK told the fonts kirei uses |
| `cursor` | niri, GTK and everything that asks for no theme |
| `firefox` | interface and content colours; dark and light switch as it runs |
| `qt` | palette and fonts through qt6ct |
| `flatpak` | the same for Flatpak apps, if Flatpak is installed |
| `console` | the text consoles' sixteen colours (`vtrgb`), with the optional units in `config/system/` |

A program that isn't installed is passed over. Drop a name to have kirei
leave that program alone. `kirei-ctl theme apply` runs it all again and
reports on each.

## The page turn

`kirei-splash next` (`Mod+Shift+L`), `kirei-splash prev` (`Mod+Shift+H`),
or `kirei-splash <theme>`:

The screen pulls back into a thick print, and the cat comes down with it,
sitting on its top edge as cats sit on monitors, tail hanging over. The
next theme's wallpaper rises into sight. The cat watches it, wiggles, and
pounces, and its push sends the old print spinning away. It lands on the
new one, rocking it, and rides it forward until it *is* the screen, only
its tail left hanging over the top. Everything changes behind it, out of
sight. With motion off, the theme simply changes.

## Wallpaper

`kirei-wall` runs once per session and stays behind every window on every
screen, including niri's overview backdrop. It shows **one picture per
theme**, with a default for themes without one, and fades between them on
a theme switch.

```sh
kirei-wall set ~/Pictures/quiet.jpg                 # default for every theme
kirei-wall set ~/Pictures/morning.png --theme strawberry-milk
kirei-wall set ~/Pictures/night.png --current       # the theme active now
kirei-wall unset --current
kirei-wall list                                     # which theme gets what, and why
```

Or in `config.toml`:

```toml
[wall]
fit = "cover"            # "contain" shows the whole picture on the base colour
default = "~/Pictures/walls/quiet.jpg"

[wall.themes]
strawberry-milk = "~/Pictures/walls/morning.png"
```

A picture chosen with `set` wins over the file. With neither, the theme's
base colour is the wallpaper. The viewer's `w` key makes the picture
you're looking at the wallpaper.

kirei's own two wallpapers are drawn in code, by kirei-splash, and kept in
`config/kirei/wallpapers/`.

## Fonts and cursor

```toml
[appearance]
font = "Archivo"
mono_font = "JetBrains Mono"
cursor = "Bibata-Modern-Ice"
cursor_size = 24
```

`kirei-ctl cursor` lists installed cursor themes, `kirei-ctl cursor set
<name> [size]` tries one everywhere at once, and `kirei-ctl cursor size N`
changes only the size.
