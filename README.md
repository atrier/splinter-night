# Splinter Night

A top-down pixel survival game that runs in the browser. At nightfall the dead trees wake: Deadwoods pour out of the grove and hunt you until dawn. Grab a gold vein, build mazes of hedges, walls and towers, and survive, alone or with computer miners.

**Play:** https://atrier.github.io/splinter-night/

Free to play with no sign-up. The game keeps best times and settings in the player's own browser (`localStorage`) and sends no data anywhere. It loads nothing from other sites: the two fonts (Pixelify Sans and Cinzel, SIL Open Font License) are built into the page.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole game in one file, plus the favicon and link-preview tags in `<head>` |
| `favicon.svg`, `favicon-32.png`, `favicon-48.png` | Browser tab icon |
| `apple-touch-icon.png`, `icon-512.png` | Icon for phone home screens |
| `share.jpg` | 1200×630 picture shown when the link is shared |

## Publish a new version

1. Get the new `index.html` with the preview tags already added (the build step: `make_site.py`, kept with the game's working files).
2. On GitHub, open this repository, choose **Add file → Upload files**, drop in the new `index.html` and click **Commit changes**. GitHub Pages republishes it by itself.
3. Wait about a minute, then open https://atrier.github.io/splinter-night/ and reload.

Keep the `localStorage` key names the same between versions, or players lose their best times.
