# Octavia (`v3.2.1`) — Architecture & Technical Guide

## 1. Zero-Skip Worldwide Direct Streaming Mesh
- **8 Regional Direct Audio PoPs** (`US`, `GB`, `SG`, `AE`, `PK`, `IN`, `DE`, `JP`) raced in parallel alongside **JioSaavn Global v4 (`320k`/`160k`/`96k` AAC)**, **Saavn Cloudflare Global Edge Mirror (`saavn.sumit.co`)**, and **3 Global Audius CDN Discovery Nodes**.
- **Deep 3-Minute Forward Buffer (`35s–180s`)** + `DefaultLoadErrorHandlingPolicy(4)` + `ClientAwareHttpDataSource` (`8s` connect / `12s` read).
- **Zero Auto-Skip Guarantee**: `PlayerController` never calls `playNext()` on network blips. It seamlessly switches to the next worldwide mirror at the exact millisecond timestamp (`savedPosMs`) and auto-resumes when cellular/Wi-Fi signal returns.

## 2. 120Hz Smoothness & Anti-Freeze Engine
- **Peak Display Mode Unlock**: `MainActivity.unlockPeakDisplayRefreshRate()` selects the highest supported hardware refresh rate (`90Hz`/`120Hz`/`144Hz`).
- **Zero Main-Thread Disk I/O**: `LibraryStore` snapshots state in `<0.1ms` and writes JSON atomically on `Dispatchers.IO`.
- **GPU Hardware Bitmaps**: `UltraMusicApp` configures Coil with `allowHardware(true)` + `allowRgb565(true)` + `128 MB` disk cache.
- **Sub-Millisecond Synced Lyrics**: `PlayerController.computeLivePositionMs()` extrapolates via `SystemClock.elapsedRealtime() * currentPlaybackSpeed` for zero-jitter 120fps scrolling.

## 3. Notification System & Lock-Screen Audio Engine
- **First-Launch Pre-Permission Primer (`PermissionPrimerModal.kt`)**: Value-driven Neumorphic preview triggering Android 13+ `POST_NOTIFICATIONS` on CTA tap.
- **Advanced Media3 Lock-Screen Bar (`SmartRecentAppsMusicService.kt`)**: Interactive scrub bar, 1-Tap Favorite Heart (`CommandButton`), 2-line real-time synced lyrics in `MediaMetadata`, and 5-minute pause auto-dismiss.
- **Dynamic Island Capsule (`DynamicIslandCapsuleBar`)**: Live 4-bar 120fps waveform + synced lyric line + 1-tap Heart + Play/Pause.
- **Anti-Spam Gatekeeper (`SmartNotificationEngine.kt`)**: `100% No Marketing & Offers`, `Quiet Hours (10:00 PM – 8:00 AM)`, `Daily Digest Bundling`, `Strictly-Favorites Artist Verification`, `Bluetooth/Car Audio 1-Tap Resume`, `Silent Weather/Time Mood Mixes`, and `Sunday Mini-Wrapped`.

## 4. Building for Web & GitHub
```bash
chmod +x ./gradlew
./gradlew assembleRelease bundleRelease --no-daemon
python3 scripts/verify_release_health.py --apk app/build/outputs/apk/release/app-release.apk
```
