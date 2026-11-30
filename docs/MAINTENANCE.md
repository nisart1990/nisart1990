# Profile Maintenance Guide

Instructions for keeping the `nisart1990` GitHub profile README accurate and reliable over time.

## Updating Featured Repositories

1. Add only **public, verified** repositories that exist on `https://github.com/nisart1990`.
2. Update the repository table in `README.md` with exact names, descriptions, primary languages, star/fork counts, and last-updated dates.
3. Do not list private, planned, or uncreated projects as public repositories.

## Third-Party Statistics Services

The profile README integrates the following external SVG endpoints:

- **GitHub Stats &amp; Top Languages:** `https://github-readme-stats.vercel.app/`
- **Contribution Streak:** `https://streak-stats.demolab.com/`
- **Contribution Activity Chart:** `https://ghchart.rshah.org/22d3ee/nisart1990`

> Note: `github-readme-activity-graph.vercel.app` was tested during setup and returned HTTP `402 Payment Required`, so `ghchart.rshah.org` is used instead, alongside a collapsible `<details>` fallback summary in `README.md`.

### Periodic Verification

Periodically test the external endpoints in a browser or via HTTP GET to confirm they return `200 OK` with `image/svg+xml`. If any service becomes unavailable, replace or remove its `<img>` tag while keeping the `<details>` fallback intact.
