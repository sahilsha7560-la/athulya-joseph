# Athulya & Joseph — Wedding Invitation

Static site (HTML/CSS/JS, no build step). Deploys to Vercel as-is.

- **Betrothal:** Saturday, 16 January 2027, 11:00 AM — St. Thomas Church, Padavarad; lunch at St. Thomas Parish Hall.
- **Holy Matrimony:** Sunday, 24 January 2027, 12:05 PM IST — Infant Jesus Parish Church, Thalore, Thrissur.

## Deployment URL
The canonical / Open Graph / Twitter tags use `https://athulyapaul-josephraphael.vercel.app`.
To change it, run `node set-site-url.js https://your-domain.com`, then redeploy.

## Add the photographs
Replace these files, keeping the names, then change `?v=1` to `?v=2` for them in `index.html`:

- `assets/images/portraits/bride-athulya.webp` (900 x 1200, 3:4)
- `assets/images/portraits/groom-joseph.webp` (900 x 1200, 3:4)

**Gallery:** commented out in `index.html`. To restore it, replace `assets/images/gallery/couple-01.jpg`
(about 1147 x 1371), then remove the comment markers around the `#gallery` section.

## Notes
- **RSVP:** disabled, as in the reference.
- **Music:** `music.mp3` was carried over — confirm you are licensed to use it.

## Betrothal version
The wedding timeline entry, venue card and fact tiles are commented out in `index.html`
(search for `WEDDING (hidden`). Dates, countdown (`js/main.js`), page titles and the preview image
show the betrothal. The opening video and invitation card are the betrothal ones. Restoring the wedding also needs the
wedding video and card.
