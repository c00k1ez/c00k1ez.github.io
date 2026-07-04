# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a Jekyll-based personal website/blog (GitHub Pages), built on the remote **Minimal Mistakes** theme (`mmistakes/minimal-mistakes`, referenced via `remote_theme` in [_config.yml](_config.yml) rather than vendored into the repo). It is deployed via GitHub Pages, so theme layouts/includes/assets are not present locally — only overrides placed under `_includes`, `_layouts`, `_sass`, etc. would take effect, per Jekyll's theme-override mechanism.

Ruby version is pinned in [.ruby-version](.ruby-version) (3.4.10).

## Commands

Install dependencies:
```
bundle install
```

Run the site locally with live reload:
```
bundle exec jekyll serve --livereload
```

Build the static site (outputs to `_site/`, which is gitignored):
```
bundle exec jekyll build
```

There is no test suite, linter, or CI configuration in this repo.

## Architecture / Content Structure

- [_config.yml](_config.yml) — global site settings (title, author, theme skin, plugins, permalink structure, pagination). Note: this file is **not** reloaded by `jekyll serve`; restart the server after editing it.
- `_posts/` — blog posts, one file per post, named `YYYY-MM-DD-title.md`. Defaults for posts (layout, TOC, comments, sharing, etc.) are set centrally in `_config.yml` under `defaults` rather than per-file front matter.
- `_pages/` — standalone pages (e.g. `about.md`, `404.md`). This directory is explicitly added to `include:` in `_config.yml` since Jekyll ignores underscore-prefixed dirs by default. Pages set their own `permalink` in front matter.
- `_data/navigation.yml` — drives the top navigation menu consumed by the theme's header include (`main:` list of `title`/`url` entries).
- `_includes/head/custom.html` — theme override hook (included by the theme's `_layouts/default.html` right after `head.html`); currently used to load Google Fonts (Space Grotesk, Roboto Mono).
- `assets/images/` — static images (e.g. author bio photo referenced from `_config.yml`).
- `index.html` — intentionally empty front matter using `layout: home`; do not add content here, override the theme's home layout instead if changes are needed.

Enabled plugins (see `Gemfile` and `_config.yml` `plugins:`): `jekyll-paginate`, `jekyll-sitemap`, `jekyll-gist`, `jekyll-feed`, `jemoji`, `jekyll-include-cache`, `jekyll-algolia`.

Since the theme itself lives outside this repo (`remote_theme`), styling/layout changes require creating override files under the matching theme path (e.g. `_layouts/`, `_includes/`, `assets/css/`) rather than editing theme source directly.

### Custom skin ([assets/css/main.scss](assets/css/main.scss))

The site does **not** use one of Minimal Mistakes' built-in `minimal_mistakes_skin` options. Instead, `assets/css/main.scss` sets the theme's own Sass variables (colors, fonts, `$box-shadow`, base16 syntax-highlighting colors, `$max-width`) before `@import "minimal-mistakes"` — since those variables are declared `!default` in the theme, assigning them first makes the custom values win. This is the theme's documented way to fully re-skin without forking it.

That file also overrides `.sidebar__right` (the table-of-contents aside) and `.page` to render the TOC in the left margin instead of the theme's default right margin, by mirroring the original rules with the inline-start/inline-end logical properties swapped. This only takes effect at the `$large` breakpoint and up, matching the theme's own behavior of hiding/inlining the TOC on narrow viewports.

Because `assets/css/main.scss` is a Sass file processed through Jekyll's front matter (`---` / `---` at the top), building it requires a Ruby toolchain with a proper UTF-8 locale — the legacy Ruby `sass` gem (pulled in transitively by `github-pages`) mis-parses the theme's own partials under a `C`/`POSIX` locale. If `jekyll build`/`serve` fails with `Invalid US-ASCII character`, run with `LANG=en_US.UTF-8 LC_ALL=en_US.UTF-8` set (this is a local-machine locale issue, not something GitHub Pages hits).
