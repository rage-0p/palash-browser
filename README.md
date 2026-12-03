# Palash

A quiet, lightweight browser for macOS, Android, and Windows x64. Palash keeps a minimal browsing interface around the system web engine.

## Downloads

| Platform | Download |
| --- | --- |
| macOS, Apple silicon | [Palash for Mac](release/Palash.app) |
| Android | [Palash APK](release/Palash-Android.apk) |
| Windows x64 | [Palash EXE](release/Palash-Windows-x64.exe) |

The Mac app uses Apple's **WebKit** through WKWebView. The Android app uses Android System WebView, based on **Chromium**. The Windows x64 app uses **Microsoft Edge WebView2**, also based on Chromium. Their security updates come through the corresponding operating system or runtime.

Palash stores no browsing history list and sends no Palash telemetry or analytics. It saves open tabs, including page URLs and titles, so it can restore them on the next launch. Bookmarks are stored on the device.

Websites can store cookies, sign-in sessions, local storage, and cached files through the browser engine. Websites receive the data needed to provide the page or search you request. Services such as YouTube may save watch or activity history to your account according to its settings. Those are website or account records, not a Palash browsing history list.

## Build status

- The macOS app is built for Apple silicon and locally signed for development.
- The Android APK uses a development signing key.
- The Windows x64 EXE is unsigned and requires Microsoft Edge WebView2 Runtime.

## License and attribution

Palash's interface and artwork are project-specific. The Windows build embeds the `webview` project, distributed under MIT. See [third-party notices](THIRD_PARTY_NOTICES.md).
