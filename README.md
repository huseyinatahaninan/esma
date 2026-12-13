# Esmâ — one of the 99 Names of Allah each day

A web app you open from your iPhone Home Screen. It works offline once it has loaded.

## Put it on GitHub Pages
1. Create a new **public** repo on github.com (e.g. `esma`).
2. Upload everything in this folder to the root of the repo: `index.html`, `names.json`, `sw.js`, `manifest.webmanifest`, and the `fonts/` and `icons/` folders.
3. Open the repo's **Settings → Pages**. Under *Source* choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
4. After a minute or so the site is live at `https://<your-username>.github.io/esma/`.

## Add it to your iPhone
1. Open that URL in **Safari**.
2. Tap **Share → Add to Home Screen**.
3. Open it once from the new icon while you're online, so it saves itself for offline use.

## How it works
- Day 1 is Ar-Raḥmān on 12 December 2026. The app moves forward one Name each day, by your phone's local date, and starts again after 99.
- Allāh is shown as the opening entry in **All 99**. The Tirmidhī list counts the 99 Names that belong to Him starting from Ar-Raḥmān.
- Anyone can set their own Day 1 under **Start date** at the bottom of the Today screen. The choice is saved on their phone. `DEFAULT_START` in `index.html` sets the shared default.
- After you change any file, bump `CACHE` in `sw.js` (for example to `esma-v2`) so phones pick up the new version.

## Sources
- Names: Jāmiʿ at-Tirmidhī 3507.
- Reflections: short summaries in the spirit of al-Ghazālī's *al-Maqṣad al-Asnā*.
- Quran Arabic: Uthmani text (quranenc.com, via the `quran-json` package).
- English: Pickthall (1930). Turkish: Diyanet İşleri Başkanlığı. Both come via Tanzil.net.
- The content was drafted with AI and has not been reviewed by a scholar.
