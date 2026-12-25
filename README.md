# JARVIS AI — Android starter project

This is the first Android prototype for the requested JARVIS AI app.

## Included
- Iron-Man-inspired dark blue interface
- Chat screen and message bubbles
- Android speech recognition input (Hindi locale)
- Android text-to-speech replies
- Owner control dialog (prototype PIN: `1234`)

## Important limitations
- This is a UI/interaction prototype, **not a finished AI assistant**.
- Chat replies are demo responses. No AI provider is connected yet.
- Image, video, music/audio generation and internet search are not implemented yet.
- The owner PIN is demo-only and is not production-grade authentication.
- Do not put secret AI API keys in an Android app. A secure backend is required.

## Build an APK
1. Open this folder in Android Studio (current stable version).
2. Let Gradle sync and install the Android SDK Platform 35 if prompted.
3. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. The debug APK is normally created at `app/build/outputs/apk/debug/app-debug.apk`.

## Next development step
Add a small secure backend that stores provider API keys server-side, then connect chat, image generation, speech, and video/audio generation services. Add real owner sign-in and server-side permissions before public release. 
