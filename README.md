# AppleMusic × webPod

An **Apple Music–inspired** local music player for the browser, built on the same **local library / IndexedDB** design as [webPod](https://github.com/CJTG999/webPod).

Songs never leave your device. Audio bytes live in IndexedDB and are loaded **only when a track plays**, so memory stays flat no matter how large the library is.

## Features

- **Local library** — drag & drop or pick MP3, WAV, FLAC, OGG, M4A, etc.
- **ID3 tags** — title, artist, and embedded artwork via jsmediatags
- **IndexedDB storage** — same database name (`webPodMemoryDB`) and `tracks` store as webPod, so libraries can interoperate
- **On-demand audio** — metadata in RAM; `fileBuffer` fetched from IDB per track
- **ZIP backup / restore** — export full library (audio + metadata + lyric offsets); import ZIPs from this app or webPod’s manager
- **Playback** — play / pause, next / previous, shuffle, repeat off / all / one
- **Media Session** — OS media keys and lock-screen controls where supported
- **Apple Music–style UI** — dark theme, sidebar, now-playing bar

## Quick start

Open `index.html` in a modern browser (Chrome / Edge recommended for large libraries).

For local testing without CORS quirks:

```bash
npx serve .
# or
python -m http.server 8080
```

Then visit the printed URL.

## How storage works (from webPod)

| Piece | Behavior |
|--------|----------|
| DB name | `webPodMemoryDB` |
| Object store | `tracks` (`keyPath: id`) |
| In memory | Metadata only (title, artist, size, lyrics fields, …) |
| On disk (IDB) | Full record including `fileBuffer` (ArrayBuffer) |
| Play | `getTrackBuffer(id)` → `Blob` → object URL → `<audio>` |

Record shape (aligned with webPod):

```js
{
  id, title, artist, artwork, fileName, mimeType, size,
  fileBuffer,          // only when writing; cleared from RAM after save
  customLyrics, lyricOffset, captionSpeed, lyricsSource, lrclibId
}
```

## Files

- `index.html` — single-page app (UI + storage + player + ZIP)
- `README.md` — this file

## Relation to webPod

This project **reuses the local music/saving approach** from webPod (IndexedDB helpers, metadata-only playlist, on-demand buffers, ZIP manifest format) and presents it in an Apple Music–like shell. It does not include the retro click-wheel UI, equalizer, or visualizer.

Target empty repo: [CJTG999/AppleMusicXwebPod](https://github.com/CJTG999/AppleMusicXwebPod)

## License

MIT (same spirit as webPod). Not affiliated with Apple Inc.
