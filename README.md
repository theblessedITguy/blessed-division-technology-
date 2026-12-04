# Blessed Division Technology

The website is in `site/`. To preview it locally, run
`python3 -m http.server 8000 --directory site` and visit
http://localhost:8000/.

For deployment, enable GitHub Pages in the repository settings and select
**GitHub Actions** as the source. If the `github-pages` environment restricts
deployment branches, allow `main`. The Pages workflow deploys changes pushed
to `main` and can also be started manually from the Actions tab.
