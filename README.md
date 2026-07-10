# DevConf 2026 — Conference Landing Page

A fully responsive landing page for a fictional developer conference, built with plain HTML & CSS — no frameworks, no JavaScript, no build step. Every layout here (Flexbox, Grid, responsive breakpoints) was written by hand as a front-end practice project.

![DevConf 2026 preview](./docs/preview.png)

## Overview

DevConf 2026 is a single-page conference site covering everything an attendee would look for: speakers, pricing tiers, session tracks, and venue details. It's built to be a clean reference for structuring a real-world marketing page — semantic sections, reusable card patterns, and a consistent color system throughout.

## Sections

- **Navbar** — logo, nav links, register CTA
- **Hero** — headline, tagline, background image with overlay
- **Speakers** — 4-speaker grid with role, name, and title
- **Pricing** — Standard / Pro / Team tiers with a highlighted middle card
- **Conference Tracks & Themes** — 6-track grid (Systems, Security, OOP, Python, C++, AI/ML)
- **Venue & Location** — address, schedule details, and an embedded map
- **Footer** — legal links and social icons

## Tech Stack

- **HTML5** — semantic structure
- **CSS3** — Flexbox & Grid, no preprocessor
- **[Font Awesome 7](https://fontawesome.com/)** — icons, loaded via CDN
- **Google Maps Embed** — venue map, no API key required
- No JavaScript, no dependencies to install

## Project Structure

```
devconf2026/
├── index.html
├── style.css
├── README.md
├── assets/
│   ├── logo.png
│   ├── logo-mini.png
│   ├── footer-logo.png
│   ├── banner.jpg
│   ├── andrej.png
│   ├── demis.png
│   ├── gary.png
│   └── mustafa.png
└── docs/
    └── preview.png
```

## Getting Started

No installation needed — it's a static site.

```bash
git clone https://github.com/mihrub/devconf2026.git
cd devconf2026
```

Then either open `index.html` directly in a browser, or serve it locally so relative asset paths behave consistently:

```bash
python3 -m http.server 8000
```

Visit `http://localhost:8000`.

## Notes

- All pricing, speaker, and venue details are placeholder content for a fictional event.
- The layout is fully responsive down to mobile widths; breakpoints are at 900px and 600px.
