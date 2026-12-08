# Aysan Jambor Rashidi · Portfolio website

A static site with no build step. Everything the page needs is in this folder.

## Put it on GitHub Pages
1. Open your repo (for example `Aysan1996/portfolio`) on github.com.
2. Upload everything in this folder (index.html, assets/, fonts/, media/, vendor/) to the repo root, replacing the old index.html if you want this to be your main portfolio.
3. Settings → Pages → Deploy from branch → main / root.

## Résumé
- The PDF lives on the same site at `assets/Aysan-Jambor-Rashidi-Resume.pdf` (same path as before, so old links keep working).
- Every Résumé button opens it in a viewer on the page (zoom, clickable links, download). Clicking outside the résumé, the × button or Esc closes it.
- To update it, replace that PDF with your new one and keep the same file name. The viewer reads the PDF itself, so nothing else needs changing.
- The viewer uses PDF.js (Mozilla, Apache 2.0 licence), saved in `vendor/` so it doesn't depend on another site.

## Edit later
- Text lives in index.html.
- Videos are in media/video (H.264 MP4, web-compressed). To swap one, keep the same file name.
