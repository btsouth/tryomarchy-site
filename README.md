# tryomarchy.com

The Try Omarchy page built from the actual Omarchy website source. It uses the same header, footer, theme picker, fonts, interactive pixel field, and ttfx wordmark animation as omarchy.org.

## Source and rebuild

`omarchy-source.json` records the pinned source commit from the [official-site proposal](https://github.com/omacom/omarchy-site/pull/461). Do not hand-edit `index.html` or `_astro`; these are generated output.

To rebuild with Node 24+ and Python 3:

```
python3 scripts/export-omarchy.py
```

An optional path to an existing source checkout reuses its installed dependencies. The exporter copies the pinned commit into a temporary build directory. It applies `scripts/try-browser.patch` for the standalone site, adjusts metadata and navigation, and copies the static output and required assets. The source checkout is read-only.

## Browser demo and Linux archive

The homepage links to the independent browser demo at [tryomarchy.dev](https://tryomarchy.dev/). The archived Linux app keeps its setup and download page at `/linux/`, the address used by the installer and launch posts. The old `/try/linux/` path and homepage Linux bookmarks point to the archive.

`linux.flatpakref` is the installer for the final Linux app release. It adds the signed repository at `https://flatpak.tryomarchy.com/repo/`. Keep the file and its Flatpak MIME type in `_headers` so browsers hand it to Software.

The shared components and styles come directly from that source. Omarchy navigation and language links lead to the official site. Local download links stay on this page. The official site's analytics integration is omitted; Cloudflare injects its existing Web Analytics script independently.

## Mac downloads

Clicking the Mac download button looks up the latest release of
`omacom/try-omarchy` through GitHub's public API. No release lookup happens on
page load. The button shows a loading indicator and prevents duplicate
requests while the lookup runs. It prefers `TryOmarchy-<tag>.dmg` (for example,
`TryOmarchy-v0.5.0.dmg`) and accepts the legacy `TryOmarchy.dmg` filename.
New numbered releases work without rebuilding the site. Before JavaScript
loads, when opening the link in a new tab, or if the API fails, takes longer
than eight seconds, or has no matching DMG, the button opens the latest
release page instead. The resolver and button are part of the upstream
proposal (`src/lib/try-mac.ts` and `TryPage`), with tests in
`src/lib/try-mac.test.ts`. The spinner respects reduced-motion preferences.

## Deployment

Cloudflare Pages project `tryomarchy`, connected to `btsouth/tryomarchy-site` on `main`. A push to main deploys to https://tryomarchy.com and www. No server runtime or Cloudflare build step is required.

Preview with `python3 -m http.server 18770 --bind 127.0.0.1`.

Check desktop and mobile layouts, the theme picker, search, footer, and animated wordmark before deploying. Verify that `/ttfx/effects/all.wasm` loads and that the canvas changes across frames. Audio plays only on request; reduced-motion preferences remain respected by the upstream animation engine.

## Media and attribution

Mac screenshot: https://github.com/user-attachments/assets/1368a8f5-5099-43e4-8d3b-3d7d7fba0326 from the [Mac README](https://github.com/omacom/try-omarchy). The Windows still is a frame of the Windows 11 laptop recording, and the Linux still is Ubuntu 24.04 running Linux preview 3; `docs/try-media.md` in the source has the capture details. The Mac and Windows app versions are unknown. A maintainer-provided Mac recording can replace the still later.

Keep the published recording at `/images/try/windows.mp4` available for the [Windows README](https://github.com/omacom/try-omarchy-windows#readme).

Brand assets, theme previews, UI source, fonts, and ttfx engine are from the pinned Omarchy site. The Omarchy brand remains subject to its trademark rights. The optional music track is “We Can Fix Everything (The Ultimate Machine)” by Kevin Koontz, credited in the shared music control. Font license notices remain in `fonts/OFL.txt`.

## Downloads and migration

`/import` redirects to the latest Windows release's importer bootstrap, so the
launcher can show `curl -fsSL https://tryomarchy.com/import | bash`. Preserve
this route alongside the download and bootstrap routes.

Keep `/download`, `/TryOmarchy.exe`, `/bootstrap.ps1`, `/linux/`, and `/linux.flatpakref` working. If the landing page later moves to `https://omarchy.org/try/`, carry over the browser option and preserve these routes on this domain.
