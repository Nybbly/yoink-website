# Sticker Yoink website

Public site for Sticker Yoink, served by GitHub Pages at https://nybbly.github.io/yoink-website/
Static HTML only (no build step).

- `index.html`: app page (hero, how it works, features, FAQ, social preview tags)
- `privacy/index.html`: privacy policy (same text as the in-app copy)
- `og.png`: social preview image (1024×500); `favicon.png`, `icon-192.png`, `apple-touch-icon.png`

**Launch day:** in `index.html`, set `const LIVE_ON_PLAY = true;` so the Google Play buttons
link to the store listing instead of showing "Coming soon".
