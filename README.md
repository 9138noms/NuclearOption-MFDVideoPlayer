# Nuclear Option - MFD Video Player

Play custom videos and stream YouTube/Twitch on your cockpit MFD screens. Drop video files into the plugin folder, or enter a URL to stream live content on your tactical displays.

![BepInEx](https://img.shields.io/badge/BepInEx-5.x-blue) ![Game](https://img.shields.io/badge/Nuclear%20Option-Steam-black)

## Requirements

- [Nuclear Option](https://store.steampowered.com/app/2296550/Nuclear_Option/) on Steam
- [BepInEx 5.x](https://github.com/BepInEx/BepInEx/releases) (Unity Mono)

### Optional (for URL streaming)

- [yt-dlp.exe](https://github.com/yt-dlp/yt-dlp/releases) - Place in plugins folder or PATH
- [ffmpeg.exe](https://ffmpeg.org/download.html) - Required for Twitch live streams. Place in plugins folder or PATH

## Installation

1. Install BepInEx 5.x into your Nuclear Option game folder
2. Run the game once to generate the BepInEx folder structure
3. Copy `MFDVideoPlayer.dll` into `[Game Folder]\BepInEx\plugins\`
4. (Optional) Place video files (`.mp4`, `.webm`, `.avi`, `.mov`) in the same `plugins` folder
5. (Optional) Place `yt-dlp.exe` and `ffmpeg.exe` in the `plugins` folder for URL streaming
6. Launch the game

## Controls

| Action | Default Binding | Rebindable (F1) |
| :--- | :--- | :---: |
| Start menu / Stop playback | `F11` | Yes |
| Radial video wheel | `F9` *(hold)* | Yes |
| Next / Previous video | `PageUp` / `PageDown` | Yes |
| Scroll-wheel video switch | `LeftAlt` + Mouse Scroll | Modifier & toggleable |
| Volume Up / Down | `=` / `-` *(also Numpad `+`/`-`)* | Yes |
| Mute toggle | `M` | Yes |
| Play / Pause | *Unbound* | Yes |
| Cycle aspect ratio | *Unbound* | Yes |
| Rescan video folder | *Unbound* | Yes |
## Features

### Local File Playback
- Plays video files on all cockpit MFD/tactical screens
- Supports multiple video files with switching
- Per-screen selection (play on all screens or a specific one)

### URL Streaming (v2.0.0)
- **YouTube**: Paste any YouTube URL to stream on MFD
- **Twitch Live**: Watch Twitch live streams on your cockpit screens
- **Other sites**: Any URL supported by yt-dlp
- Twitch live streams use segment-based capture with double-buffering for continuous playback
- Source selection UI: choose between local files or URL input

### General
- Adjustable volume
- Loop playback (configurable, local files)
- On-screen HUD showing source type, current time, and controls
- Per-screen or all-screen targeting
- Stopping playback restores the original radar display

## How URL Streaming Works

1. Press `F11` in cockpit → Select `[2] Stream URL`
2. Paste a YouTube or Twitch URL → Press Enter
3. **YouTube**: yt-dlp resolves the direct video URL, plays immediately
4. **Twitch Live**: yt-dlp resolves the HLS stream → ffmpeg captures 30-second segments → plays on MFD with automatic segment cycling

## Supported Formats

- MP4 (H.264) - recommended
- WebM
- AVI
- MOV
- Any URL supported by yt-dlp (YouTube, Twitch, etc.)

## Configuration

Config file is generated at `BepInEx\config\com.noms.mfdvideoplayer.cfg` after first run.

| Setting | Default | Description |
|---------|---------|-------------|
| ToggleKey | F11 | Key to toggle video playback |
| Volume | 0.5 | Audio volume (0.0 - 1.0) |
| Loop | true | Loop video playback |
| YtDlpPath | (auto) | Path to yt-dlp.exe (auto-detects from plugins folder or PATH) |

## Changelog

### v2.0.1
Check release page for better idea 
### Radial Weapon-Wheel Video Selector
### Mouse Scroll Wheel Video Switching
### Live Video Effects
### Live Sound & DSP Effects
### UI & Feedback
### Bug Fixes & Stability

- **Fixed `F11` stop/restart lockup**:
  - `TogglePlayback` (`F11`) is now checked first in `Update()` so leftover menu/resolving flags can't block it.
  - All state resets and cleanup run inside `StopVideo()`'s `finally` block so exceptions during teardown don't leave `isPlaying` stuck `true`.
  - Detaches `targetTexture`, disables the `VideoPlayer` `GameObject` immediately before `Destroy()`, and uses `Prepare()` + `prepareCompleted` + `errorReceived` with clear logging.
- **Fixed aircraft change & respawn behavior**:
  - Hooks `SceneManager.sceneUnloaded` and tracks the active `Cockpit` instance, automatically stopping and resetting playback when the cockpit, `RenderTexture`, or screen renderer is destroyed.
  - Removed `DontDestroyOnLoad` from the player `GameObject` so old players don't survive scene/aircraft transitions.
  - Saves and restores original `MaterialPropertyBlock` overrides and shared material `_ST` / color properties on stop instead of wiping them.
- **Fixed threading & subprocess issues**:
  - Added `playbackSessionId` cancellation so stale `yt-dlp` / `ffmpeg` background threads don't hijack a new session after stop or respawn.
  - Added `ffmpegLock`, proper `Process` disposal, and concurrent `stdout`/`stderr` reader threads to avoid subprocess deadlocks on timeout.
  - Live-stream segment capture failures now request a clean main-thread stop instead of logging without stopping.
- **Additional fixes**:
  - Strips `?query` and `#fragment` before checking direct video URL extensions (`.mp4`, `.webm`, `.avi`, `.mov`).
  - Added `Material.HasProperty()` checks before `GetTexture()` / `GetColor()` calls, cached `GUIStyle`s instead of allocating per frame, and guarded `PgUp`/`PgDn` against empty video lists.
  - Fixed the `net472` project file by explicitly referencing `UnityEngine.dll` alongside the Unity module DLLs (resolves `CS0012` `MonoBehaviour` build errors).
  - Logs `Cockpit` and `TacScreen` field names if reflection setup fails after a game update.

## Notes

- Aircraft without tactical screens (e.g., Chicane) are not supported
- Twitch live streams have ~30 second initial buffering time
- Twitch segments auto-cycle with pre-fetching to minimize gaps
- Netflix and other DRM-protected services are not supported
