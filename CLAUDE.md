# CLAUDE.md

Static website for **Digixel**, an independent game studio brand. Hosted on GitHub Pages at `https://digixelapps-png.github.io` (GitHub account `digixelapps-png`, repo `digixelapps-png.github.io`, branch `main`, served from the root).

## What's here

- `index.html`: studio home with a card per game.
- `outwit/index.html`: OUTWIT game page. The store buttons are disabled placeholders until the Play/App Store pages are live; then set their `href` (Play: `https://play.google.com/store/apps/details?id=com.digixel.outwit`) and remove `aria-disabled`.
- `privacy/index.html`: privacy policy for all Digixel games. OUTWIT's `AdConfig.PrivacyPolicyUrl` points here. It names the ad partners (AdMob, Unity Ads, AppLovin) and Apple/Google purchases. **When a game adds an SDK that collects data, update this page and its "Last updated" date.**
- `app-ads.txt`: must stay at the site root. One line per ad network, from each dashboard.
- `assets/style.css`: "Soft Paper" palette and Fredoka/Nunito fonts (self-hosted, SIL OFL, licences in `assets/fonts/`), matching OUTWIT's `UITheme`. Light and dark mode.
- `.nojekyll`: serve files as-is.

## Rules

- Plain HTML/CSS, no build step, no JavaScript, no third-party scripts, trackers or web fonts from other hosts. Anything that collects visitor data would need adding to the privacy policy.
- The public contact email is `digixel.apps@gmail.com` (footer, OUTWIT support, privacy policy). Change it in every page at once.
- This repo is public: never commit personal names, personal emails or anything private. Commits use the repo-local identity `Digixel <digixel.apps@gmail.com>`.
- Pages must work at phone width (no horizontal scroll) and in dark mode.
- Preview: `python3 -m http.server 8742 --directory DigixelWebsite` from `Games/` (also the `digixel-site` entry in `Games/.claude/launch.json`).
