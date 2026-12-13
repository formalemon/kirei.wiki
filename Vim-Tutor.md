# Vim Tutor

`kirei-tutor`: learn Vim's motions **by catching butterflies**.

Each lesson teaches a few motions and puts butterflies in a little editor
for you to land on, **in as few keys as you can**. Every motion moves as it
does in Neovim, with your settings. The fewest keys to each butterfly is
worked out, and shown once it's caught. The cat sits on top of the editor
and keeps up with your cursor (see [[The Cat]]).

## Lessons

```sh
kirei-tutor            # where you left off
kirei-tutor 3          # by number, 1 to 11
kirei-tutor words      # or by name
```

| # | Name |
| --- | --- |
| 1 | `hjkl` |
| 2 | `counts` |
| 3 | `words` |
| 4 | `big-words` |
| 5 | `line` |
| 6 | `find` |
| 7 | `far` |
| 8 | `paragraphs` |
| 9 | `brackets` |
| 10 | `search` |
| 11 | `everything` |

## In the window

- the motions move the cursor; land on the butterfly to catch it
- `Tab` shows a way there
- `Ctrl+N` / `Ctrl+P` go between lessons
- `:q` quits

Each lesson earns stars for how close you came to the fewest keys. The
stars, and the lesson you were on, are kept in
`~/.local/state/kirei/tutor.toml`.
