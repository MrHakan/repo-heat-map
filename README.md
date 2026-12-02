# repo-heat-map

A static dashboard of my public GitHub activity: commit heat maps, code churn, branches, pull requests, releases and outliers across all my repositories, precomputed by GitHub Actions and served on GitHub Pages.

[![Live demo](https://img.shields.io/badge/live%20demo-mrhakan.github.io%2Frepo--heat--map-22c55e?style=for-the-badge&logo=githubpages&logoColor=white)](https://mrhakan.github.io/repo-heat-map/)
![JavaScript](https://img.shields.io/badge/javascript-vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/data-GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

![repo-heat-map live page with the repository commit heat map](docs/screenshot.webp)

## What it shows

For every public, non-fork, non-archived repository of the user:

- **Repository x week commit heat map** for the last 52 weeks, plus weekly commits across all repos
- Rankings: most commits, branches, lines touched, files touched, tags and releases, highest PR merge rate
- **When commits land**: commits by weekday and hour, change-size distribution, commit message types (`feat`, `fix`, `docs`, ...)
- Branch topology, merge-commit share, PR outcomes and open vs closed issues
- Additions vs deletions, active weeks (consistency), files and lines per commit, commits per 30 days of repository age
- Code by language and an active / cooling / dormant breakdown
- Automatically detected outliers and oddities
- A sortable deep-stats table

## How it works

```text
GitHub Actions (daily, on push, or manual)
  └─ node scripts/generate-stats.mjs   # REST + GraphQL API, authenticated with GITHUB_TOKEN
       └─ data/stats.json              # written into the Pages artifact
            └─ index.html + app.js     # static page renders the JSON
```

The heavy API work happens once in CI, so visitors never hit the GitHub API or its rate
limits. The `data/stats.json` committed to the repository is an empty placeholder; the real
file only exists in the deployed site.

## Run it for your own account

Requirements: Node.js 18+ and a GitHub token (the GraphQL queries need one).

```bash
git clone https://github.com/MrHakan/repo-heat-map.git
cd repo-heat-map
GITHUB_TOKEN=<your token> GITHUB_USER=<your username> node scripts/generate-stats.mjs
python3 -m http.server 8000
```

Then open <http://localhost:8000>. The script makes many API requests for accounts with
lots of repositories; it reads at most 50 pages of commit history per repository.

To deploy your own copy, fork the repository, enable GitHub Pages with **GitHub Actions** as the
source, and change `GITHUB_USER` in `.github/workflows/pages.yml`.

## Data refresh

`.github/workflows/pages.yml` regenerates the statistics and redeploys the site:

- on every push to `main`
- manually via `workflow_dispatch`
- once a day at 03:23 UTC

## Project structure

| File | Purpose |
| --- | --- |
| `scripts/generate-stats.mjs` | Collects and aggregates repository statistics into `data/stats.json` |
| `index.html`, `app.js`, `styles.css` | The dashboard (no dependencies) |
| `data/stats.json` | Placeholder; generated during deployment |
