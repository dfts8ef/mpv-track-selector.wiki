If there are multiple tracks matching, precedence decides which is selected.

Precedence can be configured within `track-selector.conf`

Subtitle precedence is used for secondary subtitles as well.

| Precedence | Audio | Subtitle | How Chosen |
|---|---|---|---|
| codec | Yes | Yes | Ordered list (earliest preferred) |
| channels | Yes | No | Ordered list (earliest preferred) |
| title | Yes | Yes | Ordered list (earliest preferred) |
| lang | Yes | Yes | Ordered list (earliest preferred) |
| default | Yes | Yes | Has default flag |
| original | Yes | Yes | Has original flag |
| commentary | Yes | Yes | Has commentary flag |
| bitrate | Yes | Yes | Highest value |
| id | Yes | Yes | Lowest value |

### Basic Example
    Playing: ./Example.mkv
    ● Video  --vid=1              (h264 640x306 20 fps) [default]
    ● Audio  --aid=1  --alang=de  'German' (mp3 1ch 48000 Hz) [default]
    ● Subs   --sid=1  --slang=en  'English' (ass) [default]
    ○ Subs   --sid=2  --slang=en  'English' (subrip)
If we wanted to select an English subtitle track, this file would return multiple matches.

    subtitle_precedence=codec
    subtitle_codec_order=ass,subrip,mov_text,webvtt,hdmv_pgs_subtitle,dvd_subtitle
Using precedence `codec` we can filter the matches to 1. In this case: `sid=1` since `ass` is earlier than `subrip` in the order.

If we instead had subtitle precedence configured to:

    subtitle_precedence=title
    subtitle_title_order=english,full,dialog
This would still return multiple matches since both are titled `English`. If there are still multiple after precedence then the first matching track is selected. However, you can configure multiple precedence for greater control:

    subtitle_precedence=title,codec
    subtitle_title_order=english,full,dialog
    subtitle_codec_order=ass,subrip,mov_text,webvtt,hdmv_pgs_subtitle,dvd_subtitle
This filters tracks down to `sid=1`

## Examples

### Prefer Surround Sound Audio
    audio_precedence=channels
    audio_channels_order=8,7,6,5,4,3,2,1

### Prefer Stereo Audio
    audio_precedence=channels
    audio_channels_order=2,8,7,6,5,4,3,1

### Prefer Lossless Audio
    audio_precedence=codec
    audio_codec_order=pcm,dts-hd,truehd,flac,dts,opus,eac3,ac3,aac,vorbis,mp3,mp2

### Prefer Original Audio over Dub
    audio_precedence=title
    audio_original_order=yes

### Prefer Substation Alpha (ASS/SSA) Subtitles
    subtitle_precedence=codec
    subtitle_codec_order=ass,subrip,mov_text,webvtt,hdmv_pgs_subtitle,dvd_subtitle

### Prefer Retail Subtitles
    subtitle_precedence=codec
    subtitle_codec_order=hdmv_pgs_subtitle,dvd_subtitle,ass,subrip,mov_text,webvtt

### Prefer certain Sub-Groups
    subtitle_precedence=title
    subtitle_title_order=mtbb,commie

### Prefer Subtitles with Honorifics
    subtitle_precedence=title
    subtitle_title_order=honorific