# Configuration reference

Muxcraft reads TOML. Unknown fields in structured tables are errors. Strings are single-quoted by convention; double-quoted strings are useful when TOML escapes are needed. Numeric episode keys may be bare (`01`) in `[episodes]`, `[chapters]`, and episode correction tables; TOML exposes them as string keys, preserving leading zeroes. IDs used as values remain strings (`episodes = ['01']`). Quote dotted keys in `[mux]` and keys containing spaces.

Relative paths are resolved from the main configuration file's directory, including paths in episode overlay files. `{config_dir}`, `{show}`, `{ep}`, and `{episodes}` expand to the config directory, project show, current episode ID, and episode source. In a multipart episode, `{episodes}` is the joined work file. Variables may reference other variables; unknown, circular, and reserved variable names are errors.

Templates that pass `--mode plan --no-check` are in [configs](configs/): [simple batch](configs/simple-batch.toml), [joined clips](configs/joined-parts.toml), [joined BDMV](configs/joined-bdmv.toml), [chapter cut](configs/chapter-cut.toml), and [per-episode overlay](configs/per-episode-overlay.toml). Replace their placeholder media paths before using `--mode check` or running a mux.

## Root tables

| Table/key | Type | Default | Meaning and constraints |
| --- | --- | --- | --- |
| `[project].show` | string | required | Show name; available as `{show}`. |
| `[project].out-dir` | path string | required | Output directory, relative to config directory when not absolute. |
| `[project].work-dir` | path string | required | Work directory; one subdirectory per episode ID. |
| `[project].output` | string | `'{show}.{ep}.mkv'` | Output filename template. Must resolve to a file basename with no directories. MKVToolNix writes the given name verbatim; extend the name with the wanted extension, such as `.mkv`. |
| `[project].title` | string | empty | Container title template. |
| `[project].fps` | string | `'24000/1001'` | Positive rational CFR rate accepted by the FPS parser. |
| `[project].clean-work` | boolean | `false` | Remove an episode work directory after successful output. |
| `[project].continue-on-error` | boolean | `false` | Continue after an episode execution failure; batch still exits with an error. |
| `[tools].ffmpeg` | string | `'ffmpeg'` | FFmpeg executable. |
| `[tools].ffprobe` | string | `'ffprobe'` | ffprobe executable. |
| `[tools].flac` | string | `'flac'` | FLAC encoder executable. |
| `[tools].mkvmerge` | string | `'mkvmerge'` | MKVToolNix muxer executable. |
| `[env]` | string or table | empty | String values are global variables. `{ from = 'ep', offset = N, pad = N }` derives a padded numeric episode value; `from` must be `ep`, pad 1–10, and each result positive. A table value groups a string value to episode IDs, such as `ID.'TOHO TBR34046D' = ['01', '02']`. Reserved names: `config_dir`, `show`, `ep`, `episodes`, `source`. |
| `[episodes]` | string, string array, or table | required | Ordered episode map. IDs contain ASCII letters/digits, `-`, `_`; IDs must be unique. A string is one source; an array is ordered clips to join. A table requires `source`, `start-chapter`, and optional `end-chapter` to cut an M2TS at one-based chapter boundaries; end is exclusive. A `.toml` string names an episode overlay file. At least one episode is required. |
| `[chapters]` | string or string array | automatic for joined BDMV clips | Per-episode chapters: file path (`.txt`/`.xml`), names array (BDMV playlist times), or `'frame:name'` strings. The text before the first colon is the frame; it must be a nonnegative integer. A name may contain colons and must not be empty. A list holds one form only: all `'frame:name'` entries or all plain names. Referenced episode IDs must exist. Use either configured chapters or `chapters = true` on a video track, not both. |
| `mux-args` | string array | empty | Additional global mkvmerge arguments, each as one argument. |

`[tools]` values may be executable names found on `PATH` or explicit executable paths.

For an ordered list of `.m2ts` files in one `BDMV/STREAM` directory, Muxcraft searches its sibling `PLAYLIST` directory for an MPLS file with exactly the same clip order. If found, it converts chapter marks from each PlayItem to the joined timeline and adds them automatically. A mark near the playlist end is omitted. If no playlist matches, the joined video has no automatic chapters and the CLI warns. If matching playlists disagree on chapter times, configure `[chapters]` explicitly. A `[chapters]` entry overrides automatic chapter discovery; a string array supplies names for the discovered marks. `chapters = true` on a video track retains embedded chapters instead of triggering MPLS discovery.

## Track sources and mux metadata

Every video and audio source has an ID formed from the table suffix, such as `VideoTrack.01` or `AudioTrack.02`. Every configured track must have one matching `[mux]` entry; quote dotted IDs there. Track IDs across video, audio, subtitles, and PGS must be unique. Track source paths must be nonempty. `only` and `except` remain available for video, audio, and PGS tracks; subtitle differences use episode overlays.

| Track field | Type | Default | Applies to / behavior |
| --- | --- | --- | --- |
| `source` | string | required | Video, audio, subtitle, and PGS sources. Supports variables and a glob that must match exactly one file. `*` and `?` match within one path segment; `**` is unsupported and square brackets are literal. |
| `track` | nonnegative integer | `0` | Zero-based index within source type. For video/audio it selects that media type; PGS selects PGS streams; subtitle inline source selects text tracks. |
| `audio`, `subtitles`, `attachments` | boolean | `false` | Video track only: include all source tracks or attachments of that kind. |
| `global-tags`, `chapters` | boolean | `false` | Video track only: retain source global tags or embedded chapters. |
| `colour` | table | absent | Video metadata fields `range`, `primaries`, `transfer`, `matrix` are optional numeric MKVToolNix codes; at least one must be set. `range` is 0–3. A given field cannot also be supplied in `args`. |
| HDR fields | number lists or numbers | absent | Video track only: `chromaticity-coordinates` (six numbers), `white-colour-coordinates` (two numbers), `max-luminance`, `min-luminance`, `max-content-light`, `max-frame-light` (positive numbers). Field names match the mkvmerge arguments. Each field writes its argument with the track ID set. A set field cannot also be supplied in `args`. |
| `codec` | string | required for audio | `flac` (encode) or `copy` (read the selected track directly from its container). |
| `args` | string array | `[]` | Per-track mkvmerge arguments, one item per argument. For PGS, applied to the muxed track. |
| `only`, `except` | string array | `[]` | Video, audio, and PGS only: enable only the listed episodes, or enable all except listed episodes. IDs must exist. |
| `name`, `language` | string | required | `[mux]` fields: output track name and language/IETF language tag. |
| `enabled`, `default`, `forced`, `hearing-impaired`, `visual-impaired`, `text-descriptions`, `original`, `commentary` | boolean | `enabled` is `true`; others are `false` | `[mux]` track flags. |
| `delay` | integer | `0` | `[mux]` track delay in milliseconds. |
| `tags` | string map | `{}` | `[mux]` extra Matroska track tags. |

Audio `copy` retains the selected source container timing without an intermediate extraction. FLAC extraction uses 16-, 24-, or 32-bit integer PCM according to the source depth. A floating-point decode without a reported integer depth is quantized to 24-bit PCM with a CLI warning. FLAC 1.4 or newer is required for 32-bit PCM. For uncut audio and video from the same file, the measured audio start offset is added to `delay`. For separate files, `delay` alone determines the adjustment. Cut audio keeps its sample-based timing and verification.

Video sources use `[VideoTrack.N]`; audio uses `[AudioTrack.N]` and requires `codec`. Text subtitles use `[subtitles]` with each ID mapped to a `.ass`, `.srt`, or `.vtt` source string or inline table. File extensions select the parser; WebVTT stays WebVTT in the MKV. PGS uses `[pgs]`, each ID mapped to a container/`.sup` source or inline table. Subtitle and PGS IDs cannot contain dots. Inline text subtitle fields are `source`, `track`, `headers`, and `args`. Set ASS cleaning and YCbCr Matrix once in `[subtitles.processing]`; use an episode overlay to change a subtitle source, disable a subtitle, or change processing for one episode. Inline PGS fields are `source`, `track`, `only`, `except`, and `args`.

Each track has its metadata under `[mux]`:

```toml
[mux]
'VideoTrack.01' = { name = 'Video', language = 'en-US', default = true }
```

## Subtitle processing

WebVTT uses the same track syntax as ASS and SRT:

```toml
[subtitles]
US = '{raw}/captions/en-US.vtt'
```

`[subtitles.fonts]` defaults to enabled font collection with current-directory, subtitle-directory, and system font searches enabled; `dirs` is empty. All fields are optional: `enabled`, `dirs` (string array), `use-system-fonts`, `search-current-dir`, `search-subtitle-dirs`.

`[subtitles.processing]` supports `clean-garbage` (false), `clean-extradata` (false), `ycbcr-matrix` (absent), and `truncate-video` (absent). ASS cleaning and YCbCr Matrix apply only to ASS; WebVTT and SRT use timing operations only. An episode overlay may replace individual settings for that episode. The `truncate-video` table has `trimmed` (true) and `comment` (false). When set, cues starting at or after the video end are removed; crossing cues are clamped when `trimmed = true`, otherwise any cue extending past the end is removed. With `comment = true`, removed ASS dialogue is kept as a timed Comment event; crossing dialogue can also remain as a clamped dialogue. SRT and WebVTT have no timed Comment event. Truncation runs after shifts, deletions, and additions and uses selected video duration; it does not trim video.

For each subtitle ID, `[subtitles.shift]` accepts an integer frame shift or range strings. Each range string has the form `'start:end shift @episodes'`; whitespace around `@` is optional, `@` starts a comma-separated episode list, and an omitted list applies to every episode. A bare number string is a whole-track shift. `shift` is optional and `end` is exclusive and greater than `start`. A range side may be empty and stays open: `'start:'` extends to the end and `':end'` covers the video start; both empty is an error. To scope a whole-track shift to specific episodes, write `'0: shift @eps'`. Ranges add when they overlap. Shifts use rational CFR frame timing.

`[subtitles.delete]` maps IDs to 'start:end@episodes' strings or string arrays, such as `'50000:@01'`. A range side may be empty and stays open: `'start:'` extends to the end and `':end'` covers the video start. `start` is nonnegative, `end` is exclusive and greater than `start`, and the episode list is comma-separated. An omitted episode list applies to all episodes. `[subtitles.add]` maps IDs to string lists of complete ASS Dialogue lines, SRT blocks, or WebVTT cue blocks (without the `WEBVTT` header). An optional first element of the form `'@episodes'` scopes the list to those episodes; an omitted scope applies to all episodes. Edits run in order: shift, delete, add. Added lines use final timestamps. WebVTT processing keeps cue IDs, settings, `STYLE`, `REGION`, and `NOTE` blocks; shift also updates inline cue timestamps. With no timing edits, the VTT file text is kept unchanged.

For inline ASS tracks, `headers` is a string map of ASS headers other than `YCbCr Matrix`. The shared `ycbcr-matrix` accepts `auto`, `None`, `TV.601`, `PC.601`, `TV.709`, `PC.709`, `TV.240M`, `PC.240M`, `TV.FCC`, or `PC.FCC`. Unknown configuration fields are errors.

## Episode overlays

An `[episodes]` value ending in `.toml` loads an overlay. That file must define exactly the same one episode ID and its actual non-TOML source; overlays cannot include other overlays. Its settings are merged over the batch settings for that episode. Tables merge recursively; subtitle shift entries merge by ID. A boolean `false` under `VideoTrack`, `AudioTrack`, `subtitles`, or `pgs` disables that inherited track and removes its mux settings for this episode. The main batch still defines any track that is enabled for other episodes. Paths in both files resolve relative to the main batch configuration directory.

For example, an overlay can set `[subtitles] US = 'revised.ass'` and `[subtitles.processing] clean-garbage = false` for one episode while inheriting the remaining batch settings.

## TMDB

`[tmdb]` is optional. `id` is required (`u32`); `season` defaults to `1`, `movie` to `false`, `offset` to `0`, `languages` to `['en-US']`, and `token-env` to `'TMDB_TOKEN'`. `write-ids`, `write-date`, `write-title`, `write-summary`, and `write-synopsis` all default to `true`. An empty languages list is invalid. The `TMDB_TOKEN` environment variable overrides the built-in read token; `token-env` changes the variable name.
