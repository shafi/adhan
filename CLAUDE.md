# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A static, dependency-free tablet-kiosk web app for Islamic prayer times. No build step or bundler — plain HTML/CSS/JS served as-is. `package.json` is only for the Android shell.

## Commands

```sh
# Run locally — either open index.html directly, or serve it (recommended, since
# geolocation requires HTTPS or localhost):
python3 -m http.server 8080

# Build/run the Docker image (not what k8s runs; see Deployment):
docker build -t adhan .
docker run --rm -p 8080:80 adhan

# Verify a script's syntax (no test suite exists):
node --check app.js
node --check azkar.js

# Preview the rendered Kubernetes manifests:
kubectl kustomize .
```

There is no linter, formatter, or test runner configured. Use `node --check <file>` as a minimal syntax gate before committing.

## Architecture

**The web app is four main static files plus `manifest.webmanifest`.** `index.html` loads the scripts with plain `<script>` tags (`azkar.js` before `app.js`) — no modules, no imports:

- `index.html` — structure only; all interactive elements are found by `document.getElementById` in `app.js`.
- `app.js` — all application logic in one file: prayer-time astronomical calculation, clock/countdown rendering, the settings panel, adhan audio playback, the masjid lookup, and dua-of-the-day rendering.
- `azkar.js` — a static `AZKAR` array (100 azkar/duas: Arabic with diacritics, English, source reference). Loaded as a global before `app.js`.
- `styles.css` — all styling, including the Islamic-geometric decorative theme.

**Prayer time calculation is done entirely on-device** (`calculatePrayerTimes` and its helpers in `app.js`) from raw lat/lon + a calculation-method angle table (`METHODS`) — no external prayer-times API is called. External services are used for reverse-geocoding (place name display, via Nominatim), the masjid lookup, the fixed adhan recordings (praytimes.org, and archive.org for Fajr) and Google Fonts.

**State persistence is `localStorage`-only** — no database, and the only server-side code is the optional YouTube adhan service below. Keys in use: `adhanAudioEnabled`, `prayerMethod`, `adhanReciter`, `fajrAdhanReciter`, `prayerAudioEnabled`, `playedAdhans`, `claudeApiKey`, `masjidInfo`, `showDuaOfDay`, `showUpcomingDates`.

**The settings panel (`#settingsOverlay`) is a plain hidden `<div>`, not a native `<dialog>`.** It was deliberately built this way after `<dialog>`/`showModal()` proved unreliable on the target kiosk browsers (see `closeSettings()` in `app.js`). Don't reintroduce `<dialog>` for modal UI in this app.

**Dua of the Day and Upcoming Islamic Dates are opt-in**, off by default, toggled in Settings (`showDuaToggle`/`showUpcomingToggle` → `state.showDua`/`state.showUpcoming`). `updateInfoRowVisibility()` in `app.js` reconciles the Dua/Masjid row against both that setting and whether a masjid lookup is even possible (API key set): whichever single card is left gets a `dua-only`/`masjid-only` class that scales its text up, and if neither is showing the row (`#infoRow`) hides entirely. Because several containers here set their own `display` (flex/grid) at the same specificity as the browser's default `[hidden] { display: none }` rule, a bare `el.hidden = true` on them would silently stay visible (author origin beats user-agent origin on a specificity tie) — `styles.css` has a global `[hidden] { display: none !important; }` reset to guarantee `.hidden` actually hides. Keep relying on `el.hidden`, not a manual `style.display`, and don't remove that reset.

**Nearby-masjid lookup** (`fetchMasjidInfo` in `app.js`) calls the Anthropic Messages API directly from the browser (`anthropic-dangerous-direct-browser-access` header) using the web search tool and a JSON-schema structured output, with the user-supplied API key read from `localStorage`. Results are cached in `localStorage` and refreshed once per 24h (`MASJID_REFRESH_MS`).

**Dua of the day** picks `AZKAR[dayOfYearLocal(now) % AZKAR.length]` — deterministic per calendar day, no random selection, re-checked every 10 minutes so it rolls over at local midnight without a page reload.

**"Random from YouTube" adhan** (`YOUTUBE_ADHAN_ID`, in both reciter dropdowns) is the one feature with a backend: `yt/server.py`, a stdlib-only Python service that uses yt-dlp to search YouTube, keeps a pool of audio-only downloads of popular adhan videos (1–10 min, ≥250k views, title filters), and serves them at `/yt/` on the same host (`HTTPRoute` sends `/yt` to the `adhan-yt` Service). Fajr and the other prayers draw from **separate pools**, split by whether the title mentions Fajr, because the Fajr adhan has an extra line. `resolveAdhan()` in `app.js` calls `/yt/pick?kind=adhan|fajr`; if that fails (e.g. local dev with `python3 -m http.server`, which has no `/yt/`), playback falls back to the default reciter. For local testing of the whole thing: `STATIC_DIR=. python3 yt/server.py` (needs `pip install "yt-dlp[default]" deno`) serves the app and `/yt/` together on :8080. In k8s, `k8s/yt-deployment.yaml` runs stock `python:3.13-slim` with `server.py` from the `adhan-yt` ConfigMap and pip-installs yt-dlp + deno at startup, and the script upgrades yt-dlp before each daily refresh. That's deliberate, since YouTube breaks old yt-dlp releases. Don't pin yt-dlp or bake it into an image. The Android app's *background* notifications still use the bundled sound; YouTube audio only plays in-app.

## Android app

`android/` + `capacitor.config.json` + `package.json` are a Capacitor shell (sideloaded, not Play Store) that **loads the live site via `server.url`** rather than bundling the web files — deliberately, so the Android app and webapp stay feature-identical. Don't switch it to a bundled `www/` copy. Android-only behavior goes in `app.js` behind the `nativeApp` guard (`window.Capacitor?.isNativePlatform?.()`), calling plugins through the bridge's `Capacitor.nativePromise(plugin, method, opts)` / `Capacitor.addListener(...)` — no imports, since `@capacitor/core` is never loaded on the page. Currently that's background adhan: on the `App` `pause` event `scheduleNativeAdhans()` schedules `LocalNotifications` for 7 days (channel sounds are `res/raw/adhan*.mp3`), and `resume` cancels them so in-app playback doesn't double up. Kiosk tweaks (keep screen on, media autoplay, immersive mode) are in `MainActivity.java`. Only native changes need a new APK (`npm run apk`, needs JDK 21 — Gradle 8.14 won't run on newer JDKs — and the Android SDK). The Android files are in `.dockerignore` and aren't in `configMapGenerator`.

## Deployment

This repo's own `k8s/` + `kustomization.yaml` define the live deployment. It's **deployed by ArgoCD**: the `adhan` Application in the homelab repo (`~/projects/homelab/argocd/apps/templates/adhan.yaml`) points at this repo's root (`path: .`, `targetRevision: HEAD`) with automated sync, prune and self-heal. So pushing to `main` *is* the deploy, and there's no `kubectl apply` step. Anything new must be reachable from `kustomization.yaml`. Changes to the Application itself (repo, path, sync policy) go in the homelab repo. Key detail: `k8s/deployment.yaml` runs plain `image: nginx:alpine` and serves the app via a **ConfigMap volume mount** (`configMapGenerator` in `kustomization.yaml`) that overlays `/usr/share/nginx/html` — it does **not** use the Docker image built by `.github/workflows/docker.yml`. **Any new static file added to the app must also be added to `configMapGenerator.files` in `kustomization.yaml`**, or it will be present in the git repo and the Docker image but silently absent from the actual k8s deployment.

The site (`adhan.shafi.org`) is fronted by Cloudflare. **`nginx.conf` is not used in k8s.** The Deployment runs stock `nginx:alpine` and only overlays the HTML directory, so its `expires 1h` rule applies to the Docker image alone. In production, `app.js`/`styles.css`/etc. are served with `Cache-Control: max-age=14400` (**4 hours**, Cloudflare's default browser TTL), and Cloudflare's edge cache also holds them. After a deploy, the edge keeps serving the old `app.js` (`cf-cache-status: HIT`) until it expires or is purged; a browser hard-refresh does **not** bypass it. Tablets can also keep their own 4h browser copy after a purge, and a kiosk page that never reloads won't pick up changes until it does. If deployed changes aren't showing up, compare `curl -A '<browser UA>' https://adhan.shafi.org/app.js` (check `cf-cache-status`/`age`) with a cache-busted `?v=$(date +%s)` request before assuming a code bug. Purge by URL through the Cloudflare API or dashboard. Plain `curl` (default UA) gets a Cloudflare bot-challenge 403, so pass a browser `-A` when testing.

`adhan-web` is generated **without** a name hash (nginx serves updated ConfigMap files in place, after the kubelet sync of about a minute, with no restart), but `adhan-yt` is **hashed** so a `yt/server.py` change rolls that pod. A running Python process won't reload an updated file. Keep the per-generator `options` in `kustomization.yaml`; a global `generatorOptions.disableNameSuffixHash: true` can't be overridden per generator.
