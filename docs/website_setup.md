# Website setup: how the repos fit together

_Copy this file into any repo that publishes to `https://sameer-shah.github.io/`. It explains
the overall setup so each repo can be worked on on its own._

## The idea

Everything is hosted on **GitHub Pages**, under one address, but **each piece lives in its own
repo** and publishes itself.

- **`sameer-shah.github.io`** (the **skeleton repo**) is the *user site*. It's served at the
  root, `https://sameer-shah.github.io/`, and is only a **thin skeleton**: a landing page that
  links to everything else, plus shared files like `404.html`. No real content lives there.
  The landing page has your photo on the left with your name, an **About** section, a
  **Content** section (links to each page of the content site), a **Projects** section (one card
  per project) and a **Contact** section. About and Contact live only here.
- **`content`** (the **content repo**, renamed from `sameer-shah-website`) holds the real
  content (Hugo + PaperMod) and is served at `https://sameer-shah.github.io/content/`.
- **Every other repo** with Pages enabled is a *project site*, served automatically at
  `https://sameer-shah.github.io/<repo-name>/`. No configuration in the skeleton is needed for it
  to appear — the skeleton only needs a link to it.

```
https://sameer-shah.github.io/
├── /                        ← sameer-shah.github.io   (skeleton / landing page)
├── /content/                ← content                 (Hugo + PaperMod content site)
├── /<game-repo>/            ← one repo per game        (static export)
└── /<app-repo>/             ← one repo per app         (static export; may use Firebase as backend)
```

| Repo | Role | Stack | Backend |
|---|---|---|---|
| `sameer-shah.github.io` (skeleton repo) | Landing page, shared 404 | Plain static files in `site/`, workflow uploads only `site/` | — |
| `content` (content repo) | Content pages only: DS/ML/AI, sports, photography, Today I Learned, quotes (About and Contact are on the landing page) | Hugo + PaperMod (submodule) | — |
| Game repos (e.g. tic-tac-toe) | Browser games | Next.js static export (or any static build) | None |
| App repos (e.g. Track It Easy) | Utility apps | Next.js static export | Firebase Auth + Firestore, called from the browser |

## Rules for every repo

1. **The repo name is the URL path.** Renaming the repo changes the URL. Pick short, lowercase,
   hyphenated names (`tic-tac-toe`, not `studio_tic_tac_toe`). Don't name a repo after a folder
   that exists in the skeleton.
2. **Build for the subpath.** The site is served from `/<repo-name>/`, not `/`. Root-relative
   links like `/images/x.png` will break unless the build knows its base path:
   - Hugo: `baseURL = "https://sameer-shah.github.io/<repo-name>/"`, and use `relURL`/`absURL`.
   - Next.js: `basePath: '/<repo-name>'` in `next.config.ts`.
   - Vite: `base: '/<repo-name>/'`.
   - Plain HTML: use relative paths (`images/x.png`).
   The skeleton repo is the exception: it is served at `/`.
3. **Output must be static files.** GitHub Pages serves files only — no server code. For Next.js
   use `output: 'export'` and `images: { unoptimized: true }`; no API routes, server actions or
   middleware. Anything that needs a server goes to a backend service (e.g. Firebase) that the
   page calls from the browser.
4. **Deploy with GitHub Actions.** Settings → Pages → Source: **GitHub Actions**. A push to the
   default branch builds and deploys — **that is a production deploy**, there is no staging.
5. **Link it from the site.** Add the new project to the **Projects** section of
   `site/index.html` in the skeleton repo (`sameer-shah.github.io`), and/or to a page in the
   content repo.
6. **Check the Pages source before the first push.** Settings → Pages → Source must be
   **GitHub Actions**. If it's still "Deploy from a branch", GitHub also runs its own Jekyll
   build of the repo root, which can win the race and publish the README (and any other file)
   instead of your build. This happened once on the skeleton repo.

## Standard workflow

`.github/workflows/pages.yml` — adjust the build steps per stack:

```yaml
name: Deploy to GitHub Pages
on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          submodules: recursive   # needed for Hugo themes added as submodules

      # --- Next.js / Node ---
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: npm }
      - run: npm ci
      - run: npm run build        # with output: 'export' this writes ./out

      # --- Hugo (use instead of the Node steps) ---
      # - uses: peaceiris/actions-hugo@v3
      #   with: { hugo-version: '0.146.0', extended: true }
      # - run: hugo --minify --source hugo-site

      - uses: actions/upload-pages-artifact@v3
        with:
          path: ./out             # Hugo: ./hugo-site/public

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - id: deployment
        uses: actions/deploy-pages@v4
```

## Apps that use Firebase

Only the **hosting** moves to GitHub Pages; Firebase stays as the backend.

- The Firebase web config (`apiKey`, `projectId`, …) in the front-end is **public by design** —
  it's fine to commit. Security comes from **Firestore/Storage rules** and **Auth**, so keep
  those rules strict (users only reach their own data). Never commit service-account keys.
- In the Firebase console → Authentication → Settings → **Authorized domains**, add
  `sameer-shah.github.io`, or sign-in will fail from the new address.
- Firebase Hosting can be turned off once the GitHub Pages version works. Deploy Firestore rules
  separately (`firebase deploy --only firestore:rules`).

## Adding a new game or app — checklist

- [ ] Repo named for its URL path (short, lowercase, hyphenated)
- [ ] Build produces static files; base path set to `/<repo-name>/`
- [ ] `.github/workflows/pages.yml` added
- [ ] Site loads at `https://sameer-shah.github.io/<repo-name>/` with working assets and links
- [ ] If it uses Firebase: authorized domain added, rules reviewed
- [ ] Pages source set to **GitHub Actions** *before* the first push
- [ ] Linked from the skeleton's Projects section (`site/index.html`)
- [ ] This file copied into the repo

## Notes

- Repos are referred to as the **skeleton repo** (`sameer-shah.github.io`) and the **content
  repo** (`content`). Renaming a repo changes its URL; GitHub redirects the old repo URL for git,
  but **not** the old Pages URL, so update links (and local `git remote`s) after a rename.
- A project site without its own `404.html` falls back to the skeleton's `404.html`.
- A custom domain set on `sameer-shah.github.io` applies to all project sites too
  (`example.com/<repo-name>/`).
- Netlify and Firebase Hosting are no longer used for this site.
