# PlayMP4

Lyrion Music Server (LMS) plugin: **MP4 video**. Plays the audio of MP4 files that hold video. MP4 files without video stay with the Lyrion core handler.

## Features

- File types: `mp4 (with video)`
- Discogs release id (NFO `<albumextid>`, Discogs `uniqueid`, tag such as `DISCOGS_RELEASE_ID`, or `[rNNN]` in the folder name) is used as the album id `discogs:<id>`, the same form as the cue sheets, so different releases of the same album / artist are not merged into one album and the videos of a release join its CD tracks (all from PlayAVI)
- Scanner-safe registration (`Register.pm`): the tag handler is registered both in the server and in the scanner (`Importer.pm`), without any web / UI dependency
- Tags (title, artist, album, ...) and audio properties are read with `ffprobe`; the audio stream is decoded by `ffmpeg`
- Transcoding through `ffmpeg` (and `lame` for MP3 output) via `custom-convert.conf`; FLAC is preferred over PCM

## Requirements

- Lyrion Music Server 7.7 or newer (developed on 9.1.1)
- `ffmpeg`, `ffprobe`, `lame` (MP3 output) available to the server

## Installation

Copy the `PlayMP4` folder into the `Plugins` directory of the server cache (for example `/config/cache/Plugins`), then restart Lyrion and rescan the library.

## Files

| File | Purpose |
| --- | --- |
| `install.xml` | Plugin manifest |
| `Plugin.pm` | Server plugin, registers the handler |
| `Importer.pm` | Scanner entry point |
| `Register.pm` | Registers the tag handler (shared by server and scanner) |
| `Formats/` | Tag handler for the file type |
| `custom-types.conf` | File suffix / MIME type |
| `custom-convert.conf` | Transcoding rules |
| `strings.txt` | Text strings |

## Version

27.0.1

## Author

nicos

## Changelog

### 27.0.1
- Version numbering by year; aligned with the other video plugins (PlayMKV, PlayMOV, PlayMPG, PlayMTS, PlayWEBM).
- Short description: "Add support for MPEG-4 video (MP4) files".
- Needs PlayAVI 27.0.1, which gives the album id `discogs:<id>`, reads `<albumextid>`, `<comment>`, `<disc>`, `<totaldiscs>` and `<songwriter>` from the NFO, and takes the parent folder's cover.jpg before a video frame.

### 1.0
- First release.
