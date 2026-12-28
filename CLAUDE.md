# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Single-page static website for **Vallabha Systems Limited**, an Irish software solutions company founded by Dr. Premnath Narayanan, Ph.D. No build tools, bundlers, or server-side components — just a self-contained `index.html`.

## Development

Open `index.html` directly in a browser. No build step required.

```bash
open index.html       # macOS
xdg-open index.html   # Linux
```

## Architecture

- **Single file**: All HTML, CSS, and content live in `index.html`
- **No JavaScript**: Pure CSS for all interactions (hover effects, smooth scroll)
- **Fonts**: Google Fonts (Lato) loaded via CDN
- **Responsive**: CSS media queries at 768px and 480px breakpoints
- **Color system**: CSS custom properties defined in `:root` — `--navy`, `--teal`, `--cyan` are the primary brand colors

## Page Sections

`nav` → `hero` → `#about` → `#projects` → `#research` → `#contact` → `footer`

## External Links

- AI Engineering Enablement training: `p2p.vallabhasystems.com`
- Learning site (overview of both courses): `learn.vallabhasystems.com` (separate repo `vallabha108/vallabhasystems-learning`, local copy in `../vallabhasystems_learning`); `/learning/` here only redirects to it
- Quantum Computing training: `qubits.vallabhasystems.com` (`quantum.vallabhasystems.com` redirects there)
- Ph.D. Thesis: `nrcf-ph-d-thsis-v1.vercel.app`
- AI Consultancy site: `consultancy.vallabhasystems.com` (separate repo `vallabha108/vallabhasystems-consultancy`, local copy in `../vallabhasystems_consultancy`)
