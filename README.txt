MY 48 LECTURE TRACKER — INSTALLABLE WEB APP

This is a Progressive Web App (PWA) package. It can be installed on Android
from Chrome after it is hosted on an HTTPS website. Opening index.html as a
local file will NOT show the Install/Add to Home Screen option.

Easiest publishing route (requires your own GitHub account):
1. Sign in to GitHub and create a new PUBLIC repository.
2. Upload all files in this folder (index.html, manifest.json, sw.js,
   icon-192.png, icon-512.png) to the repository root.
3. Open repository Settings -> Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Choose branch "main" and folder "/ (root)", then Save.
6. Wait for GitHub Pages to publish the HTTPS site.
7. Open the published https://...github.io/... address in Chrome on Android.
8. Chrome menu (three dots) -> Install app / Add to Home screen.

Progress is saved in browser storage on that phone. Use Download backup in
the tracker before clearing browser data or changing phones.
