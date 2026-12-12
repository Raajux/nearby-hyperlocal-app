NEARBY / HYPERLOCAL ANDROID PROJECT

This project wraps the supplied hyperlocal.html in an Android WebView.
It enables JavaScript and DOM storage so the existing app features and localStorage work offline.

BUILD APK
1. Install Android Studio on a computer.
2. Open this folder (the folder containing settings.gradle) in Android Studio.
3. Allow Gradle sync and install the Android SDK Platform 35 if prompted.
4. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Find the APK at app/build/outputs/apk/debug/app-debug.apk.
6. Transfer the APK to your Android phone and install it. You may need to allow installation from that file manager.

NOTES
- The current HTML app uses mock order placement; no real payment, delivery, or server backend is connected.
- Store/product data is stored locally on the device in WebView storage.
- This is an Android Studio source project, not a precompiled APK. An Android SDK/Gradle build environment is required to produce the APK.
