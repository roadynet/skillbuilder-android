# SkillBuilder Android

Native Android wrapper for the SkillBuilder production app.

The app opens the live SkillBuilder installation in a hardened WebView and keeps login sessions, back navigation, downloads, and offline handling inside a small Android package. It exists as the mobile companion to the Symfony SkillBuilder platform at `sb.mcmonaco.de`.

## App

- Package: `de.mcmonaco.skillbuilder`
- App name: `SkillBuilder`
- Server: `https://sb.mcmonaco.de`
- Minimum Android: 6.0

## Portfolio scope

- Hardened WebView shell for a production Symfony app
- Local offline screen instead of a blank browser error
- Back navigation and download handling inside the Android package
- Small Java/Gradle codebase intended as a companion project, not a standalone product

## Build

Use Android Studio or run:

```powershell
$env:JAVA_HOME='C:\Program Files\Android\Android Studio\jbr'
$env:PATH="$env:JAVA_HOME\bin;$env:PATH"
.\gradlew.bat assembleDebug
```

The debug APK is created at:

```text
app/build/outputs/apk/debug/app-debug.apk
```

## License

MIT
