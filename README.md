# Connect 5

Pass-and-play Connect 5 for 2 to 4 players on one phone. Static site: no build step, no backend.

## Files
- `index.html` – the whole game (HTML, CSS and JavaScript in one file)
- `manifest.webmanifest`, `icons/` – lets you add it to your home screen as an app
- `sw.js` – offline cache, so it still opens with bad restaurant Wi-Fi (only runs on https)
- `CNAME` – `connect5.grntbnsn.com`, for GitHub Pages

## Hosting at connect5.grntbnsn.com
GitHub Pages: push these files to the root of a repo, turn on Pages for the main branch, and add a DNS CNAME record `connect5` pointing to `<your-github-username>.github.io`. Then tick "Enforce HTTPS" in the Pages settings.

Cloudflare Pages works too: upload the folder as a project and add `connect5.grntbnsn.com` as a custom domain. The `CNAME` file is ignored there.

When you change any file, bump `VERSION` in `sw.js` so phones pick up the new copy.

## Rules as built
- Place one tile per turn touching the flat edge of a tile in play (no corner-only touches). The first tile starts the table.
- Five or more in a row of your color, across, down or diagonal, wins at once.
- Out of tiles: move one of your own tiles that has at least one open side to a new legal spot. After the move every tile must still be joined in one group by flat edges.
- When everyone is out of tiles, a "Call it a draw" button appears.
- Tiles per player is set on the setup screen (default 20, from 8 to 60). Undo works without limit, and the game is saved on the phone if the browser is closed.
