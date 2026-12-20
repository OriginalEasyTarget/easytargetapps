# EasyTarget Apps

Download page for free Mac and iOS apps at https://easytargetapps.com (custom domain set in `CNAME`).
Sister site to [EasyTarget Games](https://easytargetgames.com).

Plain static HTML, no build step. Edit `index.html`, and put app icons in `img/`.

## Adding an app

1. In this repo's Releases, publish a release tagged with the app's id (e.g. `journal`) and attach the zip
   (in Finder: right-click the .app → Compress).
2. Copy `download/journal/` and `notes/journal/` to `download/<tag>/` and `notes/<tag>/`. In each copy, change the
   app name and the GitHub URL everywhere it appears. They forward to
   `https://github.com/OriginalEasyTarget/easytargetapps/releases/download/<tag>/<File>.zip` and the release page,
   so links on the site read `easytargetapps.com/download/<tag>/`.
3. In `index.html`, copy the commented-out app card template inside `<section class="apps">` and fill it in.
   Link the buttons to `/download/<tag>/` and `/notes/<tag>/`.
4. To ship an update, edit that release and replace the zip with one of the same name. The page needs no change.

Current releases: `journal`, `markdown-notes`, `subscription-tracker`, `volume-key-interceptor`, `claude-usage`, `your-messaging-journey`, `lectura`.

Don't commit `.dmg` files to this repo: GitHub Pages sites are capped at 1 GB and files at 100 MB.

- Donations: the three coffee buttons link to `paypal.me/EdMcFadden/<amount>USD`.
