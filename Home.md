# kirei

**kirei** (綺麗, "beautiful, clean") is a whole desktop for **Arch Linux** and
the **niri** compositor, built as one piece. The bar, notifications, control
centre, launcher, lock screen, login screen, file manager, picture and
video viewer, music player, screenshots and screen recording, and the
configuration of everything around them all ship as **one program**, in one
design language.

![the whole desktop, Vapor Sunset, with the control centre open](https://raw.githubusercontent.com/formalemon/kirei/main/docs/desktop.png)

The [README](https://github.com/formalemon/kirei#readme) is the short tour.
This wiki is the long one: what every part does, how to set it up, how to
change it, and how it's built.

## Start here

- [[Installing]]: what you need, what `./install` does, updating, removing
- [[Keybindings]]: every key, in one place
- [[Configuration]]: `config.toml`, the Settings window, and the state directory
- [[Troubleshooting]]: when something doesn't come up

## The look

- [[Design Language]]: ink, hard shadows, the D, the stamp
- [[Themes and Wallpapers]]: the two palettes, what follows a theme, the page turn
- [[The Cat]]: kirei's heart, and everything it does

## The parts

| Part | What it is | Page |
| --- | --- | --- |
| `kirei bar` | the bar: workspace maps, the stage, readings, bell, clock | [[The Bar]] |
| `kirei ctl` | control centre, and the command line for Wi-Fi, sound, theme… | [[Control Centre]] |
| `kirei settings` | every setting, in one window | [[Configuration]] |
| `kirei launch` | applications, files, sums, windows, commands | [[Launcher]] |
| `kirei notify` | notifications and their history | [[Notifications]] |
| `kirei shot` | screenshots and screen recordings | [[Screenshots and Recording]] |
| `kirei files` | file manager, and every app's file chooser | [[Files]] |
| `kirei view` | pictures and videos | [[Viewer, Music and Now Playing]] |
| `kirei listen` | sound files | [[Viewer, Music and Now Playing]] |
| `kirei play` | what's playing, under the clock | [[Viewer, Music and Now Playing]] |
| `kirei clip` | clipboard history | [[Clipboard]] |
| `kirei lock` | lock screen, and locking when left alone | [[Lock, Power and Sleep]] |
| `kirei power` | power menu | [[Lock, Power and Sleep]] |
| `kirei dusk` | night light, and day and night themes | [[Night Light and Keep Awake]] |
| `kirei wall` | wallpaper | [[Themes and Wallpapers]] |
| `kirei splash` | the theme turn | [[Themes and Wallpapers]] |
| `kirei auth` | polkit and Bluetooth prompts | [[Passwords, Polkit and the Keyring]] |
| `kirei keyring` | the Secret Service keyring | [[Passwords, Polkit and the Keyring]] |
| `kirei greet` | login screen, for greetd | [[Boot and Login]] |
| `kirei boot` | boot menu, for the firmware | [[Boot and Login]] |
| `kirei tutor` | learn Vim's motions by catching butterflies | [[Vim Tutor]] |

Around them: niri, bash and its prompt, Alacritty, Neovim, Firefox, GTK and
Qt, the fonts and the cursor. See [[Shell and Apps]].

## Under the hood

- [[Architecture]]: the crates, the one binary, how parts talk to each other
- [[Contributing]]: building, testing, snapshots, the house style, releases
- [Reporting a bug or asking for something](https://github.com/formalemon/kirei/issues/new/choose)
