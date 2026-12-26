# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

GameNightGPT was shut down on December 26, 2026. This repo now publishes a two-page shutdown notice (`src/index.njk` and `src/404.njk`) at gamenightgpt.com. It is a static site built with Eleventy 3.x and Tailwind CSS 4.0.

The full marketing site (homepage partials, about, pricing, publishers, blog, privacy, terms, newsletter signup) was removed in the shutdown change. To restore it, check out commit `a4fd078`, the last version before the notice.

## Common Commands

```bash
# Development
npm start              # Start dev server with live reload (Eleventy + PostCSS watch)
make dev               # Alias for npm start

# Build
make build             # Production build (Eleventy + PostCSS)
npm run build          # Eleventy only
npm run build:css      # PostCSS only

# Test production build locally
make test              # Serves _site on port 8000

# Deployment
make deploy            # Build + create .nojekyll for GitHub Pages

# Other
make clean             # Remove _site directory
make install           # npm ci
```

## Architecture

**Static Site Generator**: Eleventy with Nunjucks templating

**Key files**:
- `src/index.njk` - The shutdown notice
- `src/404.njk` - Shown for every old URL; links back to the notice
- `src/_includes/layouts/base.njk` - The only layout
- `src/_data/site.json` - Global site metadata
- `src/css/main.css` - Tailwind + design system CSS

**CSS processing**: PostCSS processes `src/css/main.css` with Tailwind 4 and autoprefixer, outputs to `_site/css/style.css`.

Headings default to a dark color (`--text-heading`), so a heading on a dark background needs an explicit light color class such as `text-accent-gold` or `text-on-dark`.

## Design System

Custom CSS variables defined in `src/css/main.css`:
- `--bg-dark-coffee: #261C15` - Dark backgrounds
- `--bg-paper: #E6DFD0` - Light content areas
- `--accent-gold: #EAD4AA` - Primary accents
- `--accent-orange: #C25E00` - Secondary emphasis

Fonts: Rubik and Work Sans (loaded via Google Fonts in base layout)

Use design system variables instead of hardcoding colors.

## Deployment

GitHub Actions deploys to GitHub Pages on push to `main` branch. The workflow runs `npm ci`, builds, and deploys `_site/`.

## External Integrations

None. The newsletter (Buttondown), analytics and feedback forms were all removed.
