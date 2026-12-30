# MSK LIVE — CREATE. BROADCAST. CONTROL.

**Developer:** Kallyan Biswas (Bangladesh)  
**Android Package:** `com.kallyan.msklive`  
**Platforms:** Android (Kotlin + Jetpack Compose) & Windows (C# + .NET 8 WPF)  
**Build Outputs:** `MSK-LIVE.apk`, `MSK-LIVE.exe`, `MSK-LIVE-Setup.exe`

## Overview
MSK LIVE is a cross-platform live broadcasting studio, OTT-style media player, RTMP/RTMPS streaming client, Public HLS/M3U8 packager & publisher, scene compositor, Stream Protect controller, and OBS WebSocket v5 remote.

## Important Prerequisites Before Building
1. **Original Logo Assets:** Add your original `msk_live_logo.png` into `android/app/src/main/res/drawable/` (and launcher mipmap folders) and `msk_live_logo.ico` + `msk_live_logo.png` into `windows/MSKLive.App/Assets/`.
2. **Gradle Wrapper:** Generate the official Gradle wrapper JAR inside `android/` before committing:
   ```bash
   cd android
   gradle wrapper --gradle-version 8.10.2
