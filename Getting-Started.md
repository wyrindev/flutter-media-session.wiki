# 🚀 Getting Started

Follow these steps to integrate `flutter_media_session` into your Flutter project.

---

## 📋 Requirements

- **Flutter SDK**: `>= 3.3.0`
- **Dart SDK**: `>= 3.3.0 < 4.0.0`

---

## 📥 Installation

Add the dependency to your `pubspec.yaml` file:

```yaml
dependencies:
  flutter_media_session: ^2.1.0-pre.1
```

Then, run the following command in your terminal:

```bash
flutter pub get
```

---

## 🛠️ Basic Setup

Each platform has specific requirements to enable system-level media controls.

### 🤖 Android

The plugin uses **Media3** under the hood. Most configuration is handled automatically via manifest merging.

**Permissions**:
Ensure your app has the following permissions in `android/app/src/main/AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_MEDIA_PLAYBACK" />
```

### 🍎 iOS & macOS

For iOS, you must enable background audio to allow the media controls to persist when the app is backgrounded.

1.  Open `ios/Runner/Info.plist`.
2.  Add the `audio` background mode:

```xml
<key>UIBackgroundModes</key>
<array>
    <string>audio</string>
</array>
```

> [!NOTE]
> For macOS, no additional configuration is typically required.

### 🪟 Windows

To ensure your application displays its name and icon correctly in the System Media Transport Controls (SMTC), you need to register an **AppUserModelID (AUMID)**.

Check the **[Windows Setup Guide](Windows-Setup)** for a detailed walkthrough.

### 🌐 Web

No additional setup is required! The plugin leverages the standard **Media Session API** available in modern browsers.

---

## 🏁 Next Steps

Now that you've installed and configured the plugin, head over to the **[Usage Guide](Usage-Guide)** to learn how to start controlling media!