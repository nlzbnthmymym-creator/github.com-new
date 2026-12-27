# Arena Clash
Needs Node 20+, JDK 21 and Android Studio (Android SDK).

    npm install
    npm run dev           # play in the browser
    npm run android:add   # once: creates android/ and sets landscape
    npm run apk           # Windows
    # macOS / Linux: npm run build && npx cap sync android && cd android && ./gradlew assembleDebug

APK: android/app/build/outputs/apk/debug/app-debug.apk
