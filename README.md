# TripKhata – build the Android APK online (no Android Studio, no computer setup)

You need only a free GitHub account (https://github.com/signup).

## One-time setup
1. Log in to GitHub. Click **+ (top right) → New repository**. Name it `tripkhata`, keep it **Private**, click **Create repository**.
2. Unzip this folder on your computer.
3. In the new repository click **uploading an existing file**. Drag in **everything inside the unzipped folder**:
   `www` folder, `assets` folder, `debug.keystore`, `package.json`, `capacitor.config.json`, `.gitignore`, and the `.github` folder.
   Click **Commit changes**.
4. **If the `.github` folder did not upload** (hidden folders are sometimes skipped):
   click **Add file → Create new file**, type this exact name:
   `.github/workflows/build-apk.yml`
   then open `build-apk.yml` from this folder in any text editor, copy everything, paste it into GitHub and click **Commit changes**.

## Build the APK
1. Open the **Actions** tab of your repository. If GitHub asks, click **I understand my workflows, enable them**.
2. Click **Build TripKhata APK** (left) → **Run workflow** → **Run workflow**. (It also runs by itself every time you upload a change.)
3. Wait about 5–10 minutes until the run shows a green tick.
4. Click the finished run, scroll to **Artifacts**, download **TripKhata-APK** (a zip). Unzip it: `app-debug.apk` is your app.
5. Send `app-debug.apk` to your phone and open it. Allow **Install unknown apps** if Android asks.

## When you change the app
Replace `www/index.html` in the repository (open it → pencil/trash icon, or **Add file → Upload files**), commit, and the APK is rebuilt automatically.

## If the build shows a red cross
Open the run, click the red step and copy its last 30 lines to Claude — the fix is usually one line.

## Notes
- The APK is signed with a debug key: fine for installing on your own phone and sharing with friends. Google Play needs a release key (ask Claude).
- `debug.keystore` is a fixed signing key included so every build is signed the same way. This lets a new APK install over the old one and keep your trips. Do not delete it from the repository.
- Backup autosave goes to `Documents/TripKhata/TripKhata_backup.json`. Download backup / Save as PDF save there too and open the share menu.
