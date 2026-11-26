# Phone Apps

The book also comes as an app for **Android** and **iPhone**, called **Math-Physics-Chemistry-and-Statistics**. It's the same book as the website, but packaged so that it runs fully offline from the app itself. It follows your light or dark setting, including the status bar, and Android's Back button steps back through the pages you've visited.

> The apps aren't in the Play Store or App Store yet. For now you build them from source, as described below. The website works on any phone browser with no install.

The apps are built with [Capacitor](https://capacitorjs.com/), which wraps the built website (`dist/`). The native projects are in `android/` and `ios/`, and the settings are in `capacitor.config.ts`. App ID: `io.github.garyleebairdjrcmyk.formulabook`.

## Android

You need Node.js 20+, a JDK (21 works), and the Android SDK (set `ANDROID_HOME`).

```bash
npm install
npm run build              # build the website into dist/
npx cap sync android       # copy it into the Android project
cd android && ./gradlew assembleDebug
```

The APK is written to `android/app/build/outputs/apk/debug/app-debug.apk`.

**Install it on your phone:** turn on *Developer options → USB debugging*, plug the phone in, accept the prompt on the phone, then run:

```bash
adb install -r android/app/build/outputs/apk/debug/app-debug.apk
```

Or open the `android/` folder in Android Studio and press Run.

## iPhone

This needs a Mac with Xcode.

```bash
npm install
npm run build
npx cap sync ios
npx cap open ios           # opens the project in Xcode
```

In Xcode, pick your team under *Signing & Capabilities*, choose your iPhone, and press Run.

## After changing the book

Every change to the website needs a rebuild and a sync before the app picks it up:

```bash
npm run build && npx cap sync
```
