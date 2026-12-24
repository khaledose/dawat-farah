# دعوة فرح — أسامة المحمدي و آية شريف

Temporary static wedding invitation (2 January 2027, 7:00 PM). Arabic RTL,
mobile-first, no build step, no backend, no cookies, no analytics.

Live site: https://khaledose.github.io/dawat-farah/ (GitHub Pages, free hosting,
served from this `main` branch root). The repository is public because GitHub
Pages on the free plan does not serve private repositories; `robots.txt` and a
`noindex` meta keep the page out of search engines.

## Closing after the wedding

Delete the `dawat-farah` repository (or disable Pages under Settings → Pages).
The invitation, audio and images then disappear from the public URL.

## What is on the page

1. **Intro** — roses, «السلام عليكم ورحمة الله وبركاته», «دعوة فرح», the new
   wedding illustration, the Arabic-only names «أسامة المحمدي و آية شريف»
   (Osama on the right, Aya on the left), the original message and the
   «الموعد والمكان» scroll cue.
2. **Welcome & details (final screen)** — «أهلًا بكم في حفل زفافنا», a framed
   ivory card on sage watercolour with three columns:
   - التاريخ: يوم السبت، ٢ يناير ٢٠٢٧ (Arabic only)
   - المكان: قاعة لوسال، المحلة الكبرى، بعد شركة النصر
   - الساعة: ٧:٠٠ مساءً
   Then the day countdown, one full-width «افتح الخريطة» button linking to the
   exact venue pin (https://maps.app.goo.gl/uo6F8QbRdP1yMqus9?g_st=ac), the
   bottom rose bouquet and «صُنعت بحب لأسامة وآية».

There is no add-to-calendar button (a web page cannot add directly to the
phone calendar without an `.ics` download or leaving the page), no share button
and no third screen.

## Music

- `assets/music/we-akhyran.m4a` is the track with its first 25 seconds cut
  (duration 2:47, AAC 128 kb/s, ~2.6 MB). Loaded lazily with
  `preload="metadata"`.
- **On by default.** The page tries to start the track immediately at full volume.
  Mobile browsers block audible autoplay before any interaction; when that happens
  the corner button stays in the "on" state, a short toast says «الموسيقى هتبدأ
  مع أول لمسة», and playback starts on the first tap, key press or wheel
  anywhere on the page. Tapping the music button first cancels that pending
  default and keeps the page silent until it is tapped again.
- Once playing, the floating corner equalizer button pauses and resumes, looped.
  No credit line is shown.
- Playback stops automatically when the page loses focus: `blur`,
  `visibilitychange` (hidden) and `pagehide`. It does not auto-resume on return;
  tap the button again.
- Kept in as-is for this temporary private-use invitation at the owner's
  request; swap or remove after the wedding.

## Editing content

Everything is in `index.html`:

- Text, names, date, time, venue and the «افتح الخريطة» `href`.
- Music: replace `assets/music/we-akhyran.m4a` (keep the filename or update the
  `<audio src>`).
- If the site URL changes, update the absolute `og:url`, `og:image`,
  `twitter:image` and canonical URLs in `<head>`.

`og-image.jpg` is the WhatsApp/social preview (1200×630).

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
git commit -m "Update invitation"
git push
```

GitHub Pages rebuilds automatically from `main`.

## Files

- `index.html` — the whole invitation (inline CSS + JS; assets loaded from `assets/`).
- `assets/botanical/` — wedding illustration, rose corners/bouquets, paper textures.
- `assets/fonts2/` — Aref Ruqaa 700, Amiri 700, Tajawal 400/500/700.
- `assets/music/we-akhyran.m4a` — trimmed music.
- `og-image.jpg` — social preview image.
- `robots.txt`, `noindex` meta — keeps the temporary page out of search engines.
- `.nojekyll` — serve files as-is on GitHub Pages.

Content comes from the first invitation; style/type from the family's second
card; the wedding illustration replaces all earlier portraits. Design notes live
in the parent workspace at `design/DESIGN.md`.
