# Octavia

<p align="center">
  <img src="assets/showcase/octavia-logo.webp" width="150" alt="Octavia Harmonic Halo logo">
</p>

An offline-first music player that races five global servers for every song, survives a dead connection without skipping a beat, and wears a neumorphic interface you can repaint colour by colour.

| Version | Streaming sources | Failover | Offline mode | Live switches |
| --- | ---: | ---: | ---: | ---: |
| **v3.2.2** | 5 in parallel | < 50 ms | 100% | 34 |

| Core engines | Streaming sources | Themes and color slots | Spectrum bars |
| ---: | ---: | ---: | ---: |
| **37** | **5** | **10 + 10** | **52** |

[Download Octavia v1.1 APK](https://github.com/gtav527724-sys/octavia-v1.1/releases/download/v1.1/Octavia-v1.1.apk)

## The app, screen by screen

Six screens, one continuous player.

<table>
  <tr>
    <td align="center"><img src="assets/showcase/home.webp" width="190" alt="Octavia Home screen"><br><strong>Home</strong><br>Artist quick-mix chips, Hero Featured Card, Recently Played row and Top Songs above a persistent mini-player.</td>
    <td align="center"><img src="assets/showcase/search.webp" width="190" alt="Octavia Music Search screen"><br><strong>Music Search</strong><br>One query across YouTube Music, Cloudflare Studio and SoundCloud, with live suggestions, recent chips and per-song downloads.</td>
    <td align="center"><img src="assets/showcase/playlists.webp" width="190" alt="Octavia Your Playlists screen"><br><strong>Your Playlists</strong><br>Custom playlists with rename, multi-select delete and bulk add/remove; each card shows its cover mosaic and song count.</td>
  </tr>
  <tr>
    <td align="center"><img src="assets/showcase/offline.webp" width="190" alt="Octavia Offline Library screen"><br><strong>Offline Library</strong><br>Zero-network playback, shuffle, playlist-add or delete downloads from the dedicated Offline tab.</td>
    <td align="center"><img src="assets/showcase/themes.webp" width="190" alt="Octavia Themes and Appearance screen"><br><strong>Themes &amp; Appearance</strong><br>Dark and Light neumorphism, ten designer palettes and a live 10-slot RGB customizer.</td>
    <td align="center"><img src="assets/showcase/notifications.webp" width="190" alt="Octavia Notifications and Lock-Screen screen"><br><strong>Notifications &amp; Lock-Screen</strong><br>Quiet Hours, Daily Digest, lock-screen lyrics, favourite and seek-bar controls.</td>
  </tr>
</table>

## Streaming & download engine

### Five servers race. You just press play.

- **Five-server race:** VISIONOS, Cloudflare Edge Studio 320k, SoundCloud Global CloudFront, JioSaavn v4 and Audius Global Mesh resolve in parallel; the fastest answer plays.
- **< 50 ms failover:** a busy or blocked server is swapped out without a spinner or gap in the audio.
- **5.5 s stall watchdog:** detects silent ISP stalls on mobile data or Wi-Fi and fetches a fresh link.
- **Pure vocal filter:** blocks instrumentals, karaoke, BGM, ringtones and fake uploads.
- **Turbo downloader:** direct .m4a/.mp3 studio files and pure-audio HLS streams, with four parallel workers.
- **Music/Octavia export:** downloads land in the Offline Library and the phone's public Music/Octavia folder.
- **200 MB disk cache:** replays are instant with zero data and zero buffering.
- **Gapless preload:** the next track is pre-buffered before the current one ends.
- **Zero auto-skip guard:** playback resumes at the exact second the connection returns.

## Player & audio DSP

- **3-stage full player:** cover art with live spectrum, 10-band EQ and up-next queue, plus real-time synced lyrics.
- **3D tilt & gestures:** drag the cover to tilt, swipe down to minimize, and see ambient particles behind it.
- **52-bar spectrum:** animated bars and a Dynamic Island-style waveform capsule across every tab.
- **10-band EQ + presets:** 31 Hz to 16 kHz touch-drag sliders with Studio, Bass, Vocal, Pop and Electronic presets.
- **Bass, space & loudness:** bass DSP, 3D stereo virtualizer and smart loudness normalization.
- **Speed & pitch:** Normal (1.0x), Upbeat (1.15x), Fast (1.25x) and Slowed (0.85x) modes.
- **Sleep timer:** 15, 30, 45 and 60 minute fade-out timers.
- **Seek, volume, queue:** buffered seek bar, system volume slider and reorderable up-next queue.
- **Millisecond lyrics:** LRCLIB lyrics; tap any line to jump there.
- **Lyric offset tuner:** nudge lyrics by -0.25 s or +0.25 s, or reset, with tuned files cached offline.
- **One-tap share:** send a song name and direct link to friends.

## Design & system behaviour

- Dark and Light neumorphism with recessed wells, card plates, rim lights and depth shadows.
- Ten theme presets, including Obsidian Emerald, Carbon Teal, Midnight Crimson and Royal Amethyst.
- Ten live RGB slots for backgrounds, cards, accents, glow, text, rim light and depth shadow.
- Adjustable glow intensity, shadow depth and 12 dp-32 dp corner roundness.
- A live waveform capsule above the tabs; tap it to open the full player.
- Continues playing with the screen off and shuts down the service cleanly when dismissed from Recent Apps.
- 90/120 Hz ready, with peak refresh rate and GPU-rendered covers.

## Settings

### Audio & experience — 20 switches

1. Gapless Instant Preload
2. Open Full Player on Song Tap
3. Real-Time Synced Lyrics
4. Deep Bass Enhancer
5. Smart Loudness Normalizer
6. 3D Stereo Soundstage
7. 320 kbps High-Quality Audio
8. Trim Dead Silence
9. Resume Last Position on Startup
10. Endless Smart Queue
11. Pause on Headphone Disconnect
12. Smart Notification Audio Ducking
13. Keep Screen Awake in Player
14. Tactile Button Haptics
15. Interactive Cover Tilt & Motion
16. Player Ambient Particles
17. Wi-Fi Only Background Preload
18. Save Recent Searches
19. Track Listening History
20. Pure Songs Filter

### Notifications & lock-screen — 14 switches

1. No Marketing & Offers Shield
2. Quiet Hours / DND (10 PM-8 AM)
3. Daily Digest Mode
4. Lock-Screen Live Lyrics
5. Lock-Screen One-Tap Favourite
6. Interactive Lock-Screen Seekbar
7. Auto-Dismiss Paused Notification
8. Dynamic Island Visualizer Pill
9. Bluetooth / Car Auto-Resume
10. Weather & Time Mood Mixes
11. Strictly Favorites Releases Only
12. City Concert & Tour Alerts
13. Friend Listening Alerts
14. Weekly Sunday Mini-Wrapped

## Where everything lives

| Tab | What it holds |
| --- | --- |
| Home | Artist quick-mix chips, featured card, recently played and top songs |
| Music Search | Multi-source search, live suggestions, recent chips and per-song downloads |
| Your Playlists | Create, rename, multi-select delete, bulk add and remove |
| Offline Library | Zero-network playback, shuffle, playlist add and delete |
| Themes & Settings | Appearance, 10 color slots, depth sliders and all 34 switches |

*Octavia v3.2.2 — your music, five servers deep.*  
Lyrics by LRCLIB · Neumorphic Dark & Light

---

## Architecture overview

Native Android music player built with Kotlin, Jetpack Compose and AndroidX Media3 (ExoPlayer).

```text
app/src/main/java/com/ultramusic/player/
├── MainActivity.kt                  # Edge-to-edge entry point
├── UltraMusicApp.kt                 # Application & disk artwork cache
├── SmartRecentAppsMusicService.kt   # Media3 background playback service
├── model/
│   └── Models.kt                    # Track, playlist, lyrics & feature models
├── data/
│   ├── AppSettingsStore.kt          # Persistent preferences & 20 feature flags
│   ├── CatalogRepository.kt         # Music search & stream resolution
│   ├── LibraryStore.kt              # Atomic JSON + prefs playlist/favorites store
│   ├── LyricsRepository.kt          # Duration-matched LRC synced lyrics client
│   └── TrackDownloader.kt           # Range-chunked offline track downloader
├── playback/
│   ├── AudioEffectsEngine.kt        # 10-band EQ, BassBoost, Loudness, Virtualizer
│   ├── ConnectivityObserver.kt      # Live network & Wi-Fi state monitor
│   └── PlayerController.kt          # Gapless preload & frame-synced playback engine
└── ui/
    ├── MainAppShell.kt              # Navigation, sheets & theme composition root
    ├── theme/
    │   └── AppTheme.kt              # Dark/Light Neumorphism + 10-color customizer
    ├── components/
    │   ├── NeumorphicComponents.kt  # Surfaces & physics-driven interactive controls
    │   └── SharedWidgets.kt         # Header, track rows, mini-player & modals
    └── screens/
        ├── HomeScreen.kt
        ├── SearchScreen.kt
        ├── PlaylistsScreen.kt
        ├── DownloadsScreen.kt
        ├── SettingsScreen.kt
        └── FullScreenPlayer.kt
```

## Building release artifacts

### Google Play Store App Bundle (.aab)

```bash
./gradlew bundleRelease
```

Output: `app/build/outputs/bundle/release/app-release.aab`

### Direct-install release APK (.apk)

```bash
./gradlew assembleRelease
```

Output: `app/build/outputs/apk/release/app-release.apk`

## Signing configuration

Create `keystore.properties` in the project root using `keystore.properties.example` as a template. Keep signing credentials private.
