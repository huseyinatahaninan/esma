# Esmâ — one of the 99 Names of Allah each day

A web app you open from your iPhone Home Screen. It works offline once it has loaded.

**Live:** https://huseyinatahaninan.github.io/esma/

## Add it to your iPhone
1. Open the link above in **Safari**.
2. Tap **Share → Add to Home Screen**.
3. Open it once from the new icon while you're online, so it saves itself for offline use.

## How it works
- Day 1 is Ar-Raḥmān on 12 December 2026. The app moves forward one Name each day, by your phone's local date, and starts again after 99.
- Allāh is shown as the opening entry in **All 99**. The Tirmidhī list counts the 99 Names that belong to Him starting from Ar-Raḥmān.
- Anyone can set their own Day 1 under **Start date** at the bottom of the Today screen. The choice is saved on their phone. `DEFAULT_START` in `index.html` sets the shared default.
- After you change any file, bump `CACHE` in `sw.js` (for example to `esma-v2`) so phones pick up the new version.

## Sources
- Names: Jāmiʿ at-Tirmidhī 3507.
- Quran Arabic: Uthmani text (quranenc.com, via the `quran-json` package).
- English: Pickthall (1930). Turkish: Diyanet İşleri Başkanlığı. Both come via Tanzil.net.
- English meanings of the 99 Names: the short meanings on Islamic Portal (islamicportal.com/names-of-allah), each linked to that Name's page. The meaning of Allāh is from Jāmiʿ at-Tirmidhī 3507 (Darussalam, sunnah.com).
- Turkish meanings: exact entries from the eRisale lügatı (the Risale-i Nur dictionary on eRisale), with book and page.  Some Names instead quote another source (e.g. the Osmanlıca ve Dini Terimler Lügatı on sorularlarisale.com), named and linked under the entry.
