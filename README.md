# privacy.onova.tech

Privacy policies for Onova Tech apps, served by GitHub Pages from `main` at
https://privacy.onova.tech.

| Path | Purpose |
|---|---|
| `polytools/` | PolyTools privacy policy (English); `pt-br/` and `es/` hold the translations. Keep all three in sync. The app's Settings → Privacy policy row opens this address. |
| `polytools/terms/` | PolyTools terms of use (English); `pt-br/` and `es/` hold the translations, kept in sync. Play Console's "Terms of Service" field gives `https://privacy.onova.tech/polytools/terms/`. Drafted by the agent on 2026-12-12, not by a lawyer; the owner reads them on the site. |
| `polydocs/` | PolyDocs privacy policy (English); `pt-br/` and `es/` hold the translations, kept in sync. The app's Settings → Privacy policy row opens this address. |
| `polydocs/terms/` | PolyDocs terms of use (English); `pt-br/` and `es/` hold the translations, kept in sync. Drafted by the agent on 2026-12-29 from PolyTools' terms, not by a lawyer. |
| `pocket-tools/` | The old address, from before the app's rename (November 2026): each page forwards to its `polytools/` counterpart. GitHub Pages can't send real redirects, so these use a meta refresh and a canonical link. |
| `favicon.svg`, `favicon.ico`, `apple-touch-icon.png` | The Onova Tech logo as the site icon. The SVG is the source; the ICO (16, 32 and 48 px) and the 180 px PNG are drawn from it. |
| `fonts/` | Bricolage Grotesque (latin, variable weight), served from here; SIL Open Font License in `fonts/OFL.txt`. |
| `img/` | The apps' launcher icons, for the index. |
| `style.css` | The look of https://onova.tech (the logo's navy and maroon, the same type), shared by every page. Every page links it as `/style.css?v=<first 8 characters of its SHA-1>`: GitHub Pages lets browsers keep it for 10 minutes, so after changing it, update that number on every page (`sha1sum style.css`), or visitors see new pages with the old style. |
| `app-ads.txt` | Authorized ad sellers for Onova Tech apps (AdMob, publisher `pub-3506335232902582`). |
| `CNAME` | Custom domain for GitHub Pages. |
| `.nojekyll` | Serves the files as they are, without Jekyll. |

The pages load nothing from third parties (no outside fonts, scripts or analytics).

AdMob looks for `app-ads.txt` at the root of the developer website named in each app's Play
listing, checking that host and then the domain above it. The developer website is
`https://onova.tech` (repository `onova-tech/onova.tech`), which serves the same file at its root; the
copy here covers a listing that names this host. Keep the two files the same.
