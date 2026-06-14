# YouTube Video Player — Android (Kotlin)

> **Native Android app integrating YouTube Data API v3 with android-youtube-player for in-app fullscreen video playback, metadata display, and graceful error handling.**

[![Kotlin](https://img.shields.io/badge/Kotlin-1.8+-purple.svg)](https://kotlinlang.org/)
[![Android](https://img.shields.io/badge/Android-API_24+-green.svg)](https://developer.android.com/)
[![YouTube API](https://img.shields.io/badge/YouTube_Data_API-v3-red.svg)](https://developers.google.com/youtube/v3)

---

## Overview

This native Android application demonstrates full integration of the **YouTube Data API v3** with the **android-youtube-player** library for seamless in-app video streaming. Users enter a YouTube video ID to launch fullscreen playback alongside rich metadata (title, channel, view count).

---

## Features

- **In-app fullscreen playback** — no redirect to YouTube app; plays directly in the application
- **Video metadata** — title, channel name, view count, publish date from YouTube Data API v3
- **Thumbnail loading** — high-resolution thumbnails via Glide with placeholder
- **Playback controls** — play/pause, seek bar, fullscreen toggle
- **Error handling** — graceful 403 (API quota) and 404 (video not found) states
- **Responsive layout** — portrait and landscape orientation support

---

## Architecture

```
User Input: Video ID
        │
   YouTube Data API v3
   (Retrofit + Gson)
        │
   VideoMetadataModel
   - title, channel, views
   - thumbnail URL
        │
   ┌──────┼──────┐
   │            │
Metadata   android-youtube-player
Card       (Fullscreen Player)
(Glide)    (IFrameAPI wrapper)
```

---

## Tech Stack

| Component | Library/Technology |
|---|---|
| Language | Kotlin |
| UI | XML Layouts + ViewBinding |
| Network | Retrofit2 + Gson Converter |
| Image Loading | Glide |
| Video Player | [android-youtube-player](https://github.com/PierfrancescoSoffritti/android-youtube-player) |
| API | YouTube Data API v3 |
| Min SDK | API 24 (Android 7.0) |

---

## Setup

### 1. Get YouTube Data API Key
1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a project and enable **YouTube Data API v3**
3. Create an API key (restrict to Android apps for production)

### 2. Add API Key
```kotlin
// app/src/main/java/com/example/youtube/Constants.kt
object Constants {
    const val API_KEY = "YOUR_YOUTUBE_DATA_API_KEY"
    const val BASE_URL = "https://www.googleapis.com/youtube/v3/"
}
```

### 3. Run
```bash
git clone https://github.com/tamer017/youtube_video_player.git
# Open in Android Studio
# Sync Gradle, add API key, Run on device/emulator
```

---

## Error States

| Error | Cause | Handling |
|---|---|—|
| `403` | API quota exceeded (10,000 units/day free tier) | Shows quota warning message |
| `404` | Video ID not found or deleted | Shows "Video not found" message |
| Network | No internet connection | Shows retry button |

---

## Skills & Concepts

`Android Development` `Kotlin` `YouTube Data API v3` `Retrofit` `Glide` `ViewBinding` `REST APIs` `Media Playback` `Error Handling` `API Integration`

---

## Author

**Ahmed Tamer Assy** — [GitHub](https://github.com/tamer017) | Machine Learning Researcher @ Volkswagen AG
