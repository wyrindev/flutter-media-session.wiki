# 🎨 Custom Actions (Android)

One of the most powerful features of `flutter_media_session` on Android is the ability to add completely custom buttons to the system media notification. This allows you to add features like "Like", "Shuffle", "Repeat", or "Add to Playlist" directly to the lock screen.

---

## 🛠️ Step 1: Add Resources to Android

The system UI needs a native drawable resource to display the icon for your custom action.

1.  Place your icon (Android Vector Drawable XML or PNG) in `android/app/src/main/res/drawable/`.
2.  Give it a simple name like `ic_thumb_up.xml`.

---

## 🛠️ Step 2: Define the Action in Dart

Create a `MediaAction.custom` instance.

```dart
final likeAction = MediaAction.custom(
  name: 'like_track', // Internal ID for your app
  customLabel: 'Like', // Screen reader label
  customIconResource: 'ic_thumb_up', // Must match the filename in res/drawable
);
```

---

## 🛠️ Step 3: Update Available Actions

Add your custom action to the list of available actions.

```dart
await FlutterMediaSessionPlatform.instance.updateAvailableActions({
  MediaAction.play,
  MediaAction.pause,
  MediaAction.skipToNext,
  likeAction, // Your custom action!
});
```

---

## 🛠️ Step 4: Handle the Event

Listen for the custom action in your `onMediaAction` stream.

```dart
FlutterMediaSessionPlatform.instance.onMediaAction.listen((action) {
  if (action.name == 'like_track') {
    print('User liked the track!');
    // Update your backend or local state
  }
});
```

---

## 💡 Important Notes

- **Platform Support**: Custom actions are currently only supported on **Android**. On iOS, Windows, and Web, these actions will be ignored.
- **Icon Requirements**: Icons should be white with a transparent background for the best appearance in the Android notification tray.
- **Resource Names**: Only use the filename without the extension (e.g., use `ic_heart`, not `ic_heart.png`).
- **Validation Rules**: 
  - `customIconResource` must only contain lowercase letters, numbers, and underscores (to match Android resource naming conventions).
  - Any extra data passed in `customExtras` is limited to 50 keys and string values are capped at 1000 characters to prevent memory overflow.
  - Invalid resource names will be logged as warnings in Logcat and ignored.
