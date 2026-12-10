# Health Tracking App

A personal wellness tracker developed for the UCR CS205 final project. Log mood,
sleep, water, and exercise; review trends; and manage your data on web, Android,
and iOS.

**Live web app:** [ucr-f26-cs-205-project-base.vercel.app](https://ucr-f26-cs-205-project-base.vercel.app)

## Features

- **Mood tracking:** 1–5 ratings, optional notes and tags, daily and weekly
  charts, history, and a mood calendar.
- **Sleep tracking:** bedtime, wake time, duration, and sleep quality.
- **Water tracking:** log intake in ounces or milliliters and set a daily goal.
- **Exercise tracking:** log workout type and duration, review activity, and
  set an exercise goal.
- **Dashboard and statistics:** daily progress, streaks, date-filtered summaries,
  trends, mood extremes, and goal progress.
- **Insights:** Pearson correlations between mood and sleep, water, and exercise,
  plus mood averages by tag. Correlation indicates association, not causation.
- **Themes:** light, dark, and system appearance; preset color schemes and a
  custom accent color.
- **Data management:** validated JSON import/export and clearly labeled,
  removable simulated demo records.
- **Responsive and accessible interface:** mobile-friendly navigation, safe-area
  support, keyboard focus, and accessible charts.
- **Native apps:** Android and iOS shells built around the same React app with
  Capacitor.

## Technology

| Area | Tools |
| --- | --- |
| Web UI | React 18, Vite 5, Tailwind CSS 3 |
| Charts | Recharts |
| Native apps | Capacitor 7.6.11, Android Gradle project, Xcode project |
| Data | Browser `localStorage`; JSON file import/export |
| Tests | Node.js built-in test runner |

## Run the web app

Requirements: Node.js 18 or later and npm.

```bash
npm ci
npm run dev
```

Open the local URL printed by Vite (by default, `http://localhost:5173`). Create a
production build with `npm run build`.

## Automated tests

Run the regression suite with:

```bash
npm test
```

It covers tracker validation and calculations, calendar and statistics
boundaries, correlations, streaks, demo data, and JSON import/export integrity.

## Android emulator

The GitHub Actions workflow builds a **debug APK** when changes are pushed to
`main` and can also be started manually.

1. Open the repository’s [GitHub Actions](https://github.com/marcencarnacion/UCR-F26-CS205-Project-Base/actions) page and select a successful **Android Build** run.
2. Download the `health-tracking-app-apk` artifact and unzip it to find
   `app-debug.apk`.
3. Start an Android emulator and install the APK using Android Platform Tools:

   ```bash
   adb install app-debug.apk
   ```

4. Open **Health Tracking App** from the emulator’s app launcher.

The workflow artifact is a debug build for testing, not a Play Store release.

## iOS simulator

Requirements: Xcode 16.2 or later and CocoaPods available as `pod` on `PATH`.
From the repository root:

```bash
npm ci
npm run build
npx cap sync ios
npx cap open ios
```

In Xcode, select the **App** scheme and an iPhone simulator, then run. Simulator
builds do not require Apple Developer signing. To build from the command line:

```bash
xcodebuild -workspace ios/App/App.xcworkspace -scheme App \
  -destination 'platform=iOS Simulator,name=iPhone 16 Pro' \
  -derivedDataPath ios/App/DerivedData CODE_SIGNING_ALLOWED=NO build
```

After web changes, repeat `npm run build` and `npx cap sync ios`. If CocoaPods
reports a Unicode locale error, rerun sync with a UTF-8 locale:

```bash
LANG=en_US.UTF-8 LC_ALL=en_US.UTF-8 npx cap sync ios
```

Physical-device installation and distribution require Apple signing and
provisioning, which are not configured in this project.

## Data, privacy, and limitations

- Records and theme preferences are stored locally in browser `localStorage`;
  there is no account, backend, cloud backup, or device synchronization. Storage
  is not encrypted, can be cleared by the user or browser, and may be removed
  when a mobile app is uninstalled or its data is cleared.
- JSON exports are unencrypted and may contain sensitive wellness information.
  Store exported files privately. Import validates data and asks before replacing
  existing records.
- Demo entries are simulated, labeled as demo data, and can be removed without
  deleting personal records. Insights can include or exclude them; they are
  excluded from correlations by default.
- File-system access and automatic file saving vary by browser and WebView.
  Manual JSON import/export is available, but file-picker behavior should be
  checked on the target device.
- Correlations are descriptive, based on the app’s recorded and paired data;
  they do not establish cause and effect. The app is for personal tracking, not
  medical diagnosis or treatment.
- Emulator and simulator success does not guarantee behavior on every physical
  device. The project does not include signed mobile-store releases.

The latest full `npm audit` reports **3 development-dependency vulnerabilities**:
one moderate finding in esbuild (`0.21.5`, used through Vite `5.4.21`) and two
high findings in tar (`7.5.24`). The reported issues concern the development
server and archive extraction/resource handling. The production-only
`npm audit --omit=dev` reports zero vulnerabilities. No forced major dependency
upgrade has been applied; review compatible fixes before future development.

## Team contributions

Feature-level attribution below follows implementation commit authors in the
repository history; merge commits are not counted as separate contributions.

- **Marc Encarnacion:** dark mode, sleep/water/exercise tracking, mood calendar,
  demo data, statistics dashboard, custom themes, security and data-validation
  improvements, regression tests, mobile responsiveness and accessibility, and
  iOS integration.
- **Nashwaan:** mood notes and tags, correlation insights, streaks and goals,
  Android packaging, navigation and data-layer improvements, and dependency
  audit cleanup.
