# Platform Setup

## Android

Standard media controls require no additional setup. The plugin registers the media service and declares its permissions through manifest merging.

See **Step 4 → Android Auto** in the [interactive v3.3 guide](https://docs.wyrin.dev/flutter-media-session/v3.3/) for the media declaration and optional cold start. See **Android Permission Minimization** in the same step to check for unused manifest permissions.

## iOS

For background playback and remote commands, add the `audio` background mode to `ios/Runner/Info.plist`:

```xml
<key>UIBackgroundModes</key>
<array>
    <string>audio</string>
</array>
```

## macOS

For HTTP or HTTPS playback in a sandboxed app, enable outgoing network access in the applicable `macos/Runner/*.entitlements` files:

```xml
<key>com.apple.security.network.client</key>
<true/>
```

Standard media controls require no additional setup.

## Windows

Call `activate()` after Flutter creates the main window. See [Windows Setup](Windows-Setup) to configure the app identity shown in SMTC.

## Linux

On Debian or Ubuntu, install the Flutter Linux build dependencies if they are missing:

```bash
sudo apt-get install -y clang cmake ninja-build pkg-config libgtk-3-dev
```

The plugin registers the MPRIS player on the D-Bus session bus when activated.

## Web

Standard media controls require no additional setup.
