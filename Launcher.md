# Launcher

`Mod+Space` (or `kirei-launch`). A bare search field under the bar.
Nothing is listed until you type: applications from the first letter,
files from the second. Running it again while it's open closes it.

## What it finds

- **Applications**, and their actions ("New Private Window"). A running
  application is gone to rather than opened again (`Shift+Enter` for a new
  window). A terminal always opens a new one.
- **Files**, under `file_roots`, respecting `.gitignore`, and leaving out
  build output and caches.
- **Inside files**: start with a quote. `"green tea` finds the words
  (case-insensitive unless you use capitals); `"/te+a/` is a regular
  expression. `.git` is always left out.
- **Sums**: `12*7.5`, `sqrt(2)`, `80*15%`. Enter copies the answer. The
  calculator key opens the launcher ready for one.
- **Windows**, by their title.
- **The desktop's own commands**: lock, sleep, a theme, Wi-Fi off, Do not
  disturb, keep awake, Screenshot, Record the screen…
- **Control centre pages**: Settings, Wi-Fi, Sound, Displays.

Logging out, restarting and shutting down need most of their name typed,
so they're never hit by accident.

## Keys

| Key | |
| --- | --- |
| type | search |
| `Enter` | launch, open, or go to |
| `Shift+Enter` | a new window, even if the app is running |
| `Ctrl+Enter` | open the file's folder |
| `Up` / `Ctrl+p`, `Down` / `Ctrl+n` | previous / next |
| `Ctrl+v` | paste |
| `Ctrl+c` | copy a path, or a sum's answer |
| `Ctrl+u` / `Ctrl+w` | clear / delete a word |
| `Esc`, click outside | close |

## Configuration

```toml
[launch]
width = 560
max_results = 8
files = true
file_roots = ["~", "~/.config"]   # a hidden directory named here is searched
hidden = false
gitignore = true
default_ignores = true            # node_modules, __pycache__, target beside Cargo.toml…
ignore = ["*.iso", "Music/incoming", "~/VMs", "!target"]
```

In `ignore`, a name or glob matches at any depth, a relative path matches
the end of a path, a path starting with `/` or `~` matches exactly that,
and a leading `!` keeps what would otherwise be left out.

## From the command line

```sh
kirei-launch --list               # every launchable application
kirei-launch --find "query"       # the files that match, with timings
kirei-launch --query "="          # open with text already typed
```
