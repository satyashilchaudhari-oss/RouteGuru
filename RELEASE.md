# Production release guide

This builds a **signed release APK** (install on any Android phone) and a **signed AAB** (what Google Play takes). Everything runs in GitHub Actions, so you do not need Android Studio.

The app targets **Android 16 (API 36)**, which Google Play requires for new apps and updates from Aug 31, 2026.

## One-time setup

1. Create a **private** GitHub repository and upload this whole folder (keep the `.github` folder).
2. **Actions** tab > **Create signing key (run once)** > **Run workflow**.
3. When it finishes, open the run and download the artifact **signing-key-DOWNLOAD-AND-DELETE**. Unzip it.
   - Open `ADD-THESE-SECRETS.txt`. In the repo go to **Settings > Secrets and variables > Actions > New repository secret** and create the four secrets it lists: `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`.
   - Save `routeguru-release.jks` and the text file in a password manager, then delete the artifact from the run page. Never share or commit them.

## Build the production files (every release)

1. **Actions** tab > **Release build (signed APK + AAB)** > **Run workflow**. (Pushing a tag like `v1.0.1` also triggers it.)
2. When it finishes, download:
   - **RouteGuru-release-APK**: unzip, copy `app-release.apk` to a phone, open it, allow "Install unknown apps" when asked. The workflow already verified its signature.
   - **RouteGuru-release-AAB**: this is the file for Google Play.

Each run uses its run number as `versionCode`, so every upload is higher than the last. To change the visible version, edit `versionName` in `app/build.gradle` (or pass `-Pvn=1.2.0`).

## Publishing on Google Play

1. Create a Google Play developer account (one-time registration fee) at https://play.google.com/console.
2. Create the app, then upload the **.aab** to a testing track first. When Play asks, accept **Play App Signing**; your key then acts as the upload key, which Google can reset if you ever lose it.
3. Fill in the store listing, content rating and **Data safety** form, and add a **privacy policy URL**. Be accurate: trip details you type are sent to Anthropic (and to Google if you add a Google key), and "Use my location" sends coordinates to OpenStreetMap to get a place name.
4. Play may require testing with a number of testers before production access for new personal accounts. Check the current rules in Play Console.

## Before you release this to the public: the API key question

Today each user types **their own** Anthropic key into the app. That is fine for you, family or a small group, but it is not what ordinary Play Store users expect, and many will not have a key.

For a public app the usual design is a small **server (proxy)** that holds *your* Anthropic key, checks who is calling, applies rate limits and a spending cap, and forwards requests. Never put your key inside the app or APK: anything in an APK can be extracted. Ask me and I can build that proxy (for example as a Cloudflare Worker) and switch the app to use it.

## If the build fails

Open the failed run, expand the red step and copy the error text to me. This project was set up and checked without access to the Android SDK, so a first build may need one small fix.
