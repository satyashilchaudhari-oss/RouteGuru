# RouteGuru

An AI trip planner. You enter a start, a destination, how you travel, who is coming and what you want planned. It returns route options, a day-by-day itinerary and hotels filtered to your budget and luxuries.

## What the app asks, in order

1. **Trip**: start, destination, travel mode (car, bike, train, bus, flight), departure date, number of days, route preferences, optional "must pass via".
2. **Travellers**: adults, kids (with ages), pace, interests, food preference.
3. **Stay**: budget tier, max price per room per night, minimum stars, rooms, amenities (pool, spa, breakfast, Wi-Fi, parking, gym, kid-friendly, pet-friendly, scenic view, shuttle, restaurant).
4. **What to plan**: *Route only*, *Route + Itinerary*, or *Route + Itinerary + Hotel bookings*.

Then you pick one of three route options. Hotels show up on the Hotels tab with live filters (price slider, stars, must-have amenities, sort) and buttons that open Booking.com, Agoda, Google or Google Maps for that exact hotel, with your dates, guests and kids' ages filled in. Trips are saved on the device.

## Project layout

```
web/index.html     the whole app (runs in any browser, and is bundled into the APK)
app/               Android shell: a WebView that loads web/index.html
.github/workflows/build-apk.yml   builds the APK in the cloud
gradlew, gradle/   Gradle wrapper (Gradle 8.9)
```

There is only one copy of the app (`web/index.html`); the Android build bundles it.

## Easiest: install it from Chrome (no APK, no Android Studio)

The `web/` folder is a complete installable web app (manifest, icons, offline support).

1. Put the contents of `web/` on any https host. The quickest is Netlify Drop: open https://app.netlify.com/drop and drag the folder (or a zip of it) onto the page. No account is needed to get a link; sign up free to claim it and remove the temporary password.
2. Open that link in Chrome on your Android phone.
3. Tap **Install app** on the home screen of the app (or Chrome's menu > *Install app* / *Add to Home screen*).

It then opens full-screen from its own icon. Planning needs internet; the app itself opens offline.

Want a real `.apk` file from that link? Paste the URL into https://www.pwabuilder.com, choose Android, and download the package. Install it by opening the file on the phone and allowing "Install unknown apps" for the app you opened it from.

## Production (signed) APK and Google Play

See **RELEASE.md**: a one-time "Create signing key" workflow, then a "Release build" workflow that produces a signed `.apk` (install on phones) and a signed `.aab` (upload to Google Play). The app targets Android 16 (API 36), as Google Play now requires.

## Get a quick test APK from this project (pick one)

### A. GitHub Actions: no Android Studio needed
1. Create a new GitHub repository and upload everything in this folder (keep the `.github` folder).
2. Open the **Actions** tab, choose **Build Android APK**, and click **Run workflow** (it also runs on every push to `main`).
3. When it finishes (about 5 minutes), open the run and download the **RouteGuru-APK** artifact. Unzip it and you have `app-debug.apk`.
4. Copy it to your phone and open it. Android will ask you to allow installing from that source (Settings > Install unknown apps).

### B. Android Studio
Open this folder in Android Studio (Koala or newer, JDK 17), let it sync, then **Build > Build APK(s)**. The file is at `app/build/outputs/apk/debug/app-debug.apk`.

### C. Command line
```
./gradlew assembleDebug
```
Needs the Android SDK (platform 34) and JDK 17.

The debug APK is signed with a debug key, which is fine for installing on your own phone. For the Play Store you would create a release keystore and build a signed bundle (`./gradlew bundleRelease`).

## First run: add your keys

Open the app and tap the gear icon.

- **Anthropic API key (required).** Create one at console.anthropic.com. It is stored only on your device and used only to call Anthropic. Usage is billed to your Anthropic account. No key is compiled into the APK.
- **Model.** Defaults to `claude-sonnet-5-5`; change it here if you prefer another model.
- **Google Maps key (optional).** Without it, place search uses OpenStreetMap and maps use Google's free embed. With it, search uses Google Places and maps use the Maps Embed API. In Google Cloud, enable **Places API (New)** and **Maps Embed API**, and restrict the key to those APIs.

## Trying it without keys, and testing your keys

- **Demo mode.** In Settings, switch on *Demo mode*, or tap *Try Demo mode* on the home screen. Every screen works with clearly labelled sample data: no keys, no internet calls, no cost. Hotel names are marked "(sample)". Use it to try the flow, the filters and the layout.
- **Test Anthropic key.** Settings > *Test Anthropic key* makes a tiny request and tells you if the key is accepted.
- **Test Google key.** Settings > *Test Google key* checks the Places API and shows a small Maps Embed preview. If you see a map of Pune, the Embed API is enabled too.
- Anthropic does not offer special "test" keys; use a normal key, and set a spending limit in the Anthropic console if you want a cap. Never share keys in chat or commit them to GitHub. They are typed into the app and stay on the device.

## Good to know

- Routes, hotels, ratings and prices come from the AI and are estimates. Hotel buttons search for the real property and your dates; confirm availability and price on the booking site.
- "Use my location" sends your coordinates to OpenStreetMap's Nominatim to get a place name.
- Planning needs an internet connection. Saved trips can be reopened offline.
- A long trip (10+ days) takes longer to generate; if a response is cut off the app says so and you can retry with fewer days.
