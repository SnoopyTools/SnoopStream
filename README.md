# SnoopStream

A study tool for HLS and DASH streaming on iPhone, inspired by TwinVine/Envied, that **only saves unencrypted streams**.

## What it does

- **Browse:** a built-in browser watches what a page loads and lists every `.m3u8` (HLS) and `.mpd` (DASH) stream it finds. Or paste a stream link in Downloads.
- **Inspect:** shows every track (video qualities, audio languages and descriptions, subtitles) with codecs, resolution and bitrate. It also shows the length, and whether the stream is live.
- **DRM check:** any protection is detected and described: Widevine, PlayReady, FairPlay, ClearKey, CENC, and HLS AES-128 / SAMPLE-AES. You see the DRM systems, key IDs and licence server addresses from the manifest. Download is switched off for protected streams, and the app never fetches or uses keys.
- **Download:** pick one video and any number of audio tracks. The pieces are downloaded 6 at a time, including DASH SegmentTemplate, SegmentTimeline, SegmentList and single files, and HLS byte ranges and fMP4. They're joined into one MP4 without re-encoding.
- **Second check:** the downloaded init data is scanned for encryption boxes (`encv`, `enca`, `tenc`, `sinf`, `pssh`), and the download stops if any are found.
- **Subtitles:** WebVTT (including segmented HLS subtitles) and TTML are saved as `.srt` files next to the video.

## Code

- `Sources/Engine/HLSParser.swift`: master and media playlists, renditions, byte ranges, key detection.
- `Sources/Engine/DASHParser.swift`: MPD periods, adaptation sets, ContentProtection, segment addressing.
- `Sources/Engine/Downloader.swift`: parallel piece downloader, encryption scan, muxer bridge.
- `Sources/Mux/SnoopMux.c`: joins several tracks into one MP4 with libavformat (remux only).
- `Sources/App/BrowseView.swift`: the stream sniffer (fetch/XHR/resource hooks).

## Build

GitHub Actions builds a small LGPL FFmpeg (remux only) and an unsigned `SnoopStream.ipa`. Pushes to `main` publish a GitHub Release.

Only download content you have the right to keep.
