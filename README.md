# Overlap — Time Zone Overlap clock

See when all your locations are at work at the same time. Works offline. You can install it on iPhone from Safari.

Behaviour, data model and code map: **[SPEC.md](SPEC.md)**.

## Put it online (GitHub Pages, free, about 5 min)
1. Create an account at github.com (if you don't have one).
2. Click **+ → New repository**. Name it `overlap`, set it to **Public** (Pages on private repos needs a paid plan), then **Create**.
3. On the new repo page, click **uploading an existing file**. Drag in *everything* in this folder (index.html, manifest.json, sw.js, SPEC.md, README.md, and the `fonts` and `icons` folders). Click **Commit changes**.
4. Go to **Settings → Pages**. Under Source, pick **Deploy from a branch**, then branch **main**, folder **/ (root)**, and click **Save**.
5. Wait about 1 min. Your URL appears at the top of that page: `https://<username>.github.io/overlap/`

## Install on iPhone
1. Open the URL in **Safari** (not Chrome).
2. Tap **Share**, then **Add to Home Screen**, then **Add**.
3. Open it from the home-screen icon. It runs full-screen and works offline.

## Change it later (any Claude account)
Give Claude this folder (or the GitHub repo) and say "read SPEC.md, then …".
After editing, bump `VERSION` in `sw.js`, then re-upload the changed files to GitHub.
The iPhone picks up the update the next time you open the app while online.

## Test locally on the Mac
In Terminal: `cd ~/Desktop/"Time Zone Overlap" && python3 -m http.server 8000`, then open http://localhost:8000
