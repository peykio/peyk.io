# Peyk.io

Static landing page for Peyk.

## Stack

- Plain HTML + CSS
- No framework
- No JavaScript

## Project structure

- `index.html` - page markup and SEO metadata
- `styles.css` - all styles
- `public/` - fonts, icons, and image assets

## Run locally

Use any static file server from the project root.

Examples:

```bash
pnpm start
```

Then open http://localhost:3000.

## Lint

```bash
pnpm install
pnpm lint
```

Runs [Biome](https://biomejs.dev) on the HTML, CSS and JSON in the project root. CI runs the same command. The `*-options.html` scratch pages are skipped.

## Deploy

This repo can be deployed directly as a static site on Vercel.
