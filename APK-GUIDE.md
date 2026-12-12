# habits. — Android APK (fully offline)

The Android app is the same app packed into an APK with **Capacitor**. Everything runs on
the phone — no server, no internet needed:

| Feature | Offline in the APK |
| --- | --- |
| ID-pass login | ✅ verified inside the app (HMAC, unique per user) |
| Habits, check-ins, streaks, XP, levels | ✅ stored on the phone (IndexedDB), separate per ID-pass |
| Penalty quests | ✅ generated on the phone every day |
| Focus timer + sounds | ✅ |
| Wake-up alarm + missions | ✅ rings in the app, and as an exact notification when the app is closed |
| Notifications (quotes, 8 PM pending-habit reminder) | ✅ Android local notifications |
| Notebook with gallery photos | ✅ |
| Measurements, Grid, Player, arcs, themes | ✅ |
| Backup / restore | ✅ backup is shared as a file (save to Files / Drive / WhatsApp) |
| Focus Island | ✅ **Auto = only on punch-hole camera phones** (hidden on waterdrop / notch phones). You → Focus Island → Auto / Always / Off |

## Build the APK on GitHub (no Android Studio needed)

1. Create a new GitHub repository and push **all** project files
   (including `android/`, `scripts/`, `.github/`, `package-lock.json`).
2. Open the repo → **Actions** tab → **Build Android APK**. It runs automatically on every
   push to `main` (or press **Run workflow**).
3. When it finishes (≈ 5–8 min) open the run → **Artifacts** → download **habits-apk** →
   unzip → install `habits.apk` on your phone (allow "install unknown apps").
4. Want a download link? Push a tag:
   `git tag v1.0.0 && git push origin v1.0.0` → the APK is attached to a GitHub **Release**.

## ❗ Build failed on GitHub? (common causes)

| Message in the GitHub log | Why | Fix |
| --- | --- | --- |
| Old files found (they were renamed to *.api.ts) | Old files from a previous upload are still in the repo | Delete the listed files on GitHub (or re-create the repo with the new files) |
| `DATABASE_URL is required` | An old/other workflow ran the **website** build | Fixed in the code — on GitHub `npm run build` now makes the offline APK bundle. Still: use the workflow below. |
| `The Capacitor CLI requires NodeJS >=24.0.0` | Workflow uses Node 18/20/22 | Use **Node 24** (`actions/setup-node` → `node-version: 24`) |
| `invalid source release: 21` / Java errors | Workflow uses Java 17 | Use **Java 21** (`actions/setup-java` → `java-version: "21"`) |
| `Error: Can't resolve 'tailwindcss'` (build still says ✓ / continues) | Harmless Tailwind log line | Ignore it — the build succeeds and the styles are complete |
| `Could not find the web assets directory: ./out` | Web bundle was not built before `cap sync` | Run `node scripts/build-apk.mjs` (or `npm run build` on GitHub) before `npx cap sync android` |

**Use exactly one workflow:** keep only `.github/workflows/android-apk.yml` and delete any
other file in `.github/workflows/`.

If the `.github` folder did not upload (it is a hidden folder), create it on GitHub:
**Add file → Create new file**, name it `.github/workflows/android-apk.yml`, paste the text
below and **Commit**:

```yaml
name: Build Android APK

on:
  push:
    branches: [main, master]
    tags: ["v*"]
  workflow_dispatch:

permissions:
  contents: write

jobs:
  apk:
    name: Offline APK
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Node 24 (required by Capacitor 9)
        uses: actions/setup-node@v4
        with:
          node-version: 24
          cache: npm

      - name: Set up Java 21
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "21"

      - name: Set up Android SDK
        uses: android-actions/setup-android@v3

      - name: Install dependencies
        run: npm ci

      - name: Build the offline web app (out/)
        run: node scripts/build-apk.mjs

      - name: Copy it into the Android project
        run: npx cap sync android

      - name: Build APK
        working-directory: android
        run: |
          chmod +x gradlew
          ./gradlew assembleDebug --no-daemon --stacktrace

      - name: Name the APK
        run: cp android/app/build/outputs/apk/debug/app-debug.apk habits.apk

      - name: Upload APK (Actions → this run → Artifacts)
        uses: actions/upload-artifact@v4
        with:
          name: habits-apk
          path: habits.apk
          retention-days: 30

      - name: Attach APK to a GitHub Release (only for tags like v1.0.0)
        if: startsWith(github.ref, 'refs/tags/v')
        uses: softprops/action-gh-release@v2
        with:
          files: habits.apk
```

## First launch

- Log in with an ID-pass. IDs look like `H-7KX2-QM4P`, passwords like `AB2CD-EF3GH`.
- `T-…` Day Trial (1 day) · `H-…` Hunter Pass (30 days) · `M-…` Monarch Pass (lifetime) ·
  `A-…` Admin (lifetime + can create passes in You → Admin).
- The pass timer starts at the first login on the phone.
- Allow notifications when asked (needed for the alarm and reminders).

## Notes

- Data lives on the phone. Uninstalling the app deletes it — use **You → Backup data → Export** first.
- The APK built by the workflow is a debug-signed APK: perfect for installing/sharing directly.
  For the Play Store you need a release build signed with your own keystore.
- Change the icon/splash: edit `scripts/android-assets.mjs`, run `node scripts/android-assets.mjs`, commit.
- Local build (optional, needs Node 24, Java 21, Android SDK):
  `npm ci && node scripts/build-apk.mjs && npx cap sync android && cd android && ./gradlew assembleDebug`
