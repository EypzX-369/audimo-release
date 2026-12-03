# Audimo — Free Desktop Music Player

A native Windows music player with a glowing glass interface: instant search, autoplay radio,
10-band EQ, synced lyrics, live radio, local music, offline downloads and Discord presence.

## Features
- **Playlist import / export** — public Spotify and YouTube / YouTube Music playlists, or `.json` / `.m3u` / `.csv` / `.txt` files.
- **Fast search** with live suggestions (`Ctrl+K`) and continuous autoplay / song radio.
- **10-band EQ, dual-deck crossfade, synced lyrics, local library, offline vault, live radio.**
- **Taskbar controls** — hover the Audimo icon in the Windows taskbar for Previous / Play-Pause / Next buttons.
  Media keys and the tray menu work too.


## Security notes
- Sandboxed windows, context isolation, strict Content-Security-Policy, no remote code, no dev tools in release builds.
- Every message from the UI to the app core is checked: sender, argument types and value ranges.
- The local media server listens on loopback only and needs a secret that is regenerated on every launch.
- Network requests triggered by the UI are blocked from reaching private/local addresses.
- Local files can only be streamed from folders you added to the library or from the downloads folder.
