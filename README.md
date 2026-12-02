# Daily Focus Tracker (PWA)

Files:
- index.html            the app (HTML, CSS, JS in one file)
- manifest.webmanifest  name, colors, icons, standalone mode
- sw.js                 service worker for offline use
- icons/                192px, 512px and maskable 512px icons

## Host it (must be served over HTTPS, or localhost)

GitHub Pages:
1. Create a repository and upload all files, keeping the icons/ folder.
2. Settings > Pages > Deploy from branch > main, folder /(root).
3. Open https://<your-user>.github.io/<repo>/

Netlify: drag the unzipped folder onto https://app.netlify.com/drop
Vercel:  run `npx vercel` inside the folder.

Test locally:  python3 -m http.server 8000   then open http://localhost:8000

## Install
- Chrome / Edge (desktop, Android): click "Install app" in the page or the install icon in the address bar.
- iPhone / iPad (Safari): Share > Add to Home Screen.

## Updating
After editing any file, change CACHE_VERSION in sw.js (for example to "focus-tracker-v2")
so installed copies pick up the new version.

## Data
Tasks live in the browser's localStorage on each device. Use "Download backup" and
"Restore backup" to move them between devices.
