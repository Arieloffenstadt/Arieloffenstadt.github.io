# Leira — academic website

A personal academic website built with [Hugo](https://gohugo.io/) and the
[Congo](https://github.com/jpanther/congo) theme, deployed to GitHub Pages.

This is a **template**: the content is placeholder text. Replace it with your own.

> 📖 **New here? Start with [`GUIDE.md`](GUIDE.md)** — a complete, step-by-step
> walkthrough covering setup, editing every part of the site, previewing,
> deploying to GitHub Pages, and getting the site indexed by search engines.
> The sections below are a quick reference.

## Local preview

Install the [extended edition of Hugo](https://gohugo.io/installation/), then:

```bash
git clone --recurse-submodules <your-repo-url>
cd <your-repo>
hugo server
```

Open http://localhost:1313. If you cloned without `--recurse-submodules`, run
`git submodule update --init --recursive` first to fetch the Congo theme.

## What to customize

| What | Where |
| --- | --- |
| Name, headline, bio, photo, social links | `config/_default/languages.en.toml` |
| Site URL (`baseURL`) | `config/_default/hugo.toml` — replace `USERNAME` |
| Homepage intro text | `content/_index.md` |
| Publications & talks | `content/research/_index.md` |
| Navigation menu | `config/_default/menus.en.toml` |
| Profile photo | `assets/img/photo_leira.jpg` (update the `image` path in `languages.en.toml` if you rename it) |
| Favicons / app icons | `static/favicon*`, `static/android-chrome-*`, `static/apple-touch-icon.png`, `static/site.webmanifest` |
| Colors | `assets/css/schemes/custom.css` |
| Card / talk styling | `assets/css/custom.css` |

## Deploy to GitHub Pages

1. Push this repo to GitHub. For a user site, name the repo
   `<username>.github.io`.
2. In **Settings → Pages**, set **Source** to **GitHub Actions**.
3. The included workflow (`.github/workflows/hugo.yml`) builds and deploys on
   every push to `main`. It sets `baseURL` automatically, so the placeholder in
   `hugo.toml` only affects local previews.
