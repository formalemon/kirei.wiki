# Configuration

kirei works with no configuration at all. Everything below is optional.

## Where settings live

| Where | What | Who writes it |
| --- | --- | --- |
| `~/.config/kirei/config.toml` | your settings | you (it's linked from `config/kirei/` in your checkout) |
| `~/.local/state/kirei/settings.toml` | what you chose in the **Settings** window or the control centre | kirei |
| `~/.local/state/kirei/` | everything else kirei remembers: the theme, wallpapers chosen with `kirei-wall set`, the notification history, Files' views, the screenshot picker's last region… | kirei |
| `/etc/kirei/greet.toml`, `/etc/kirei/config.toml` | the login screen, which runs before any home is readable | you, as root |

**Precedence:** `settings.toml` is laid over `config.toml` as every part
reads it. A choice made in the Settings window wins over the file, and the
file stays yours: kirei never rewrites it.

A key kirei doesn't know is reported as a warning when a part starts,
rather than silently ignored. Run the part in a terminal to see it (see
[[Troubleshooting]]).

## The Settings window

`Mod+Comma`, or `kirei-settings [PAGE]`, where PAGE is one of `look`,
`motion`, `bar`, `notifications`, `lock`, `night`. Every change
applies as you make it, to the parts that are running.

## The file

The full, commented reference with every default is
[`config.example.toml`](https://github.com/formalemon/kirei/blob/main/config.example.toml).
Copy what you want to change into `~/.config/kirei/config.toml`. Here is
what each table is for:

### Top level

| Key | Default | |
| --- | --- | --- |
| `theme` | `"vapor-sunset"` | the theme until one is chosen with `kirei-ctl theme set` |

### `[appearance]`

| Key | Default | |
| --- | --- | --- |
| `accent` | `"rose"` | the palette role used for focus and active things: `love`, `gold`, `rose`, `pine`, `foam`, `iris` |
| `font` | `"sans-serif"` | interface font (the install sets Archivo) |
| `mono_font` | `"monospace"` | terminal and code font (the install sets JetBrains Mono) |
| `font_size` | `14.0` | base text size, logical pixels |
| `icons` | `"auto"` | kirei draws its own icons; `"text"` puts letters in their place |
| `cursor`, `cursor_size` | `""`, `24` | an XCursor theme, given to niri, GTK and everything else |
| `terminal` | `""` | for programs that need one; empty: `$TERMINAL`, else alacritty |
| `terminal_opacity` | `1.0` | the terminal's background, given to Alacritty with the theme |

### `[motion]`

| Key | Default | |
| --- | --- | --- |
| `enabled` | `true` | `false`: every transition instant, and nothing moves by itself |
| `speed` | `1.0` | duration multiplier: `2.0` twice as slow |
| `style` | `"auto"` | `"snappy"`, `"rich"`, or `"auto"`: rich in the performance power profile |

See [[Design Language#motion]].

### The parts

| Table | Page |
| --- | --- |
| `[bar]` | [[The Bar]] |
| `[launch]` | [[Launcher]] |
| `[files]` | [[Files]] |
| `[notify]` | [[Notifications]] |
| `[ctl]` | [[Control Centre]] |
| `[wall]` | [[Themes and Wallpapers]] |
| `[dusk]` | [[Night Light and Keep Awake]] |
| `[power]`, `[lock]` | [[Lock, Power and Sleep]] |
| `[shot]` | [[Screenshots and Recording]] |

## Environment variables

These are for development and testing, not everyday use:

| Variable | |
| --- | --- |
| `KIREI_PREVIEW=<dir>` | tests that can, write what they draw there as PNGs |
| `KIREI_BLESS=1` | accept the current rendering as the new reference snapshot |
| `KIREI_OUTPUT=<name>` | have a part open on that screen |

See [[Contributing]].
