# Belief

A small, private app for filtering beliefs by area of life. Write an old belief, open it, and set it beside a new one. For each side, keep signs it is true or not true, emotions, when it started, and what happens if you keep it or let it go. Dictation works in English and Arabic.

Everything is saved in your own browser (localStorage). There is no server and no account.

## Run locally
Open `index.html` in a browser. For install and offline support, serve the folder over http, for example `python3 -m http.server`, then visit http://localhost:8000.

## Put it on GitHub Pages
1. Create a new repository on GitHub, for example `belief`.
2. Upload every file in this folder, (no folders needed).
3. In the repository, open Settings, then Pages. Under Build and deployment choose Deploy from a branch, pick `main` and `/ (root)`, and save.
4. After a minute your app is live at `https://YOUR-USERNAME.github.io/belief/`.
5. On your phone, open that link and choose Add to Home Screen to install it like an app.

## Files
- `index.html`: the whole app
- `manifest.webmanifest`: name, colors and icons for installing
- `sw.js`: lets the app open offline
- `icon-192.png`, `icon-512.png`, `icon.svg`: app icons
