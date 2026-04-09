# 📖 Usage Guide

Learn how to integrate and use the `flutter_media_session` plugin in your application to synchronize media metadata and playback state with system-level controls.

---

## 1️⃣ Initialization

Create an instance of `FlutterMediaSession` and activate it. On Android 13+ (API 33+), you may also need to request notification permissions.

```dart
import 'package:flutter_media_session/flutter_media_session.dart';

final _mediaSession = FlutterMediaSession();

// Request notification permissions (Android 13+)
await _mediaSession.requestNotificationPermission();

// Activate to start the media session
await _mediaSession.activate();
```

---

## 2️⃣ Handling Media Actions

Listen to the `onMediaAction` stream to respond to user interactions from system controls (like Play, Pause, Skip, or Seek).

```dart
_mediaSession.onMediaAction.listen((action) {
  switch (action) {
    case MediaAction.play:
      _myPlayer.play();
      break;
    case MediaAction.pause:
      _myPlayer.pause();
      break;
    case MediaAction.skipToNext:
      _myPlayer.next();
      break;
    case MediaAction.seekTo:
      if (action.seekPosition != null) {
        _myPlayer.seek(action.seekPosition!);
      }
      break;
    // ... handle other actions
  }
});
```

---

## 3️⃣ Declaring Available Actions

You can dynamically control which buttons are visible on the system UI.

```dart
// Enable specific actions
await _mediaSession.updateAvailableActions({
  MediaAction.play,
  MediaAction.pause,
  MediaAction.seekTo, // This enables the seek bar interactions
});

// Enable ALL supported actions
await _mediaSession.updateAvailableActions(null);
```

---

## 4️⃣ Synchronizing Metadata

Whenever a new track starts, update the system's "Now Playing" display.

```dart
await _mediaSession.updateMetadata(
  MediaMetadata(
    title: 'Song Title',
    artist: 'Artist Name',
    album: 'Album Name',
    artworkUri: 'https://example.com/artwork.png',
    duration: const Duration(minutes: 3, seconds: 45),
  ),
);
```

---

## 5️⃣ Tracking Playback State

Keep the system's progress bar and play/pause button state in sync with your player.

```dart
await _mediaSession.updatePlaybackState(
  PlaybackState(
    status: PlaybackStatus.playing, // idle, buffering, playing, paused, error
    position: const Duration(seconds: 42),
    speed: 1.0,
  ),
);
```

---

## 6️⃣ Audio Focus (Android)

On Android, you can opt-in to automatic audio focus management. This is useful for video players or simple audio players that don't handle interruptions themselves.

```dart
// Enable automatic focus management
await _mediaSession.setHandlesInterruptions(true);
```

> [!WARNING]
> If your audio player (like `just_audio`) already handles audio focus, leave this **disabled** to avoid conflicts.

---

## 7️⃣ Cleanup

Deactivate the session when it's no longer needed to release resources.

```dart
await _mediaSession.deactivate();
```
