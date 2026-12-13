# Night Light and Keep Awake

## Night light: `kirei-dusk`

Started at login. The screens **warm from sunset to sunrise**, fading over
half an hour centred on each. The sun is reckoned for the place of your
timezone (from `zone1970.tab`), so it works with no location set.

- **The control centre**: tap the brightness row. The sun turns to a moon,
  the level goes ember, and a moon sits on the bar while it's on.
- **The command line**:

```sh
kirei-dusk status    # warm or not, and today's sunrise and sunset
kirei-dusk on | off  # until told otherwise
kirei-dusk toggle    # the other way until the next sunset or sunrise
kirei-dusk sun       # follow the sun again
```

### Day and night themes

kirei-dusk can switch themes with the sun as well: Strawberry Milk by day
and Vapor Sunset by night, say. Set both or neither. A theme chosen by hand
is left alone until the next sunrise or sunset.

```toml
[dusk]
warmth = 3500        # kelvin at night; 6500 changes nothing
follow_sun = true    # false: only on and off by hand
fade = 30            # minutes, centred on sunset and sunrise
# latitude = 0.0     # where the sun is reckoned for, if not
# longitude = 0.0    # the timezone's city
day_theme = "strawberry-milk"
night_theme = "vapor-sunset"
```

## Keep awake

Holds off locking and sleeping when you're watching, reading or
presenting, and **wakes the cat** on the bar (see [[The Cat]]).

```sh
kirei-ctl awake                  # on or off, and until when
kirei-ctl awake on | off | toggle
kirei-ctl awake 1h30m            # for a while: the cat grows sleepy near the end
```

Or `Mod+Shift+A`, the control centre, or the launcher ("keep awake").
