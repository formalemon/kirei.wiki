# Notifications

`kirei-notify` is the desktop's notification daemon
(`org.freedesktop.Notifications`), started at login.

## Toasts

Toasts are D-shaped stickers that land from the top left, stack in the
top-right corner, glide up as others leave, and peel off to the right.

- **Click** a toast to open what it's about (when the sender offers that)
  and dismiss it.
- **Click a button** to choose that action.
- **Right-click** to dismiss without doing anything.
- A toast stays while the pointer is on it.

### kirei's own buttons

- A **one-time code** in a message ("Your code is 482 913") gets a button
  that copies it.
- A **screenshot** gets *Open* and *Show in Files*; a recording too, with
  its first frame as the picture.
- With a battery, it warns at **10 %** and again at **5 %** (with *Sleep
  now*), and takes the warnings back when power comes.

## The history

`Mod+N`, a click on the bar's bell, or `kirei-notify history [toggle |
open | close]`. The last 50 notifications, newest first, five at a time:
scroll for the rest. Click a row to remove it. Esc, another `history`, or
moving the pointer away closes it.

## Do not disturb

Notifications go quietly to the history (the bell counts them) instead of
showing. Critical ones still show.

```sh
kirei-ctl dnd on | off | toggle
kirei-ctl dnd 1h                   # for a while
```

Also in the control centre, the launcher, and Settings.

## Privacy

Toasts and the history are blocked from screen shares by a niri layer
rule.

## Configuration

```toml
[notify]
width = 360
timeout_ms = 5000        # for notifications that don't set their own
max_visible = 5          # more wait in a queue
gap = 10
history_rows = 5
history_size = 50
history_keep = true      # kept in ~/.local/state/kirei/notify/history.toml
do_not_disturb = false
do_not_disturb_until = 0 # seconds since 1970; the control centre sets it
```
