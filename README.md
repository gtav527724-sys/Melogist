# RAZA'S PROJECT — Android Music Player

Native Android music player built with Kotlin, Jetpack Compose, and AndroidX Media3 (`ExoPlayer`).

## Architecture Overview

```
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

## Building Release Artifacts

### 1. Google Play Store App Bundle (`.aab`)
```bash
./gradlew bundleRelease
```
Output: `app/build/outputs/bundle/release/app-release.aab`

### 2. Direct-Install Release APK (`.apk`)
```bash
./gradlew assembleRelease
```
Output: `app/build/outputs/apk/release/app-release.apk`

## Signing Configuration

Create or edit `keystore.properties` in the project root:
```properties
storeFile=keystore/auraglass-release.jks
storePassword=YOUR_STORE_PASSWORD
keyAlias=auraglass_ultramusic
keyPassword=YOUR_KEY_PASSWORD
```

Keep `keystore.properties` and your keystore files private. They are excluded by `.gitignore`; never commit real passwords or signing keys.
