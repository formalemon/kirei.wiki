# Lock, Power and Sleep

## The lock screen: `kirei-lock`

`Super+Alt+L`, the power menu, the launcher ("lock"), or by itself. It
uses the compositor's own lock (`ext-session-lock`): from the moment it's
granted, niri shows nothing but the lock, and if the lock ever crashed the
screen would stay locked.

A quiet clock and date over the theme's wallpaper, **quietened, never
blurred**, and a password field. Type your password and press `Enter`.
`Esc` or `Ctrl+u` clears the field. After three wrong attempts each
further one costs a wait, up to 30 seconds. The cat takes the desktop away
as it locks (see [[The Cat]]).

While locked:

- the screens power off after `screen_off_after` seconds alone, and any
  input brings them back
- the machine can suspend after `suspend_after` seconds
- the machine is held in its **low-power profile** (`power_saver`), and
  the previous one put back on unlock. This needs the udev rule in
  `config/system/udev/`.

### Locking by itself

`kirei-lock watch` runs with the session and locks:

- after `idle_after` seconds without a key or the pointer. Time that a
  film, a call, or keep-awake holds the screen awake doesn't count.
- just before the machine sleeps (`before_sleep`), so it never wakes
  unlocked

```toml
[lock]
clock = "%H:%M"
date = "%A, %-d %B"       # "" for none
wallpaper = true          # false: the theme's base colour
screen_off_after = 30     # 0 leaves them on
suspend_after = 0         # 0 never
power_saver = true
idle_after = 300          # for watch; 0 never
before_sleep = true
```

The times, and `before_sleep`, can also be set in the control centre's
Settings page and in the Settings window. Those choices win over the file.

## The power menu: `kirei-power`

`Mod+Shift+E`: a short row of choices. Each has a key, a letter of its own
name marked in it:

| Key | |
| --- | --- |
| `l` | lock |
| `p` | sleep |
| `o` | log out (leave niri) |
| `r` | restart |
| `s` | shut down |

`Left`/`Right`, `Tab`, `j`/`k` move. `Enter` chooses, `Esc` takes back a
question, then closes. Logging out, restarting and shutting down **ask for
a second press**. Running `kirei-power` while it's open closes it.

```sh
kirei-power lock | suspend | logout | restart | shutdown    # at once, no questions
```

```toml
[power]
actions = ["lock", "suspend", "logout", "restart", "shutdown"]
confirm = true
lock_command = ["kirei-lock"]
```

## Battery

The bar shows the level. To spare the battery, charging can stop at 80 %
on laptops whose firmware offers a charge limit:
`config/system/udev/80-kirei-battery-limit.rules` (step 8 of
`config/system/README.md`). The bar then shows it as held, not charging. Notifications warn at 10 % and again at 5 % with
*Sleep now*, and take the warnings back when power comes.
`kirei-ctl power` shows the battery, profile, temperature, fans and
brightness.
