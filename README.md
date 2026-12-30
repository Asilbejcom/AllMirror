# AppMirror Studio

Android WebView wrapper for the AppMirror Studio HTML prototype.

## Build APK on GitHub
1. Create a GitHub repository and upload all files from this project.
2. GitHub Actions installs Gradle automatically; no wrapper file is required.
3. Open **Actions** → **Build AppMirror APK** → **Run workflow**.
4. Download `AppMirror-Studio-debug-apk` from the completed workflow artifacts.

## Important limitations
- This is a prototype shell around the HTML editor.
- Android can list launchable apps through a native bridge, but the current HTML demo does not yet call that bridge.
- It does not copy another app's private code, data, server, or protected features, and does not automatically create a functionally identical clone.
- APK export of user-created projects is not implemented yet.
- The APK produced by the workflow is a debug build, not a Play Store release.

