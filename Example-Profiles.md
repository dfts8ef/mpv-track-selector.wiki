Order of profiles matter

The first matching profile is selected but can be changed via the profile menu or switching audio track (assuming there are other matching profiles). If changed the new profile will be maintained on next/previous files for this session. If you want to keep this between sessions toggle the exception with `e` (default keybind - change in track-selector.conf)

The more options included, the more precise the matching

### Video Only
    {
        "description": "Video Only"
    },

### Audio Only
    {
        "description": "Audio Only",
        "audio_lang": ["en"]
    },
Need at least one `audio_` option and none of `subtitle_` or `secondary_subtitle_` options. Same applies for `Subtitle Only` and `Secondary Subtitle Only`, changing the option respectively

### Subtitles & Secondary Subtitles
    {
        "description": "Subtitles & Secondary Subtitles",
        "audio_lang": ["eng"],
        "subtitle_lang": ["de"],
        "secondary_subtitle_lang": ["fr"]
    },

### Anime Sub over Dub
    {
        "description": "Anime Subtitled",
        "audio_lang": ["jpn"],
        "audio_title": ["!commentary?"],
        "audio_visual-impaired": "no",
        "subtitle_lang": ["eng"],
        "subtitle_title": ["english?", "full?", "dialog?", "!sign?", ""],
        "subtitle_forced": "no",
        "subtitle_hearing-impaired": "no"
    },
    {
        "description": "Anime Dubbed",
        "audio_lang": ["eng"],
        "audio_title": ["!commentary?"],
        "audio_visual-impaired": "no",
        "subtitle_lang": ["eng"],
        "subtitle_title": ["sign?", "song?"],
        "subtitle_hearing-impaired": "no"
    },
The order of profiles matter. If you prefer sub, have the sub profile above the dub profile.

### No Linguistic Content
    {
        "description": "No Linguistic Content",
        "audio_lang": ["zxx"]
    },

### External Subtitles
    {
        "description": "External Subtitle",
        "audio_lang": ["!eng", "!und", "!zxx"],
        "audio_title": ["!commentary?"],
        "audio_visual-impaired": "no",
        "subtitle_lang": ["eng", "und"],
        "subtitle_external": "yes"
    },

### Forced Subtitles
    {
        "description": "Forced Subtitles",
        "audio_lang": ["eng"],
        "audio_title": ["!commentary?"],
        "audio_visual-impaired": "no",
        "subtitle_lang": ["eng"],
        "subtitle_forced": "yes",
        "subtitle_hearing-impaired": "no"
    },
Within `track-selctor.conf` you choose whether to check the track title for `forced` as well as the flag. This is enabled by default - as is hearing-impaired and visual-impaired.

### Hearing-Impaired Subtitles
    {
        "description": "Hearing Impaired",
        "audio_lang": ["!all_languages"]
        "subtitle_lang": ["eng"],
        "subtitle_hearing-impaired": "yes"
    },
`"audio_lang": ["!all_languages"]` is a trick to match every language (! means not, and then you need a string that wont be used as a language code)

### Visual-Impaired Audio
    {
        "description": "External Subtitle in Foreign Media",
        "audio_lang": ["eng"],
        "audio_visual-impaired": "yes",
    },

### Language Code not in track-selector-languages.json
    {
        "description": "Language Code not in map",
        "audio_lang": ["fil", "fil-PH"]
    },
If your language is not in `track-selector-languages.json`, you can put the code and its variations for matching

### Only subtitles you can style in mpv.conf?
    {
        "description": "Editable Subtitles",
        "audio_lang": ["!eng"],
        "audio_title": ["!commentary?"],
        "audio_visual-impaired": "no",
        "subtitle_lang": ["eng"],
        "subtitle_codec": ["!hdmv_pgs_subtitle", "!dvd_subtitle"]
    },
This profile will never select PGS or VobSub. If you want to prefer `ASS` or `Text-Based` over other `Image-Based` subtitles, remove `"subtitle_codec": ["!hdmv_pgs_subtitle", "!dvd_subtitle"]` and have `codec` as the first precedence order in `track-selector.conf`: `subtitle_precedence=codec` and `subtitle_codec_order=ass,subrip,mov_text,webvtt,hdmv_pgs_subtitle,dvd_subtitle`. This is the default setting.