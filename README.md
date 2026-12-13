# Abhimanyu Singh Tanwar — Portfolio

Live at **https://abhimanyud3dx.github.io/**

Salesforce Practice Architect at TEKsystems · Application & System Architect ·
All Star Ranger · 23 Salesforce certifications · builder of
[SuperQbit](https://www.superqbit.com).

## How this site works

The live site is the static site in [`site/`](site/) — plain HTML, CSS and
JavaScript, no build step, no framework. Pushing changes under `site/` to
`main` deploys automatically to GitHub Pages via
[`.github/workflows/jekyll-gh-pages.yml`](.github/workflows/jekyll-gh-pages.yml)
(Actions → `upload-pages-artifact` → `deploy-pages`).

> Pages **Settings → Build and deployment → Source** must be **GitHub Actions**.
> The old LWC OSS app under `src/` is kept for reference only and is no longer
> built or deployed. The legacy `gh-pages` branch is retired.

To preview locally:

```bash
python3 -m http.server --directory site 8080
# open http://localhost:8080
```
