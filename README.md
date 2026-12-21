# Roh's Blog

A static site built with [Quarto](https://quarto.org). The repository root is
the Quarto project root; the rendered HTML is written to `_site/`, which is
gitignored.

## Layout

```
Mengarr.github.io/
├── _quarto.yml              site config: nav, theme, fonts, shared format
├── index.qmd                /index.html
├── about.qmd                /about.html
├── posts/                   /posts/*.html      (listing + posts)
├── projects/                /projects/*.html   (listing + project landing pages)
├── _includes/               partials; leading _ keeps them out of the output
├── _themes/                 palette files — switch the site colour here
├── _csl/                    citation styles (build-time input, never served)
├── assets/                  copied verbatim to _site/assets/
├── _freeze/                 execution cache — committed on purpose
├── _site/                   generated — gitignored
├── requirements.txt
└── .venv/                   local Python env — gitignored
```

Directories starting with `_` are never rendered or copied, which is what makes
`_includes/`, `_themes/`, and `_csl/` work. Everything else mirrors straight
onto a URL: `about.qmd` becomes `/about.html`, and
`posts/my-post/index.qmd` becomes `/posts/my-post/`.

## Setup

Requires [Quarto](https://quarto.org/docs/get-started/) and
[uv](https://docs.astral.sh/uv/).

```bash
uv venv .venv
uv pip install --python .venv/bin/python -r requirements.txt
```

## Build

Quarto needs to be pointed at this project's interpreter, otherwise it picks up
whatever `python3` is first on `PATH`:

```bash
export QUARTO_PYTHON="$PWD/.venv/bin/python"
```

Then:

```bash
quarto preview            # live reload at http://localhost:4200
quarto render             # one-off build into _site/
```

`quarto preview` is the normal way to work. To look at a finished build, serve
`_site/` over HTTP rather than opening the files via `file://`, which breaks
ES-module scripts and some relative links:

```bash
python3 -m http.server -d _site 8000
```

## Adding a post

Create `posts/my-post.qmd`, or `posts/my-post/index.qmd` if it has its own
images, data or `refs.bib`. Give it at least `title`, `date` and `description`
in the front matter; the home page and `/posts/` listings pick it up
automatically. Pages with plotly figures can opt into click-to-load
placeholders with:

```yaml
format:
  html:
    include-in-header:
      - ../_includes/_deferred-figures.html   # ../../ for a post in a folder
```

## Adding a page

Drop a `.qmd` anywhere in the project. It picks up the theme, fonts, and TOC
settings from `_quarto.yml` automatically; add it to the `navbar` there if it
should appear in the header.

## Notes

- **`output-dir` must stay inside the project root.** Pointing it outside
  (`../_site`) renders fine, but trips Quarto's guard against deleting
  directories outside the project, so stale `*_files` output is never cleared.
- **Execution is cached.** `freeze: auto` stores cell output in
  `_freeze/`, so pages are only re-executed when their source changes.
  Force a full rebuild with `quarto render --no-cache`.
- **External CDNs.** Pages pull MathJax (and plotly, on pages that use
  `_includes/_deferred-figures.html`) from CDNs, so the
  built site needs a network connection to render fully. Vendor them into
  `assets/` if that matters.

## Deploy

The site is built with a development build of Quarto
(`~/src/quarto-cli`, branch `pr-15245`), because it needs cross-references to
labelled rows of multi-row equations, which is not in a Quarto release yet. A
CI runner would install a release Quarto and render those equations wrongly, so
the site is rendered **locally** and only the finished HTML is pushed:

```bash
export QUARTO_PYTHON="$PWD/.venv/bin/python"
quarto publish gh-pages
```

This renders with the local Quarto, pushes `_site/` to the `gh-pages` branch
(adding `.nojekyll`), and GitHub Pages serves that branch
(Settings → Pages → Source: `gh-pages`). The site is served at
<https://mengarr.github.io>, which is also `website.site-url` in `_quarto.yml`
(needed for the RSS feed at `/posts/index.xml`).

Once the equation-row PR is merged and released, a release Quarto works too,
and publishing can move to a GitHub Actions workflow
(`quarto-dev/quarto-actions`).
