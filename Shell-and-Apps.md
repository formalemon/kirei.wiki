# Shell and Apps

Everything around kirei lives in `config/`, one directory per directory of
`~/.config`, linked into place by `./install`. See
[`config/README.md`](https://github.com/formalemon/kirei/blob/main/config/README.md).

## niri

`config/niri/config.kdl` is only a list of includes:

1. `kirei/first/`: what must come before core (the screens the control
   centre keeps)
2. `core/`: niri on its own, needing nothing else (outputs, input,
   layout, theme, rules, session, binds)
3. the theme's live colours, `~/.local/state/kirei/niri.kdl`
4. `kirei/`: what each part adds (what it starts, its keys, its rules),
   listed by `~/.local/state/kirei/niri-kirei.kdl`

So niri works without kirei, and each part brings its own piece. No title
bars: niri asks apps not to draw them (`prefer-no-csd`).

## bash, and the prompt

Pure bash, nothing to install: `profile` (login shells), `rc`
(interactive), `inputrc` (Tab cycles completions, Ctrl+arrows by word),
`prompt`, `aliases`.

```
~/kirei   main ⇡1 +2 !1 ?3   12s
❯
```

The path (the last three directories of a deep one), then in a git
repository: the branch, commits ahead ⇡ and behind ⇣, staged +, changed !,
untracked ?, stashed ≡, conflicts ✖, and a rebase or merge under way. After
a command that took over two seconds, how long. After one that failed, ✘
and its status, and the ❯ turns red. Over SSH it starts with user@host;
in a Python virtualenv, or with background jobs, it says so.

Every colour is one of the terminal's sixteen, so it follows the theme.
Outside a repository it runs nothing; inside one, a single `git status`.

## Alacritty

Padding, a blinking bar cursor, and `[appearance] terminal_opacity`'s hint
of the wallpaper (a touch more in the light theme, so as much shows).
Colours come from the theme, live.

## Neovim

One module per concern, plugins through `vim.pack`, pinned in
`nvim-pack-lock.json`: the theme (Rosé Pine roles, from kirei), a
statusline of its own, tree-sitter, mini.pick, mini.diff, nvim-tree, LSP
with built-in completion (each server only when its program is
installed), key hints when you pause (mini.clue), and a start screen with
an ensō and your recent projects. Running Neovims follow a theme switch.

## Firefox

`userChrome.css` and `userContent.css` dress the interface and kirei's
own pages, and `user.js` lets it be styled. Dark and light switch as it
runs. Add your own rules below the imports.

## GTK and Qt

GTK 3 follows through kirei's own GTK themes, reloaded live. GTK 4
through an import of kirei's colours. Qt through qt6ct (palette, fonts,
and portal dialogs). Flatpak apps get the same, if Flatpak is installed.

## Fonts

fontconfig is told the fonts kirei uses, then Adwaita for what they lack,
then Noto Color Emoji. The glyphs come from Symbols Nerd Font.
