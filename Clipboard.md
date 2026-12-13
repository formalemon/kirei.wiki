# Clipboard

`kirei-clip`, started at login, keeps a history of what's copied, text and
pictures, for as long as the session lasts. What was copied from a window
since closed **still pastes**.

## Using it

`Mod+Ctrl+V` (or `kirei-clip pick`) opens the history. Type to narrow it
down. `Enter` copies the one chosen, ready to paste, and `Delete` forgets
it. Press the key again to close it.

```sh
kirei-clip list      # newest first, one line each
kirei-clip clear     # forget everything
```

## Privacy

- Kept **in memory only**, in `$XDG_RUNTIME_DIR/kirei-clip` (readable by you
  alone), **never written to the disk**. The last 50 things.
- What a password manager marks as secret is **never read**.
- The history card is **blocked from screen shares**.

## Related

- `kirei-ctl copy "text"` copies from a script and holds it until something
  else is copied.
- `kirei-ctl colour` (`Mod+Shift+X`) picks a colour from the screen and
  copies its hex.
- Screenshots go straight onto the clipboard (see [[Screenshots and Recording]]).
