# Building your academic website — complete guide

This is a personal academic website built with **[Hugo](https://gohugo.io/)** (a
static-site generator) and the **[Congo](https://jpanther.github.io/congo/)**
theme, hosted for free on **GitHub Pages**. Right now it contains placeholder
text — this guide walks you through turning it into *your* site, previewing it
as you work, publishing it, and getting it found online.

No prior web-development experience is needed. You'll mostly edit plain-text
files (Markdown for content, TOML for settings) in a code editor.

## Contents

1. [How it works](#1-how-it-works)
2. [One-time setup](#2-one-time-setup)
3. [Completing the website](#3-completing-the-website)
4. [Previewing locally while you edit](#4-previewing-locally-while-you-edit)
5. [Publishing to GitHub Pages](#5-publishing-to-github-pages)
6. [Getting it found (referencing & SEO)](#6-getting-it-found-referencing--seo)
7. [Updating later & troubleshooting](#7-updating-later--troubleshooting)

---

## 1. How it works

- You write content in **Markdown** and settings in **TOML** files.
- **Hugo** compiles those into a plain, fast website (static HTML/CSS) — there
  is no database and no server code to maintain.
- **Congo** is the theme that gives the site its look.
- **GitHub** stores your files. A small automation (a "GitHub Action", already
  included in `.github/workflows/hugo.yml`) rebuilds and republishes the site
  **automatically every time you push a change**. You never build or upload by
  hand.

The typical loop once set up: *edit a file → preview locally → commit & push →
it's live in a minute or two.*

---

## 2. One-time setup

### 2.1 Requirements

You only need to install **two** things to start working on the site — and
**nothing else** (no Node.js, npm, Python, Ruby, or other packages):

| Tool | What it's for | When you need it |
| --- | --- | --- |
| **Hugo — *extended* edition** | Building & previewing the site on your machine | From the start |
| **A text editor** (e.g. [VS Code](https://code.visualstudio.com/), free) | Editing the files | From the start |
| **Git** + a free [GitHub account](https://github.com/join) | Publishing the site online | Only for deploying (§5) |

> **Why the *extended* edition?** The theme uses features (Sass/asset processing
> and image handling) that only Hugo's *extended* edition includes. The ordinary
> edition will fail to build.
>
> **No build tools required.** The theme ships its stylesheet **already
> compiled**, so you do *not* need Node.js/npm, Tailwind, or PostCSS. (If you
> notice a `package.json` inside `themes/congo/`, that's only used by the
> theme's own authors — you never run it.)

### 2.2 Install Git

| OS | Command |
| --- | --- |
| macOS | `brew install git` (or run `xcode-select --install`) |
| Windows | `winget install Git.Git` (or download from [git-scm.com](https://git-scm.com/download/win)) |
| Linux (Debian/Ubuntu) | `sudo apt install git` |

Set your name/email once:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### 2.3 Install Hugo (extended)

| OS | Command |
| --- | --- |
| macOS | `brew install hugo` |
| Windows | `winget install Hugo.Hugo.Extended` (or `choco install hugo-extended`) |
| Linux | `sudo snap install hugo` — or download `hugo_extended_<version>_linux-amd64.deb` from the [Hugo releases page](https://github.com/gohugoio/hugo/releases) and install it |

Verify it worked — the word **`extended`** must appear:

```bash
hugo version
# hugo v0.147.x ... +extended ...
```

Use a recent version (v0.147 or newer) to match the deployment pipeline.

### 2.4 Get the project files

**If you received this project as a zip file** (e.g. by email): just unzip it
somewhere convenient. Everything you need — *including the Congo theme* — is
already inside, so you can start editing right away. Skip ahead to
[§3](#3-completing-the-website); you only need Git later, when you publish (§5).

**If instead you're starting from a Git repository**, the theme is included as a
git *submodule* (a repo nested inside the repo) and must be pulled in:

```bash
git clone --recurse-submodules <YOUR-REPO-URL>
cd <your-repo-folder>
# If you already cloned without --recurse-submodules, run this once:
git submodule update --init --recursive
```

---

## 3. Completing the website

### 3.1 Folder map

| Folder / file | What it's for | Edit it? |
| --- | --- | --- |
| `config/_default/` | All site settings | ✅ yes |
| `content/` | Your pages, written in Markdown | ✅ yes |
| `assets/img/` | Images Hugo processes (your photo) | ✅ yes |
| `assets/css/` | Custom styles & color scheme | ✅ occasionally |
| `static/` | Files served as-is (favicons, PDFs) | ✅ yes |
| `layouts/` | Small template tweaks | ⚠️ advanced |
| `themes/congo/` | The theme itself | ❌ never edit |
| `.github/workflows/` | The auto-deploy automation | ❌ leave alone |

### 3.2 Your name, bio, photo & links — `config/_default/languages.en.toml`

This is the most important file. Each field:

```toml
title = "Leira"                       # browser tab + site title
description = "Personal academic website"   # used by search engines / previews

[params.author]
  name = "Leira"                      # shown on the homepage
  image = "img/photo_leira.jpg"       # path is relative to assets/
  headline = "PhD Student"            # one line under your name
  bio = "Short bio ..."               # supports Markdown, incl. [links](url)
  links = [
    { email = "mailto:you@example.com" },
    { google-scholar = "https://scholar.google.com/citations?user=XXXX" },
    { github = "https://github.com/you" },
    { linkedin = "https://www.linkedin.com/in/you/" },
  ]
```

**Social links:** each entry is `{ icon-name = "url" }`. The icon name must be
one the theme knows. Available ones include:
`email`, `phone`, `github`, `gitlab`, `linkedin`, `google-scholar`, `orcid`,
`researchgate`, `mastodon`, `bluesky`, `x-twitter`, `instagram`, `youtube`,
`link`, `globe` (and ~70 more in `themes/congo/assets/icons/`). Add, remove, or
reorder lines freely.

### 3.3 Homepage intro — `content/_index.md`

The text and bullet list shown next to your photo. Plain Markdown:

```markdown
---
title: "Home"
---

Hi, I am **Your Name**. A short introduction...

My research interests include:
- First interest — description.
- Second interest — description.
```

### 3.4 Publications & talks — `content/research/_index.md`

This page mixes Markdown with small HTML blocks that give the cards and
separators their styling. **To add an entry, copy an existing block** and edit
the text.

A publication card:

```html
<div class="pub-card">

**Paper title.**

Author One, Author Two.

*Journal or venue*, 2026.
[[arXiv](https://arxiv.org/abs/XXXX)]

</div>
```

A talk, grouped under a year heading:

```html
<h3 class="year-label">2026</h3>

<div class="talk-entry">

**Talk title.**

Speaker.

*Event*, March 2026, City, Country.

</div>
```

Notes:
- Leave a blank line after `<div ...>` and before `</div>` so Markdown inside
  (bold, links) renders.
- Add `class="talk-entry last"` on the **final** talk to remove its bottom
  border.
- `[[label](url)]` is how the `[arXiv]` / `[slides]` links are made.

### 3.5 The navigation menu — `config/_default/menus.en.toml`

Each `[[main]]` block is a menu item, ordered by `weight` (smaller = further
left).

**Re-add a CV link:** put your `CV.pdf` in `static/`, then add:

```toml
[[main]]
  name = "CV"
  url = "/CV.pdf"
  weight = 20
  [main.params]
    target = "_blank"
```

**Add a whole new page** (e.g. Teaching):

1. Create `content/teaching/_index.md` with front matter:
   ```markdown
   ---
   title: "Teaching"
   layout: "simple"
   ---
   Your content here.
   ```
2. Add a menu item pointing to it:
   ```toml
   [[main]]
     name = "Teaching"
     pageRef = "teaching"
     weight = 15
   ```

### 3.6 Your photo — `assets/img/`

Replace `assets/img/photo_leira.jpg` with your own image (a square photo works
best). If you rename it, update `image = "img/..."` in
`languages.en.toml`. **Keep it in `assets/img/`**, not `static/` — Hugo needs to
resize it there.

### 3.7 Favicons (browser-tab icon) — `static/`

The tab/app icons are the files `favicon.ico`, `favicon-16x16.png`,
`favicon-32x32.png`, `apple-touch-icon.png`, `android-chrome-192x192.png`,
`android-chrome-512x512.png`, plus `site.webmanifest`. The current ones are a
placeholder "L". To make your own, generate a set with a tool like
[realfavicongenerator.net](https://realfavicongenerator.net/), drop the files
into `static/` (same names), and update the `name` / `short_name` in
`static/site.webmanifest`.

### 3.8 Colors & styling

- **Quick:** switch `colorScheme` in `config/_default/params.toml` to a
  [built-in Congo scheme](https://jpanther.github.io/congo/docs/color-schemes/)
  (e.g. `"ocean"`, `"forest"`, `"fire"`).
- **Custom:** edit the RGB values in `assets/css/schemes/custom.css` (this
  template's scheme). Card/heading styles live in `assets/css/custom.css`.

---

## 4. Previewing locally while you edit

From the project folder:

```bash
hugo server
```

Open **http://localhost:1313** in your browser. The page **reloads
automatically** every time you save a file, so keep it open while you edit.
Press **Ctrl+C** in the terminal to stop it.

To also preview pages marked as drafts, run `hugo server -D`.

---

## 5. Publishing to GitHub Pages

### 5.1 Create the GitHub repository

For a personal site, create a repo named **exactly** `<username>.github.io`
(this gives you the address `https://<username>.github.io`). Create it
**empty** — no README, license, or `.gitignore` — so it doesn't conflict with
these files.

> A normal repo name also works but produces a "project" address like
> `https://<username>.github.io/<repo>/`. The user-site name above is simplest.

### 5.2 Push your code

If your project folder isn't a Git repository yet (for example, you started from
a zip), initialize it and make a first commit:

```bash
git init -b main
git add -A
git commit -m "Initial commit"
```

Then connect it to your empty GitHub repo and upload:

```bash
git remote add origin https://github.com/<username>/<username>.github.io.git
git push -u origin main
```

When prompted for a password, GitHub requires a **Personal Access Token**, not
your account password. Create one at **GitHub → Settings → Developer settings →
Personal access tokens → Fine-grained tokens**, granting it access to this
repository. Paste the token as the password. (Alternatively,
[set up SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)
and use the `git@github.com:...` remote URL.)

### 5.3 Turn on GitHub Pages

In the repository on GitHub: **Settings → Pages → Build and deployment →
Source → "GitHub Actions"**. That's all — the included workflow does the rest.
(You don't pick a branch; the Action publishes automatically.)

### 5.4 Watch it deploy

Open the **Actions** tab. After each push, the workflow installs Hugo, pulls the
theme, builds the site, and deploys it. When it finishes (green check), your
site is live at `https://<username>.github.io`.

### 5.5 Set your real URL

Edit `config/_default/hugo.toml` and set `baseURL` to your address, e.g.:

```toml
baseURL = "https://<username>.github.io/"
```

The deploy workflow sets this automatically at build time, so the site works
even if you forget — but setting it keeps local builds and the SEO metadata
(canonical links, sitemap, RSS) correct.

---

## 6. Getting it found (referencing & SEO)

"Referencing" the site means making it discoverable and linking it from your
academic identity.

### 6.1 Set the correct `baseURL`

Do §5.5 first. Search engines and the auto-generated sitemap use it to form the
canonical address of every page.

### 6.2 Sitemap & robots.txt — already done

Hugo automatically generates:
- `https://<your-site>/sitemap.xml` — the list of pages for search engines.
- `https://<your-site>/robots.txt` — crawler rules (`enableRobotsTXT` is on).

You don't create these; they appear on deploy.

### 6.3 Register with Google (Search Console)

To have Google index the site and to submit your sitemap:

1. Go to [Google Search Console](https://search.google.com/search-console) and
   **Add property → URL prefix**, entering your full site URL.
2. Choose the **"HTML tag"** verification method. Google shows a tag like
   `<meta name="google-site-verification" content="ABC123..." />`.
3. Copy **only the code** (`ABC123...`) and add it to
   `config/_default/params.toml`:
   ```toml
   [verification]
     google = "ABC123..."
   ```
   (The theme also supports `bing`, `pinterest`, and `yandex` the same way.)
4. Commit, push, wait for the deploy to finish, then click **Verify**.
5. Once verified, go to **Sitemaps** and submit `sitemap.xml`.

> Alternative: the "HTML file" method also works — download Google's
> `googleXXXX.html` verification file and place it in `static/` (it will be
> served at the site root), then push and verify.

### 6.4 Link it from your profiles (the strongest signal)

Add your site's URL to:
- Your **Google Scholar** profile ("Homepage").
- **ORCID**, **ResearchGate**, **LinkedIn**, your **GitHub** profile.
- Your **university / lab** page and your **email signature**.
- The author affiliation/footnote on your papers when possible.

These backlinks are what actually make the site "referenced" and help search
ranking.

### 6.5 Optional: custom domain

If you own a domain (e.g. `yourname.com`), set it under **Settings → Pages →
Custom domain**; GitHub will guide the DNS setup. Then update `baseURL`
accordingly. See
[GitHub's custom-domain docs](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site).

---

## 7. Updating later & troubleshooting

**To make any future change:** edit files → `hugo server` to preview → then:

```bash
git add -A
git commit -m "Describe your change"
git push
```

The site redeploys automatically in ~1–2 minutes.

**Common issues**

| Symptom | Fix |
| --- | --- |
| Site has no styling / build error mentioning CSS or transpile | You installed the non-extended Hugo. Install the **extended** edition (§2.3). |
| Theme/layout missing after cloning from Git (not the zip) | Run `git submodule update --init --recursive` (§2.4). |
| Broken links or 404s after deploy | `baseURL` or repo name is wrong (§5.5). |
| Changes don't show up | Wait for the Action to finish (Actions tab), then hard-refresh: Ctrl/Cmd+Shift+R. |
| Markdown inside a `<div>` card isn't rendering | Leave a blank line after the opening `<div>` and before `</div>` (§3.4). |

**Documentation**

- Hugo: <https://gohugo.io/documentation/>
- Congo theme: <https://jpanther.github.io/congo/docs/>
