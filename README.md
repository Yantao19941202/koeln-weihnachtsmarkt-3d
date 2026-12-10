# Kölner Weihnachtsmarkt 3D – GitHub Pages folder

v8: includes four markets – Dom (default), Heinzels Wintermärchen (`index.html?market=heinzel`), Markt der Engel (`index.html?market=engel`) and Hafen-Weihnachtsmarkt am Schokoladenmuseum (`index.html?market=hafen`).

Static site: `index.html` (single file, everything inlined: Three.js, textures, audio synthesis) + `.nojekyll` + `preview.png`.

**Not published.** Planned repo e.g. `Yantao19941202/koeln-weihnachtsmarkt-3d`, only after the preview is approved:
```bash
# (do not run before approval)
git init && git add . && git commit -m "v5"
git branch -M main && git remote add origin git@github.com:Yantao19941202/koeln-weihnachtsmarkt-3d.git && git push -u origin main
# GitHub → Settings → Pages → Deploy from branch → main / (root)
```
Before publishing:
1. `src/config.js` → `goatcounter.code` = your GoatCounter site code (else analytics/votes stay local only), rebuild with `tools/pages.sh`.
2. Multiplayer: Supabase is not set up, so the public page runs in single-player mode. Chat and the photo wall stay hidden/offline until `CONFIG.multiplayer.supabase` is filled in (see `MULTIPLAYER-v5.md`).
3. Fan project, not affiliated with the market organisers; the prices in the game are illustrative.

## v5.1 (09.12.2026)
- This folder now contains the v5.1 build plus `impressum.html`, `datenschutz.html` and `CREDITS.md`.
- The Impressum and Datenschutz pages are **templates** with [placeholders]. Fill them in before publishing.
- The tip button is hidden until `tip.url` is set in `src/config.js` (see `TIP-v5.1.md`).
