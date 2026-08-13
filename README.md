# Customer Service Manager — Android app

This wraps your deployed Google Apps Script web app in a native Android
shell (a WebView), so it installs and feels like a real app on the phone.
It always needs internet — the actual app logic still runs on Google's
servers, exactly as it does in the browser now.

## 1. One required edit

Open `app/src/main/java/com/eratraveller/csmanager/MainActivity.kt` and
replace the placeholder URL with your real deployed web app URL:

```kotlin
private val appUrl = "https://script.google.com/macros/s/YOUR_DEPLOYMENT_ID/exec"
```

Get this from the Apps Script editor: **Deploy → Manage deployments** →
copy the URL ending in `/exec`.

**Important:** that deployment must be set to **Execute as: Me** and
**Who has access: Anyone** — otherwise Android's WebView will hit a Google
sign-in wall instead of loading straight to your app's own login screen.

## 2. Get the compiled APK — no Android Studio needed

This project includes a GitHub Actions workflow that builds the APK for
you automatically, for free, using GitHub's own servers:

1. Create a new **GitHub repository** and push this whole folder to it.
2. Go to the repo's **Actions** tab — a "Build APK" run starts automatically.
3. When it finishes (a few minutes), open the run → scroll to **Artifacts**
   → download `customer-service-manager-debug-apk`.
4. Unzip it — you'll have `app-debug.apk`. Transfer that file to an Android
   phone (email it to yourself, Google Drive, USB, etc.) and tap it to
   install. You may need to allow "Install unknown apps" for whichever app
   you used to open the file (Settings → Apps → Special access).

No Google Play Store, no signing, no local setup required for this.

## 3. Alternative: build locally in Android Studio

If you'd rather build it yourself:
1. Install [Android Studio](https://developer.android.com/studio).
2. **File → Open** → select this project folder.
3. Let it sync (downloads dependencies — needs internet).
4. **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. Find the APK under `app/build/outputs/apk/debug/`.

## 4. Customizing

- **App name:** `app/src/main/res/values/strings.xml`
- **App icon:** replace the PNGs in `app/src/main/res/mipmap-*/` (a simple
  placeholder icon is included — swap in your own logo at the same
  filenames and sizes: 48/72/96/144/192px)
- **Package/app ID:** `com.eratraveller.csmanager` in
  `app/build.gradle.kts` and `AndroidManifest.xml` — change this to your
  own reverse-domain ID before publishing anywhere

## 5. Publishing to the Play Store (optional, later)

This build is a **debug APK** — perfect for installing directly on your
own phones or handing to a small team, but the Play Store requires a
**signed release build** with your own keystore. That's a separate step
involving generating a signing key and a release build type — let me know
if you want to go that route and I'll set it up.
