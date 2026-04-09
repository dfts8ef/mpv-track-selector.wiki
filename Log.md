An explanation of the additional output from enabling the log option in track-selector.conf.

The output also includes MPV's track-list but was excluded in this explanation.

The profiles used in the example: [here](https://github.com/dfts8ef/mpv-track-selector/blob/main/track-selector-profiles.json)

### Example File
     ● Video  --vid=1              (hevc 1920x1080 23.976 fps) [default]
     ● Audio  --aid=1  --alang=ja  'Japanese' (opus 2ch 48000 Hz) [default]
     ○ Audio  --aid=2  --alang=en  'English' (opus 2ch 48000 Hz)
     ● Subs   --sid=1  --slang=en  'English (Full)' (ass) [default]
     ○ Subs   --sid=2  --slang=en  'English (Signs/Songs)' (ass)

### Example Output
    [track_selector] Anime Subtitled
    [track_selector] {"track" = {"lang" = "ja"}, "id" = 1, "type" = "audio", "match" = true, "preference" = {"lang" = {"jpn"}}}
    [track_selector] {"track" = {"lang" = "en"}, "id" = 2, "type" = "audio", "match" = false, "preference" = {"lang" = {"jpn"}}}
    [track_selector] {"track" = {"lang" = "en"}, "id" = 1, "type" = "sub", "match" = true, "preference" = {"lang" = {"eng"}}}
    [track_selector] {"track" = {"lang" = "en"}, "id" = 2, "type" = "sub", "match" = true, "preference" = {"lang" = {"eng"}}}
    [track_selector] {"track" = {"title" = "Japanese"}, "id" = 1, "type" = "audio", "match" = true, "preference" = {"title" = {"!commentary?"}}}
    [track_selector] {"track" = {"title" = "English"}, "id" = 2, "type" = "audio", "match" = true, "preference" = {"title" = {"!commentary?"}}}
    [track_selector] {"track" = {"title" = "English (Full)"}, "id" = 1, "type" = "sub", "match" = true, "preference" = {"title" = {"english?", "full?", "dialog?", "!sign?", ""}}}
    [track_selector] {"track" = {"title" = "English (Signs/Songs)"}, "id" = 2, "type" = "sub", "match" = false, "preference" = {"title" = {"english?", "full?", "dialog?", "!sign?", ""}}}
    [track_selector] {"track" = {"title" = "English (Full)", "forced" = false}, "id" = 1, "type" = "sub", "match" = true, "preference" = {"forced" = "no"}}
    [track_selector] {"track" = {"title" = "English (Signs/Songs)", "forced" = false}, "id" = 2, "type" = "sub", "match" = false, "preference" = {"forced" = "no"}}
    [track_selector] {"track" = {"title" = "English (Full)", "hearing-impaired" = false}, "id" = 1, "type" = "sub", "match" = true, "preference" = {"hearing-impaired" = "no"}}
    [track_selector] {"track" = {"title" = "English (Signs/Songs)", "hearing-impaired" = false}, "id" = 2, "type" = "sub", "match" = true, "preference" = {"hearing-impaired" = "no"}}
    [track_selector] {"track" = {"title" = "Japanese", "visual-impaired" = false}, "id" = 1, "type" = "audio", "match" = true, "preference" = {"visual-impaired" = "no"}}
    [track_selector] {"track" = {"title" = "English", "visual-impaired" = false}, "id" = 2, "type" = "audio", "match" = true, "preference" = {"visual-impaired" = "no"}}
    [track_selector] No secondary subtitle option
    [track_selector] Audio: {{1, 0}, {1, 2}, {}, {}, {}, {1, 1, 2, 2}, {}, {}}
    [track_selector] Subtitle: {{1, 2}, {1, 0}, {}, {1, 1, 2, 0}, {1, 1, 2, 2}, {}, {}, {}}
    [track_selector] Secondary Subtitle: {{}, {}, {}, {}, {}, {}, {}, {}}
    [track_selector] Matched audio ID: 1
    [track_selector] Matched subtitle ID: 1
    [track_selector] Matched secondary subtitle ID: 0
    [track_selector] Results:
    [track_selector] {{"Anime Subtitled", {1, 1, 0}}, {"Anime Dubbed", {2, 2, 0}}, {"Foreign Dialog in English Media (Forced)", {2, 2, 0}}, {"Foreign Dialog in Foreign Media", {1, 1, 0}}, {"Foreign Dialog and Text in Foreign Media (Forced)", {1, 2, 0}}, {"English Media", {2, 0, 0}}}
    [track_selector] Applying profile: Anime Subtitled

### Explanation
     {"track" = {"lang" = "ja"}, "id" = 1, "type" = "audio", "match" = true, "preference" = {"lang" = {"jpn"}}}
This shows audio track 1 has the language `ja` and this profiles audio language preference is `jpn`, which is a match (Because the script can convert language codes).

    {"track" = {"title" = "Japanese"}, "id" = 1, "type" = "audio", "match" = true, "preference" = {"title" = {"!commentary?"}}}
This shows audio track 1's title and checking if it does not contain `commentary`, which is does not, so a match.

    {"track" = {"lang" = "en"}, "id" = 1, "type" = "sub", "match" = true, "preference" = {"lang" = {"eng"}}}
    {"track" = {"lang" = "en"}, "id" = 2, "type" = "sub", "match" = true, "preference" = {"lang" = {"eng"}}}
This shows both subtitle tracks 1 & 2 are `en` and this profiles subtitle language preference is `eng`, which is a match.

    {"track" = {"title" = "English (Full)"}, "id" = 1, "type" = "sub", "match" = true, "preference" = {"title" = {"english?", "full?", "dialog?", "!sign?", ""}}}
    {"track" = {"title" = "English (Signs/Songs)"}, "id" = 2, "type" = "sub", "match" = false, "preference" = {"title" = {"english?", "full?", "dialog?", "!sign?", ""}}}
This profile wants to match subtitle titles that are empty or containing either: english, full, dialog and not containing: sign
Only subtitle track 1 matches that criteria.

    {"track" = {"title" = "English (Signs/Songs)", "hearing-impaired" = false}, "id" = 2, "type" = "sub", "match" = true, "preference" = {"hearing-impaired" = "no"}}
This shows we are checking subtitle track 2 if the visual-impaired flag is false and if the title does not contain: "sdh", "[cc]", "(cc)". Which it does not, so match.

    Audio: {{1, 0}, {1, 2}, {}, {}, {}, {1, 1, 2, 2}, {}, {}}
    Subtitle: {{1, 2}, {1, 0}, {}, {1, 1, 2, 0}, {1, 1, 2, 2}, {}, {}, {}}
    Secondary Subtitle: {{}, {}, {}, {}, {}, {}, {}, {}}
Each nested table represents a track property: {{lang}, {title}, {default} etc.

Each value within nested table is a track ID that matched the property or 0 meaning no match

If options *_title_check is enabled then an extra value will appear for each property: flag & title. See the tables containing 4 values. If the options was disabled, there would be 2 values.

    Matched audio ID: 1
    Matched subtitle ID: 1
    Matched secondary subtitle ID: 0
There must be a common value within the nested tables.

1 is present in all the audio matches

1 is present in all the subtitle matches

There was no secondary subtitle option in the profile so there were no matches. 0 is returned because MPV use 0 for disabling track.

    Results:
    {{"Anime Subtitled", {1, 1, 0}}, {"Anime Dubbed", {2, 2, 0}}, {"Foreign Dialog in English Media (Forced)", {2, 2, 0}}, {"Foreign Dialog in Foreign Media", {1, 1, 0}}, {"Foreign Dialog and Text in Foreign Media (Forced)", {1, 2, 0}}, {"English Media", {2, 0, 0}}}
    Applying profile: Anime Subtitled
6 Profiles matched this file but the first is chosen.
