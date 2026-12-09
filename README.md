# KinConnect

Consent-based family location app (parents & kids). Live family map, place alerts,
SOS, family chat & calls, transparent parental controls, Drive Mode, and voice "Find [name]".

This repo wraps the KinConnect front-end (`app/src/main/assets/index.html`) in a native
Android WebView shell and builds an installable APK automatically on GitHub.

## One app, two roles
There is a single APK. On first launch each person picks their role:
- **Parent / Guardian** — full access (both husband and wife are equal guardians).
- **Family member** — shares & sees location, no control over kids' settings.
- **Child** — managed account (location + screen-time/app limits visible to them).

So the **same `KinConnect.apk` installs on the parents' phones and the kids' phones.**

## Get the APK
Every push to `main` triggers a build. When it finishes:
1. Open the repo's **Releases** page on the phone's browser.
2. Download **KinConnect.apk**.
3. Open it and allow "install from unknown sources" when prompted.

(You can also grab it from the **Actions** run → Artifacts → `KinConnect-apk`.)

## Build locally (optional)
Requires Android Studio or the Android SDK:
```
./gradlew assembleDebug
# → app/build/outputs/apk/debug/app-debug.apk
```

## Notes
- This is the **demo build**: the UI runs with sample data. Live GPS, messaging,
  calls, and controls need a backend (Firebase) + subscriptions (RevenueCat) wired in
  — that's the next phase.
- Debug APK is signed with the debug key, which is fine for sideloading to family
  phones. For Google Play you'd upload a signed release build (AAB).
