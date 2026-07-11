# HLS Stream Player

Simple single-file HTML page to play HLS (`.m3u8`) streams in browser, using [hls.js](https://github.com/video-dev/hls.js).

## Features

- **Single URL mode** — paste one master/variant playlist (video+audio combined) and play.
- **Dual URL mode** — paste separate video-only and audio-only playlists; they load and play in sync (auto-corrects drift).
- Works for VOD and live streams.
- **Saved streams** — every stream you load is saved to browser `localStorage` and listed at the bottom of the page. Replay or delete saved entries anytime, no server needed.
- **Download .m3u8 for VLC** — generates a playlist file from your URL(s) that you can share and open directly in VLC (or any HLS-capable player), no browser needed.
- **Upload & play a local .m3u8 file** — pick a `.m3u8` file from disk and play it straight in the page.

## Usage

1. Open `index.html` in a browser (Chrome/Edge/Firefox).
2. Pick a tab: **Single URL** or **Dual URL**.
3. Paste your `.m3u8` link(s).
4. Click **Load & Play**.
5. Loaded streams show up under **Saved Streams** for one-click replay later.
6. Click **Download .m3u8 (for VLC)** to save a playlist file you can share — recipients open it in VLC to play the same stream(s).
7. Or drag a `.m3u8` file onto the dropzone (Single URL tab) — it plays instantly, nothing is uploaded anywhere.

No install, no build step — just open the file. Requires internet access (hls.js loaded from CDN).

## Notes

- If browser blocks autoplay with sound, playback retries muted — unmute manually.
- Dual mode syncs audio to video every second if drift exceeds 0.3s.
