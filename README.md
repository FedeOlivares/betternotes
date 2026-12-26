# BetterNotes website

Static site for BetterNotes: home page and privacy policies (`privacy.html` for Android, `privacy-ios.html` for iPad and iPhone) in English (root), Spanish (`es/`) and Portuguese (`pt/`).

- `tools/build.py` generates every HTML page from the text in that file. Edit the text there, run `python3 tools/build.py`, commit the result.
- `style.css` follows the app's Orbit palette (dark by default, light follows the device) and its Draw / Insert / Aids / Pages tabs.
- The app is paid and not on sale yet, so the home page says "Coming soon" and the store badges are dead links. Once a store page is live, put its address in `STORES` at the top of `tools/build.py`.
- `img/app-store-badge.svg` is Apple's own artwork, in English. The Spanish and Portuguese versions come from Apple's App Store marketing tools; never translate or redraw the badge. The Google Play badge is plain text until Google's own artwork is added.
- Fonts: Plus Jakarta Sans, SIL Open Font License (`fonts/OFL.txt`).

Publish: Settings > Pages > Deploy from a branch > `main` / `(root)`.

© 2026 BetterNotes. All rights reserved.
