# jonathangj-jpg.github.io

Personal homepage of Jonathan, live at https://jonathangj-jpg.github.io. Made for the SWE2021 Personal Homepage assignment.

Based on the [academicpages](https://github.com/academicpages/academicpages.github.io) template.

---
Add run, edit and deploy instructions to README
## Run locally

1. Install Ruby and Bundler.
2. In the project folder, install the dependencies listed in the `Gemfile`:
   ```bash
   bundle install
   ```
3. Start the site:
   ```bash
   bundle exec jekyll serve
   ```
4. Open http://localhost:4000 in your browser. Jekyll rebuilds the page when you save a file.

A `Dockerfile` and `docker-compose.yaml` are also included. The compose file maps port 4000 and keeps the container running (`sleep infinity`), so Jekyll has to be started inside the container, for example with `docker compose exec jekyll-site bundle exec jekyll serve -H 0.0.0.0`.

## Edit content

- Homepage text (introduction, education, projects, interests): `_pages/about.md`
- Site title, author name and sidebar links: `_config.yml` (restart the server after changing it)
- Images: the `images/` folder

## Deploy

The site is hosted on GitHub Pages. Pushing changes to the `master` branch makes GitHub rebuild the site, and the result appears at https://jonathangj-jpg.github.io after a few minutes.
