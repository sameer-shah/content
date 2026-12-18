# content

Content site for Sameer Shah — DS/ML/AI, sports, photography, Today I Learned and quotes. About and Contact
are on the landing page, not here.

Built with [Hugo](https://gohugo.io/) and the [PaperMod](https://github.com/adityatelange/hugo-PaperMod)
theme (a git submodule), and published on GitHub Pages at
**https://sameer-shah.github.io/content/**. The landing page at `https://sameer-shah.github.io/`
lives in the `sameer-shah.github.io` repo; see [docs/website_setup.md](docs/website_setup.md) for
how the repos fit together.

## Layout

| Path | Purpose |
|---|---|
| `hugo-site/config.toml` | Site config: `baseURL`, profile, social links, menu |
| `hugo-site/content/` | One Markdown file per page |
| `hugo-site/data/` | `quotes.yaml`, `til.yaml` — data for the quotes and Today I Learned pages |
| `hugo-site/layouts/shortcodes/` | `quote`, `quotes`, `til` shortcodes |
| `hugo-site/static/images/` | Profile photo |
| `.github/workflows/pages.yml` | Builds with Hugo extended 0.146.0 and deploys `hugo-site/public` |

## Working on it

```sh
git clone --recurse-submodules https://github.com/sameer-shah/content.git
cd content
hugo server --source hugo-site     # preview at http://localhost:1313/content/
```

- The site is served from the `/content/` subpath, so links and image paths in `config.toml` and
  content must **not** start with `/` (use `ds/`, `images/x.png`, or `relURL`/`absURL`).
- Pushing to `main` builds and deploys — it is a production deploy. Work on a branch.
- Settings → Pages → Source must be **GitHub Actions**.
