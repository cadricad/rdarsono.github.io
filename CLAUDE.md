# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a static GitHub Pages site (`rdarsono.github.io`) containing a single-page newborn tracker web app called **BabyLog**. There is no build system, bundler, or package manager — everything is plain HTML, CSS, and vanilla JavaScript in `index.html`.

## Development

**Run locally:**
```bash
python3 -m http.server 8080
# then open http://localhost:8080
```

No build, lint, or test commands exist. The entire app lives in `index.html`.

## Architecture

- **Single file app**: All HTML structure, CSS styles, and JavaScript logic are in `index.html`.
- **Data persistence**: Uses `localStorage` to store all user data (feeding logs, diaper logs, weight entries, baby profile).
- **No external dependencies except CDN**: Chart.js is loaded via CDN for weight charts. No npm packages.
- **Navigation**: Bottom tab bar with 5 views (Dashboard, Feed, Diaper, Weight, Vaccine). Views are shown/hidden via JS — no routing library.

## Domain Standards

- **Vaccination schedule**: Follows **IDAI (Ikatan Dokter Anak Indonesia)** 2023 guidelines, not WHO or CDC.
- **Growth charts**: Uses WHO weight-for-age percentiles (P3, P15, P50, P85, P97) as adopted by IDAI.
- **Feeding guidelines**: IDAI recommends exclusive breastfeeding for 6 months; formula volumes follow age-based IDAI recommendations.
- **Language**: UI is in Indonesian (Bahasa Indonesia).

## Deployment

Push to the `main` branch of `cadricad/rdarsono.github.io` to deploy via GitHub Pages. Development happens on feature branches and is merged via PR.
