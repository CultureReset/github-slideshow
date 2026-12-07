# github-slideshow

**What it is.** A copy of the GitHub Learning Lab course repository "Introduction to GitHub", which was originally published as `githubtraining/github-slideshow`. It is a small Jekyll site that shows a slide deck using reveal.js. The newest commit is from 2021-01-25 by the original GitHub Training authors. GitHub's API does not mark it as a fork, but its history is the upstream's, so it was probably imported or copied as is.

**What it does.** Jekyll turns each Markdown file in `_posts/` into one slide and renders them as a reveal.js presentation. The only slide is "Welcome to our slide deck!". It was used as a practice repository for learning Git and GitHub (branches, pull requests and similar), where a Learning Lab bot opened issues and pull requests.

**Status: snapshot of a training exercise, unrelated to the product.** Nothing here was written for A NEXT GENT. I did not build the site.

## Where it fits

Standalone. It has no connection to the Ghost box, Paperclip, approvals, CyberCheck or Gulf Coast Radar.

## How it works

1. `index.html` uses the `presentation` layout and loops over `site.posts` in reverse order, including `_includes/slide.html` for each one.
2. `_layouts/presentation.html` loads reveal.js and `_includes/head.html` and `_includes/script.html` add its scripts and the `Reveal.initialize` call, built from the `reveal:` block in `_config.yml` (linear transition, progress bar, slide numbers as `c/t`, size 1000 x 920).
3. `_layouts/slide.html` wraps one post as one slide. `_layouts/print.html` is the print layout.
4. `_posts/0000-01-01-intro.md` is the single slide: title "Welcome to our slide deck!" and the text "Use the right arrow to begin!".
5. `_config.yml` sets title `github-slideshow`, author `GitHubTeacher`, the kramdown Markdown engine, the rouge highlighter, the `jemoji` plugin, timezone Europe/Berlin and a commented-out `baseurl`.

## What's inside

| Path | What it holds |
| --- | --- |
| `README.md` | This file. It replaces the original Learning Lab welcome text, which introduced the course bot. |
| `_config.yml`, `Gemfile`, `Gemfile.lock` | Site config. Gems: `github-pages` (>= 207), `html-proofer` (>= 3.13.0), `tzinfo-data`. |
| `_includes/`, `_layouts/` | Slide, head and script fragments, and the `presentation`, `slide` and `print` layouts. |
| `_posts/0000-01-01-intro.md` | The one slide. |
| `index.html` | Builds the deck from all posts. |
| `node_modules/reveal.js/` | reveal.js 3.9.2 committed into the repo (about 130 files: CSS themes, `js/reveal.js`, fonts, plugins, tests). It is vendored third-party code, pinned by `package-lock.json`. |
| `script/` | `setup` (bundle install), `server` (`bundle exec jekyll serve`), `cibuild` (`jekyll build --baseurl "."` then `htmlproofer`), `stage` (deploy helper for an account named `training-staging`). |
| `.editorconfig`, `.gitignore`, `.gitmodules` (empty), `LICENSE` | Housekeeping. The license is MIT, copyright Thomas Friese. |

## Run / deploy

```bash
script/setup     # bundle install
script/server    # jekyll serve, then open http://localhost:4000
script/cibuild   # build and check links
```

It is meant for GitHub Pages. No env vars, no ports other than Jekyll's default, no Docker or CI config in the repo. I did not run any of these.

## Last month

Nothing. No commits since 2026-11-07. The history is the upstream's: about 15 commits by `githubteacher` and others, plus Dependabot and Snyk bot updates, from 2019 to 2021. The last is a Nokogiri 1.11.1 bump on 2021-01-25. Another branch, `docs/product-readme`, exists. I did not read it.

## Gaps and risks

- Unrelated to the product. A candidate to archive or delete.
- Old dependency pins (github-pages 207, Nokogiri 1.11.1 era). A rebuild would need updated gems.
- `node_modules/` is committed. This is intentional in the original course but unusual.
- No secrets found.
