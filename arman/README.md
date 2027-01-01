# Arman Singh Jaryal’s Website

This repository contains the Jekyll source for Arman’s personal website and portfolio. It uses the [Jekyll Theme Yat](https://github.com/jeffreytse/jekyll-theme-yat) and is published with GitHub Pages.

## Project structure

- `_config.yml` — site settings, navigation, and deployment base URL
- `_data/translate_langs.yml` — languages shown in the Google Translate menu
- `_includes/` — shared page components, including the language selector
- `assets/` — styles, scripts, images, flags, and downloadable documents
- `blog/` and `blog.md` — blog posts and index
- `gallery/` and `gallery.md` — photo galleries
- `reports/` — reports and publications
- `code-map.html` — interactive map of project files and their links
- Root HTML and Markdown files — site pages

## Run locally

Requirements: Ruby, Bundler, and the dependencies in `Gemfile`.

```sh
bundle install
bundle exec jekyll serve
```

Open `http://localhost:4000/Aru/`. The `/Aru` path comes from the configured GitHub Pages base URL.

## Languages

The header language menu is configured in `_data/translate_langs.yml`. It uses Google Translate for page translation; Hindi is listed with the Indian flag in `assets/flags/india.png`.

## Analytics

The optional GoatCounter integration is configured with `goatcounter_code` in `_config.yml`. Set it to an empty string to disable tracking.

## Deployment

Push changes to the `main` branch to publish through the repository’s GitHub Pages setup.
