# Northstar: your private, offline finance app

## On your computer (works today)
1. Download this folder (or `northstar-app.zip` and unzip it).
2. Double-click `index.html`. It opens in your browser with no internet needed.
3. Click **Import data file** and pick `my-starting-data.json` (your spreadsheet's numbers, already loaded).
4. Optional: Settings → **Set a passcode** to encrypt your data on this device.

Bookmark the page. Your data is saved inside that browser on that computer only.

## Hosted version with sync (phone + computer)
The app code is hosted on GitHub Pages (code only, no data). Sign-in and sync use your own Firebase project:
- Settings → **Sync between devices** → sign in with the same email on every device.
- Data is stored in Firestore at `users/{your uid}/data/state`; rules allow only your login to read it.
- Set a passcode and the synced copy is AES-256 encrypted on your device before upload (end to end).
- Works offline; changes upload when you're back online. If two devices edit while offline, the latest save wins.
- On iPhone: open the link in Safari → Share → **Add to Home Screen**. Android Chrome: ⋮ → Install app.
- Optional hardening: after creating your account, Firebase → Authentication → Settings → User actions → turn off "Enable create (sign-up)".

## Backups
Settings → **Export backup** any time. **Import backup** replaces that device's data (and syncs it).

## Files
- `index.html` the whole app (no trackers; a security policy only allows calls to Google's Firebase APIs for your sync)
- `my-starting-data.json` your data from the spreadsheet (keep it private)
- `firebase.js` (bundled Firebase SDK) and `firebase-config.js` (your project's public config)
- `manifest.webmanifest`, `sw.js`, `icon*` make it installable and offline on a phone
