# Boot and Login

From the power button to the desktop, as one picture. All of it is
**optional**, and all of it needs root, so `./install` never does it.
[`config/system/README.md`](https://github.com/formalemon/kirei/blob/main/config/system/README.md)
has every step, each with how to undo it, and `config/system/check` says
what's still to do (it only looks).

The steps, in order:

1. **Firmware**: a shorter logo (Fast Boot).
2. **A boot menu**: kirei-boot.
3. **A small initramfs**: only the graphics driver the panel needs.
4. **A quiet boot**: no text, and the first console kept graphical.
5. **A boot splash** (Plymouth): the login screen's terraces while Linux starts.
6. **A login screen**: greetd and kirei-greet, straight into niri.
7. Optional: **the consoles in kirei's colours**, following the theme.
8. Optional: **three rules**: power profiles and the battery's 80 % charge limit (udev), and internal disks (polkit).

## `kirei-boot`: the boot menu

A boot menu for the firmware itself (UEFI): **Arch or Windows under a voxel
pagoda** on an island in the sky at dusk, the camera circling it. Nothing
starts until you press `Enter`. Choosing Arch, it shows the terraces the
login screen starts from, so the way from the menu to the password is one
picture.

It starts Arch as systemd-boot's entry says (`/loader/entries`), so kernel
options are changed there, for both. systemd-boot stays installed
underneath: `Esc`, or anything going wrong, hands over to it.

```sh
cargo build --release -p kirei-boot --target x86_64-unknown-uefi
kirei-boot install     # says how to put it in place
kirei-boot remove      # says how to take it away
```

The pictures are computed in voxels by `kirei-scene`, in the theme's
colours, the same every time they're built.

## `kirei-greet`: the login screen

A greeter for **greetd**: the terraces, quietened, your name, and a
password field, then niri. greetd owns everything that matters for
security (the console, PAM, starting the session as the right user).

```sh
kirei-greet preview    # try it here: the password is "kirei", Esc leaves
kirei-greet enable     # write its files, and print the lines root has to run
kirei-greet disable    # how to go back to the console login
```

`Tab` or the arrow keys choose another user. `Esc` clears the field.

It runs before anyone has logged in, so its settings live in `/etc`:

```toml
# /etc/kirei/greet.toml
default_user = ""                 # who is offered first; "" the first
command = "niri-session"          # started by the user's login shell
```

Its look follows `/etc/kirei/config.toml` if there is one.

Run `kirei-greet enable` again after rebuilding kirei.

**If it doesn't come up:** Ctrl+Alt+F2 for a text login, then
`journalctl -b -1 -t kirei-greet`, or `sudo systemctl disable greetd &&
systemctl reboot` for the console login.
