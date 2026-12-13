# SAKA Penjualan dan Distribusi (prototype)

Clickable prototype for PT SAKA Niagasukses Abadi, live at https://saka.zoeclouds.com.
Objective: grow sales while keeping every rupiah of growth ROE-accretive (ROE guardrail ≥ 27%).

## Files
- `index.html` – the whole app (single file, vanilla JS, demo data, Bahasa Indonesia UI). State is kept in the browser's localStorage under `saka-proto-v2`.
- `worker.js` – Cloudflare Worker that serves the app. It embeds `index.html` as gzip + base64 in the `B64` constant and decompresses it at runtime.

## Run locally
Open `index.html` in a browser. No build step, no server needed.

## Redeploy to saka.zoeclouds.com
1. Rebuild the embedded page:
   ```sh
   gzip -9c index.html | base64 -w0 > b64.txt      # macOS: base64 -i - | tr -d '\n'
   ```
2. Replace the string in `const B64 = "...";` in `worker.js` with the contents of `b64.txt`.
3. Cloudflare dashboard → Workers & Pages → `saka-app` → Edit code. Select all, paste the new `worker.js`, click **Deploy**.
   (Or with Wrangler: `npx wrangler deploy worker.js --name saka-app`.)
4. Check https://saka.zoeclouds.com/?v=<n> (the query string skips the 5-minute cache).

The custom domain `saka.zoeclouds.com` is attached to the `saka-app` worker on the `zoeclouds.com` zone.

## Presentation

`/presentation` serves the training presentation: the full presenter video, six section videos and the master deck (PowerPoint). The media files live in `presentation/` in this repo; the worker fetches each file from GitHub once, keeps it in Cloudflare's edge cache (caches.default, keyed by MEDIA_REF) and serves seeking (Range) from there. After changing media, push it and update MEDIA_REF in worker.js to the new commit. The page source is `presentation/index.html`, embedded in `worker.js` as `B64P`.
