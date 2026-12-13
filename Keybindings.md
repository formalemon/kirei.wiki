# Keybindings

**Mod** is the Super (Windows) key. `Mod+Shift+/` shows niri's own overlay
of every binding with a title.

Bindings live in `config/niri/core/binds.kdl` (niri alone) and
`config/niri/kirei/<part>.kdl` (what each part adds). A part's file is read
after the core one, so where both bind a key, the part wins. That's how
kirei's screenshots replace niri's on Print, for example. To change a key,
edit the file in your checkout. It's linked into `~/.config/niri`, and niri
reloads it as soon as it's saved.

## kirei

| Key | Does | Part |
| --- | --- | --- |
| `Mod+Space` | launcher | launch |
| Calculator key | launcher, ready for a sum | launch |
| `Mod+C` | control centre | ctl |
| `Mod+Comma` | Settings | settings |
| `Mod+N` | notification history (again to close) | notify |
| `Mod+P` | what's playing | play |
| `Mod+E` | Files | files |
| `Mod+Ctrl+V` | clipboard history | clip |
| `Mod+Shift+E` | power menu | power |
| `Super+Alt+L` | lock the screen | lock |
| `Mod+Shift+A` | keep awake, or not: the cat wakes on the bar | ctl |
| `Mod+Shift+X` | pick a colour from the screen: its hex is copied | ctl |
| `Mod+Shift+L` / `Mod+Shift+H` | next / previous theme: the cat turns the page | splash |
| `Print`, `Mod+Shift+S` | screenshot: hold the screen still and choose | shot |
| `Ctrl+Print` | screenshot the whole screen at once | shot |
| `Alt+Print` | screenshot the focused window (niri's own) | niri |
| `Shift+Print`, `Mod+Alt+S` | record the screen; again to stop | shot |
| `Mod+Alt+M` | mute or unmute the recording's sound | shot |
| Volume keys | volume, shown on the bar as kirei's slider | ctl |
| Mic mute key | microphone on or off | ctl |
| Brightness keys | screen brightness | ctl |
| Keyboard light keys | keyboard backlight | ctl |
| Display key | the control centre's Displays page | ctl |
| Media keys | play/pause, next, previous, for whichever player is playing | play |

## Windows (niri)

| Key | Does |
| --- | --- |
| `Mod+T` / `Mod+B` | terminal (Alacritty) / browser (Firefox) |
| `Mod+Q` | close the window |
| `Mod+O` | overview |
| `Mod+H/J/K/L`, `Mod+arrows` | focus left / down / up / right |
| `Mod+Ctrl+H/J/K/L`, `Mod+Ctrl+arrows` | move the column or window |
| `Mod+Home` / `Mod+End` | first / last column (with `Ctrl`: move it there) |
| `Mod+[` / `Mod+]` | take the window into the column beside it, or out of it |
| `Mod+R` / `Mod+Shift+R` | next / previous preset column width |
| `Mod+Ctrl+Shift+R` | next preset window height |
| `Mod+Ctrl+R` | reset the window's height |
| `Mod+Minus` / `Mod+Equal` | column narrower / wider by 10% |
| `Mod+Shift+Minus` / `Mod+Shift+Equal` | window shorter / taller by 10% |
| `Mod+F` | maximise the column |
| `Mod+M` | maximise the window to the edges |
| `Mod+Shift+F`, `F11` | full screen |
| `Mod+Ctrl+F` | expand the column to the space left |
| `Mod+Shift+C` / `Mod+Ctrl+C` | centre the column / the visible columns |
| `Mod+V` | float the window, or tile it again |
| `Mod+Shift+V` | switch focus between floating and tiled |
| `Mod+W` | tabbed column |

## Workspaces and screens (niri)

| Key | Does |
| --- | --- |
| `Mod+1`…`Mod+9` | go to workspace N |
| `Mod+Ctrl+1`…`9` | move the column to workspace N |
| `Mod+U` / `Mod+I`, `Mod+Page Down/Up`, `Mod+wheel` | workspace below / above |
| `Mod+Ctrl+U` / `Mod+Ctrl+I` | move the column a workspace down / up |
| `Mod+Shift+U` / `Mod+Shift+I` | move the whole workspace down / up |
| `Mod+Shift+arrows`, `Mod+Shift+J/K` | focus the screen in that direction |
| `Mod+Shift+Ctrl+arrows` or `H/J/K/L` | move the column to that screen |

## Escape hatches

| Key | Does |
| --- | --- |
| `Mod+Shift+P` | turn the screens off |
| `Mod+Escape` | let a program have every key (for VMs and remote desktops), and back |
| `Ctrl+Alt+Delete` | leave niri (it asks first), even if nothing else answers |

## Inside the parts

Each part's own keys are on its page, and in `kirei <part> --help`:
[[Launcher]], [[Files]], [[Screenshots and Recording]],
[[Viewer, Music and Now Playing]], [[Lock, Power and Sleep]],
[[Clipboard]], [[Vim Tutor]].
