# EasyTarget Apps

Download page for free macOS apps at https://easytargetapps.com (custom domain set in `CNAME`).
Sister site to [EasyTarget Games](https://easytargetgames.com).

Plain static HTML, no build step. Edit `index.html`, and put app icons in `img/`.

## Adding an app

1. In the app's own repo, publish a GitHub Release with the `.dmg` (or `.zip`) attached.
2. In `index.html`, copy the commented-out app card template inside `<div class="apps">` and fill it in.
   Link the download button to
   `https://github.com/OriginalEasyTarget/<repo>/releases/latest/download/<File>.dmg`
   so the page always serves the newest release without edits.
3. Remove the "First app on the way" card once at least one real app is listed.

Don't commit `.dmg` files to this repo: GitHub Pages sites are capped at 1 GB and files at 100 MB.

- Donations: the three coffee buttons link to `paypal.me/EdMcFadden/<amount>USD`.
