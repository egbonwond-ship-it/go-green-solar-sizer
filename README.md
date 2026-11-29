# Go-Green Solar Sizer — iPhone & Android app

This folder holds the native app project for **Go-Green Solar Sizer**. It uses [Capacitor 8](https://capacitorjs.com).
The app runs fully offline, because the fonts, logo and calculations are all inside it. Studies are saved on the phone.

- App name: **Go-Green Solar Sizer**
- Bundle / package ID: `com.gogreentechnologies.solarsizer`. This ID can't be changed after the first store upload.
- Version: 1.0.0 (build 1)

| Folder | What it is |
|---|---|
| `www/` | The app itself (`index.html`, fonts) |
| `android/` | Android Studio project (Play Store) |
| `ios/` | Xcode project (App Store) |
| `assets/` | Source icon and splash images. The finished icons are already generated into `android/` and `ios/`. |

## 0. One-time setup on the Mac

1. Install **Node.js 22 LTS** from nodejs.org.
2. Install **Xcode** from the Mac App Store (for iPhone).
3. Install **Android Studio** from developer.android.com/studio (for Android).
4. In Terminal, inside this folder, run:

```bash
npm install
npx cap sync
```

## 1. Developer accounts (in the company's name)

| Store | Where | Cost | Notes |
|---|---|---|---|
| Apple App Store | developer.apple.com/programs/enroll | US$99 per year | Enrol as an **Organization** to show "Go-Greentechnologies" as the seller. This needs a free D-U-N-S number for the company, which can take 1–2 weeks. |
| Google Play | play.google.com/console/signup | US$25 once | Pick an **Organization** account. A new *personal* account must first run a closed test with at least 12 testers for 14 days before it can publish to everyone. |

## 2. Build for Android (Play Store)

1. Run `npx cap open android`. This opens Android Studio. Wait for Gradle to finish syncing.
2. To test, plug in an Android phone with USB debugging on and press **Run ▶**.
3. For the store: go to **Build → Generate Signed App Bundle / APK → Android App Bundle**.
   - Create a new keystore and keep the `.jks` file and its passwords safe. **If you lose them, you can never update the app.**
   - Choose `release`. The output is `android/app/release/app-release.aab`.
4. In Play Console: **Create app** → upload the `.aab` under **Testing → Internal testing** first, then **Production**.

## 3. Build for iPhone (App Store)

1. Run `npx cap open ios`. This opens Xcode.
2. Click **App** in the left panel → **Signing & Capabilities**, then pick your Apple Developer **Team**.
3. To test, plug in an iPhone, select it at the top of Xcode and press **Run ▶**.
4. For the store: set the device to **Any iOS Device**, then go to **Product → Archive** → **Distribute App → App Store Connect → Upload**.
5. In App Store Connect (appstoreconnect.apple.com): create the app with the same bundle ID, fill in the listing, pick the uploaded build and **Submit for Review**. TestFlight lets you test it first.

## 3b. Release builds in the cloud (no Mac needed)

The workflow **Store release builds** (`.github/workflows/store-release.yml`) builds the store files on GitHub. Run it from the repo's **Actions** tab, then **Run workflow**. Each part builds only when its secrets exist. Add the secrets under **Settings → Secrets and variables → Actions**.

**Android (signed `.aab`)**

| Secret | What it is |
|---|---|
| `ANDROID_KEYSTORE_B64` | Upload keystore (`.jks`) encoded as base64. To make one, run `keytool -genkeypair -keystore upload.jks -alias upload -keyalg RSA -keysize 2048 -validity 10000`, then `base64 -i upload.jks`. |
| `ANDROID_KEYSTORE_PASSWORD` | The keystore password. |
| `PLAY_SERVICE_ACCOUNT_JSON` | Optional, for automatic upload. This is a Play Console service account (Setup → API access) with "Release" permission. |

Turn on **Play App Signing** when you create the app. Google then keeps the real app key, and a lost upload key can be reset by Play support.

**iPhone (`.ipa` + TestFlight upload)**

| Secret | What it is |
|---|---|
| `APPLE_TEAM_ID` | 10-character Team ID (developer.apple.com → Membership). |
| `IOS_DIST_CERT_P12_B64` / `IOS_DIST_CERT_PASSWORD` | Apple Distribution certificate exported as `.p12` (base64) and its password. |
| `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_KEY_P8_B64` | App Store Connect API key (Users and Access → Integrations → App Store Connect API, role "App Manager"). The `.p8` file is encoded as base64. |

The first upload of each app still has to be created by hand in the store console. Use the bundle ID `com.gogreentechnologies.solarsizer`.

## 4. Updating the app later

1. Replace `www/index.html` with the new version.
2. Raise the version number:
   - Android: `versionCode` / `versionName` in `android/app/build.gradle`
   - iOS: **Version / Build** in Xcode → App → General
3. Run `npx cap sync`, then build and upload again (steps 2 and 3 above).

To change the icon or splash, edit `assets/` and run `npm run assets`.

## 5. Store listing (draft — edit as you like)

**Name:** Go-Green Solar Sizer
**Subtitle (iOS, 30 chars):** Solar sizing, quotes & payback
**Price:** **Free**. There are no in-app purchases, no ads and no subscriptions.
- App Store Connect: go to Pricing and Availability, set the price to **USD 0 (Free)**, and select all countries (or Nigeria + any others you want).
- Play Console: go to Monetize → Products → App pricing and choose **Free**. Note: once a Play app is published as Free, it can't be changed to paid.
**Age rating:** 4+ (Apple) / Everyone (Play). Complete the content rating questionnaire with "no" to every item.
**Category:** Business (secondary: Utilities)
**Short description (Play, 80 chars):** Size solar systems, check the design, quote in naira and show client payback.

**Full description:**
> Go-Green Solar Sizer is the field tool used by Go-Greentechnologies engineers to design off-grid, hybrid, on-grid and backup solar systems.
>
> • Load list with appliance library, duty factor and motor start-up surge
> • Solar resource by city, temperature-corrected losses and performance ratio
> • PV array sizing with automatic string configuration (series × parallel) checked against your MPPT
> • Battery bank sizing for lithium (LiFePO4), AGM, GEL and flooded lead-acid
> • Inverter and charge controller selection with surge checks
> • Cable sizes, voltage drop and protection ratings
> • Pro Check: every check in one list, with what to fix
> • Quote and margin in naira (₦), VAT, client payback against generator fuel or grid tariff
> • Client report to share on WhatsApp or email, plus an installation-day checklist
>
> Works offline. Your studies stay on your phone.

**Keywords (iOS):** solar,inverter,battery,sizing,PV,off-grid,Nigeria,installer,quote,lithium

**Screenshots needed:**
- iPhone 6.9" (1320×2868) and 6.5" (1284×2778): 3–10 each
- Android phone: 2–8
- Play feature graphic: 1024×500

Take them from the running app with the sample study.

**Data safety / App Privacy:** the app collects **no data**. Everything stays on the device. There is no account, no analytics and no network calls. Answer "No data collected" in both stores.

**Privacy policy:** both stores require a public link. Post the text below on go-greentechnologies.com/privacy (or any public page):

> *Go-Green Solar Sizer privacy policy.* Go-Green Solar Sizer does not collect, store on any server, or share personal data. Client details and studies you enter are saved only on your own device and are removed when you delete the app. When you choose to share a report, it is sent through the app you pick (for example WhatsApp or email) under that app's own policy. Contact: info@go-greentechnologies.com.

## Notes

- Apple sometimes rejects apps that are "just a website". This app is fully offline, with native share and real tools, which usually passes. If a reviewer asks, describe it as a professional engineering calculator for the company's installers.
- Sun-hour values for Nigerian cities are estimates and are labelled that way in the app. Check projects in PVGIS.

## Web version on Azure Static Web Apps

The `www/` folder is also a complete web app (installable, works offline after the first visit).
It includes `staticwebapp.config.json`, `manifest.webmanifest` and `sw.js`.

Create it once in the Azure portal: **Create a resource → Static Web App**
- Plan: **Free**
- Source: **GitHub** → this repository, branch `main`
- Build presets: **Custom** → App location `/www`, API location *(empty)*, Output location *(empty)*

Azure then adds its own deploy workflow to this repo, and every push to `main` redeploys.
