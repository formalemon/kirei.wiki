# Passwords, Polkit and the Keyring

## `kirei-auth`: asking for your password

Started at login. It's **polkit's authentication agent** (mounting internal
disks, changing system settings, `pkexec`) and **BlueZ's pairing agent**
(devices that want a code).

Each question is a card under the bar's clock. `Enter` answers yes, `Esc`
no. **Typed passwords go only to polkit's own helper.** The card is blocked
from screen shares.

```sh
kirei-auth try password | confirm | pin | passkey | show | authorize | service
```

`try` shows a card as it would look, and checks nothing.

### Two permissions worth granting

`config/system/` has two permission rules for the `wheel` group (and a
third, the battery's charge limit: see [[Lock, Power and Sleep]]), installed by hand as
root (step 8 of `config/system/README.md`). `config/system/check` says
whether each is in place.

- `udev/90-kirei-power-profile.rules` (a **udev** rule): lets the group
  write the platform profile, so the control centre, `kirei-ctl profile`
  and the lock screen's low-power hold switch it without root
- `polkit/50-kirei-udisks.rules` (a **polkit** rule): mounting internal
  disks (a second drive, a Windows partition) without a password. Only
  mounting: formatting and partitioning still need root.

## `kirei-keyring`: the session's keyring

Programs keep passwords and tokens here through the **Secret Service**: gh,
git (`credential.helper = libsecret`), VS Code, Chromium, Files' GitHub and
GitLab tokens, and anything built on libsecret.

- **Sealed on disk** (`~/.local/share/kirei/keyring.toml`, yours alone) to
  this machine and your account, with systemd's credentials and the
  **TPM**.
- **Opened** when your login password, checked against the system's own
  record, says it's you. The password is **never kept or used to seal**,
  so resetting it (as root, say) changes nothing.
- The session bus starts it when a program first asks for a secret. Its
  unlock card is blocked from screen shares.

```sh
kirei-keyring enable      # be the session's keyring (install does this)
kirei-keyring disable
kirei-keyring status      # set up, running, unlocked?
kirei-keyring lock
kirei-keyring try create | unlock | lost
```
