# دعوة فرح — أسامة المحمدي و آية شريف

Temporary static wedding invitation (2 January 2027). Arabic RTL, mobile-first,
no build step, no backend, no cookies, no analytics.

Live site: https://khaledose.github.io/dawat-farah/ (GitHub Pages, free hosting,
served from this `main` branch root). The repository is public because GitHub
Pages on the free plan does not serve private repositories; `robots.txt` and a
`noindex` meta keep the page out of search engines.

## Closing after the wedding

Delete the `dawat-farah` repository (or disable Pages under Settings → Pages).
The invitation, audio and images then disappear from the public URL.

## Editing the placeholders

Two values are intentionally placeholders for now. Everything editable lives in
`index.html`:

1. **Time**
   - Visible label: search for `id="eventTime"` and change `٧:٠٠ مساءً`.
   - Calendar: in the script, edit `CONFIG.timeLabel`, `CONFIG.calendarStart`
     and `CONFIG.calendarEnd` (floating Cairo local time, `YYYYMMDDTHHMMSS`).
     Current placeholder: 7:00 PM to midnight.
   - The script overwrites the visible label from `CONFIG.timeLabel`, so update
     both or edit the HTML fallback too.
2. **Venue pin**
   - In the script, replace `CONFIG.mapUrl` with the exact Google Maps pin or
     short link. It overrides the map button's `href` at runtime.
   - Also replace the `href` on `id="mapLink"` if you want the no-JS fallback to
     match. Current placeholder opens a Google Maps search for
     «قاعة لوسال، المحلة الكبرى، بعد شركة النصر».

`og-image.jpg` is the WhatsApp/social preview (1200×630). If the site URL
changes, update the absolute `og:image` / `og:url` URLs in the `<head>`.

## Local preview

```powershell
cd site
python -m http.server 8080
# open http://localhost:8080/
```

## Deploying updates

```powershell
cd site
git add -A
git commit -m "Update invitation details"
git push
```

GitHub Pages rebuilds automatically from `main`.

## Files

- `index.html` — the whole invitation (inline CSS + JS; assets loaded from `assets/`).
- `assets/botanical/` — wedding illustration, rose corners/bouquets, paper textures.
- `assets/fonts2/` — Aref Ruqaa 700, Amiri 700, Tajawal 400/500/700.
- `assets/music/we-akhyran.m4a` — music, loaded lazily (`preload="metadata"`), played only from the floating corner button. Kept in as-is for this temporary, non-public invitation at the owner's request; swap or remove after the wedding.
- `og-image.jpg` — social preview image.
- `robots.txt`, `noindex` meta — keeps the temporary page out of search engines.
- `.nojekyll` — serve files as-is on GitHub Pages.

Content comes from the first invitation; style/type from the family's second
card; the wedding illustration replaces all earlier portraits. Design notes live
in the parent workspace at `design/DESIGN.md`.
