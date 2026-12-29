# AGY Market Catalog

Standalone daily-synced community plugin catalog repository for [AGY Market](https://github.com/Yawanaika/agy-market) (Google Antigravity).

Decoupled from the `agy-market` application repository so installed clients always receive fresh daily plugin listings without requiring a new app release, while keeping `agy-market`'s git history clean.

## Live Catalog Endpoints

All endpoints serve the same `agy-market/catalog/v1` JSON document (`plugins.json`):

- **GitHub Raw**: `https://raw.githubusercontent.com/Yawanaika/agy-market-catalog/main/plugins.json`
- **jsDelivr CDN** (recommended in China / global CDN, auto-purged after daily sync): `https://cdn.jsdelivr.net/gh/Yawanaika/agy-market-catalog@main/plugins.json`
- **GitHub Pages**: `https://yawanaika.github.io/agy-market-catalog/plugins.json`

## Repository Layout

- `plugins.json` — Daily synced community plugin catalog (`agy-market/catalog/v1`)
- `data/curated-plugins.json` — Curated first-party/featured plugins & bilingual categories
- `data/curated-seeds.json` — Curated GitHub seed repositories, search queries, and blocklist
- `scripts/sync-github-plugins.mjs` — Zero-dependency GitHub + npm plugin discovery & enrichment script
- `scripts/validate-catalog.mjs` — Zero-dependency schema, metadata & freshness validation gate (`E1`–`E10`)

## Submitting a Plugin / 提交插件

To register your Antigravity plugin so it appears immediately in the next daily sync:

1. Ensure your repository contains a valid `plugin.json` at the repo root (or standard plugin subpath) and add GitHub topic `antigravity-plugin` or `agy-plugin`.
2. Optionally open a Pull Request adding your repository to `data/curated-seeds.json` under `"seeds"`.
3. PR checks run automatically (`npm run validate`); once merged, the daily sync workflow updates `plugins.json` and purges CDN caches automatically.
