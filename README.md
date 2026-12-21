# Lift board

A phone workout tracker for the Workout Routine Google Sheet. Pick a day, log sets with weight and reps, swap lifts, keep extras, log incline walks and see progress. Everything reads from and saves to the sheet.

## Files

- `index.html`: the whole app
- `config.js`: your Google client ID and sheet ID
- `manifest.webmanifest`, `sw.js`, icons: let it install to the home screen and open offline

## One-time setup

1. **GitHub Pages:** repo **Settings → Pages → Deploy from a branch**, pick the branch with these files and `/ (root)`, then Save. The app's address is shown there once it's built.
2. **Google Cloud:** open the OAuth client in `config.js` (the same one the money board uses) under **APIs & Services → Credentials**.
   - Under **Authorized redirect URIs**, add the app's exact address from step 1, ending in `/`.
   - **Authorized JavaScript origins** needs only the domain part of that address. If the money board already works on the same GitHub Pages domain, it's already there.
3. On your iPhone, open the address in Safari, tap **Sign in with Google**, then **Share → Add to Home Screen**.

The sheet needs a tab named `Sheet1` (the program) and one named `Log` (logged sets).

## After an update

Bump `CACHE` in `sw.js` (for example `lifts-v2`) so phones that already installed the app pick up the new version.
