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
| `Shift`+`Left` / `Right` | skip back or on (5 seconds, unless you set another) |
| `,` / `.` | one frame back or on |
| `[` / `]`, `<` / `>` | slower or faster |
| `Up` / `Down`, wheel | a video's volume |
| `m` | sound on or off |
| `c` | captions on or off (asks for a file the first time) |
| `C` | choose a captions file (`.srt`) |
| `s` | the settings panel |
| `+` / `-`, wheel | zoom a picture |
| `0` / `1` | fit / every pixel |
| `r` / `R` | turn right / left |
| `i` | details |
| `Ctrl+C` | copy it |
| `w` | make it the wallpaper (for the current theme) |
| `Delete` / `Ctrl+Z` | to the trash / put it back |
| `e` | show it in Files |
| `f`, `F11` | full screen |
| `?`, `F1` | the keys |
| `Esc`, `q` | close |

### Settings

The panel has two pages: **Player** (the speed on the controls opens it)
and **Captions** (the **CC** button). With it open:

| | |
| --- | --- |
| `Tab` | the other page |
| `Up` / `Down` | another line |
| `Left` / `Right` | change it |
| `Enter` | press it (Show, Choose, Reset) |
| `Esc`, `s` | close the panel |

**Player** sets the volume, the speed (¼ to 2×, voices keep their pitch),
how far a skip goes (1 to 30 seconds), and whether a video repeats; and
steps a frame at a time. All but the steps are kept for every video, in
`~/.local/state/kirei/viewer.toml`.

**Captions** sets their position, size, colour, background (off to
solid), edge (outline or shadow) and font (sans, serif or mono). On this page, drag
the captions, or press `Shift`+arrows, to move them anywhere on the video.
The look is kept for every video, in `~/.local/state/kirei/captions.toml`;
the file chosen is kept until the viewer closes.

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
