# Kölner Weihnachtsmarkt 3D – GitHub Pages folder

v8.2 (12.12.2026): includes five open markets – Dom (default), Heinzels Wintermärchen (`index.html?market=heinzel`), Markt der Engel (`index.html?market=engel`), Nikolausdorf am Rudolfplatz (`index.html?market=nikolausdorf`) and Hafen-Weihnachtsmarkt am Schokoladenmuseum (`index.html?market=hafen`). Three further markets (Stadtgarten, Nippes, Köln-West) are listed as vote-only on the landing page.

Static site: `index.html` (single file, everything inlined: Three.js, textures, audio synthesis), `impressum.html`, `datenschutz.html`, `CREDITS.md`, `og-image.jpg`, `preview.png`, and `.nojekyll`.

**Published:** https://yantao19941202.github.io/koeln-weihnachtsmarkt-3d/ (repo `Yantao19941202/koeln-weihnachtsmarkt-3d`, branch `main`, root).

Notes:
1. Analytics & votes: GoatCounter (`koeln-xmas-3d.goatcounter.com`, cookieless) is configured in `src/config.js` and documented in `datenschutz.html` and `CREDITS.md`. Local `file://`, localhost/private IPs, `?qa`, `?nolanding`, automated browsers, and `localStorage.skipgc` are excluded from counting.
2. Multiplayer: Supabase is not set up, so the public page runs in single-player mode. Chat and the photo wall stay hidden/offline until `CONFIG.multiplayer.supabase` is filled in.
3. Fan project, not affiliated with the market organisers; prices in the game are illustrative.
