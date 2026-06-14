# YouTube Video Player — Android App

> A native Android application that allows users to search and stream YouTube videos in-app using the YouTube Data API v3 and the Android YouTube Player library.

[![Language](https://img.shields.io/badge/Language-Kotlin-purple?style=flat-square)](https://kotlinlang.org/)
[![Platform](https://img.shields.io/badge/Platform-Android-green?style=flat-square)](https://developer.android.com/)
[![API](https://img.shields.io/badge/API-YouTube%20Data%20v3-red?style=flat-square)](https://developers.google.com/youtube/v3)

---

## Overview

This Android application integrates the **YouTube Data API v3** with the open-source [Android YouTube Player](https://github.com/PierfrancescoSoffritti/android-youtube-player) library to deliver a seamless in-app video streaming experience. Users can search for any YouTube video by entering its **video ID** directly, then watch it fullscreen without leaving the app — no browser redirect required.

---

## App Flow

```
[Screen 1 — Search Interface]
  ┌─────────────────────────────┐
  │  Enter YouTube Video ID:    │
  │  [ _I4c-Al9hCI          ]   │
  │                             │
  │       [ Search ]            │
  └─────────────────────────────┘
           │
           ▼  (Intent with videoId)
[Screen 2 — Player Interface]
  ┌─────────────────────────────┐
  │  ┌───────────────────────┐  │
  │  │  YouTubePlayerView    │  │
  │  │  (fullscreen capable) │  │
  │  └───────────────────────┘  │
  │  Title | Channel | Views    │
  └─────────────────────────────┘
```

### How to Get a Video ID
The video ID is the last segment of any YouTube URL:
```
https://www.youtube.com/watch?v=_I4c-Al9hCI
                                ^^^^^^^^^^^^^
                              This is the video ID
```

---

## Technical Implementation

### Architecture
- **2-Activity architecture:** `SearchActivity` → `PlayerActivity` via explicit Intent
- **YouTubePlayerView** embedded in `PlayerActivity` layout for native in-app playback
- **YouTube Data API v3** used for video metadata retrieval (title, channel, thumbnail, view count)
- API key managed via `gradle.properties` (excluded from version control via `.gitignore`)

### Key Libraries

| Library | Purpose |
|---|---|
| `android-youtube-player` (PierfrancescoSoffritti) | Native YouTube playback without WebView hacks |
| `YouTube Data API v3` | Video metadata, search, and quota management |
| `Retrofit` / `OkHttp` | REST API calls to YouTube Data API |
| `Glide` | Thumbnail image loading and caching |

### YouTube Player Integration
```kotlin
youTubePlayerView.addYouTubePlayerListener(object : AbstractYouTubePlayerListener() {
    override fun onReady(youTubePlayer: YouTubePlayer) {
        youTubePlayer.loadVideo(videoId, 0f)
    }
})
```

### API Quota Management
- YouTube Data API v3 has a **10,000 unit/day quota limit**
- `videos.list` endpoint costs 1 unit per call
- Error handling implemented for `quotaExceeded` (403) and `videoNotFound` (404) responses

---

## Getting Started

### Prerequisites
- Android Studio Flamingo or later
- Android SDK 26+
- A valid [YouTube Data API v3 key](https://console.developers.google.com/)

### Setup
```bash
git clone https://github.com/tamer017/youtube_video_player.git
```

1. Open in Android Studio
2. Add your API key to `gradle.properties`:
   ```
   YOUTUBE_API_KEY=your_api_key_here
   ```
3. Build and run on emulator or physical device (API 26+)

---

## Demo

See the demo video in the repository for a live walkthrough of search and playback functionality.

---

## Skills Demonstrated

`Android Development` `Kotlin` `YouTube Data API v3` `REST APIs` `Activity Navigation` `Intent Passing` `Media Playback` `API Key Management` `Retrofit` `Glide` `Error Handling`
