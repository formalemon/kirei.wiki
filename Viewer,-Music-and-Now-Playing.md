# Viewer, Music and Now Playing

## The viewer: `kirei-view`

Pictures and videos lie as **prints on a dotted cutting mat**, with the
rest of the folder as a contact sheet below. Each picture drops onto the
mat as you step to it.

![the viewer](https://raw.githubusercontent.com/formalemon/kirei/main/docs/viewer.png)

```sh
kirei-view [PICTURE | VIDEO | FOLDER]
kirei-view enable     # open pictures and videos (that you haven't given to something else)
kirei-view disable
```

PNG, JPEG, WebP and GIF (its first frame). A photo is turned the way the
camera was held. MP4, WebM, Matroska, QuickTime, AVI and Ogg videos play
through ffmpeg.

| | |
| --- | --- |
| `Right` / `Left`, two fingers sideways | next / previous |
| `Home` / `End` | first / last |
| `Space`, `k` | play or pause a video |
| `Shift`+arrows | back or on 5 seconds |
| `m` | sound on or off |
| `+` / `-`, wheel | zoom |
| `0` / `1` | fit / every pixel |
| `r` / `R` | turn right / left |
| `i` | details |
| `Ctrl+C` | copy it |
| `w` | make it the wallpaper (for the current theme) |
| `Delete` / `Ctrl+Z` | to the trash / put it back |
| `e` | show it in Files |
| `f`, `F11` | full screen |
| `?` | the keys |
| `Esc`, `q` | close |

## Music: `kirei-listen`

Plays a sound file, then the rest of its folder: the cover large, a wavy
timeline, the tracks below. MP3, FLAC, Ogg, Opus, AAC, WAV and the rest,
through ffmpeg, heard through PipeWire. To the desktop it's a player like
any other: the bar's sea and the media keys reach it. Opening another file
hands it to the copy that's already playing.

```sh
kirei-listen [FILE | FOLDER]
kirei-listen enable | disable    # what opens sound files
```

| | |
| --- | --- |
| `Space`, `k` | play or pause |
| `n` / `p`, `Down` / `Up` | next / previous |
| `Left` / `Right`, `h` / `l` | back / on 5 seconds |
| `Home` / `End` | first / last |
| `m` | sound on or off |
| `e` | show it in Files |
| two fingers sideways on the cover | next / previous |
| `Esc`, `q` | close |

## Now playing: `kirei-play`

A card under the bar's clock for **any media player** on the session bus
(MPRIS): a YouTube tab, Spotify, mpv, kirei-listen. The cover, the title
and who it's by, a timeline that waves while it plays, and the buttons.

- `Mod+P` opens or closes it. Resting the pointer on the bar's sea shows
  it too.
- In the card: `Space` play/pause, `h`/`l` or arrows move 5 s, `n`/`p`
  next and previous, `Tab` / `Shift+Tab` the next or previous player
  (or two fingers sideways), `Esc`/`q` close.
- **The media keys** go through it, to whichever player is playing, or
  the last one paused:

```sh
kirei-play play-pause | next | previous | status
```

`[bar] now_playing = false` turns off the bar's sea and the card under it.
