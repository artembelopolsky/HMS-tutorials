# HMS Python Tutorials

Getting-started tutorials for *Python* at the Human Movement Sciences department. They are meant to ease the transition from *Matlab* to *Python* and to standardize how we set up and use Python. They are written for people with little or no programming experience.

**Read the tutorials:** https://artembelopolsky.github.io/HMS-tutorials/

## Contents

| File | Page |
|------|------|
| `index.md` | Home / welcome |
| `install.md` | Installing Python with Anaconda |
| `set_env.md` | Setting up a conda environment |
| `spyder.md` | Working in the Spyder editor |
| `plot.md` | Plotting with Matplotlib (draft, not published yet) |

Screenshots used in the pages live in `images/`.

## Editing the tutorials

Each page is a Markdown file with a small header (front matter) at the top:

```yaml
---
title: Install      # name shown in the navigation menu
layout: home
nav_order: 2        # position in the navigation menu
---
```

- **Edit a page:** change its `.md` file.
- **Add a page:** create a new `.md` file with the header above and pick a `nav_order`.
- **Hide a draft:** comment out the header (as in `plot.md`), and the page won't be published.

When a change is merged into `main`, GitHub Actions rebuilds and publishes the site automatically. This usually takes a minute or two. Follow it in the **Actions** tab under *Deploy Jekyll site to Pages*.

## Previewing locally (optional)

The site is built with [Jekyll] and the [Just the Docs] theme.

With Ruby installed (version in `.ruby-version`):

```sh
bundle install
bundle exec jekyll serve
```

Without Ruby, using Docker:

```sh
docker run --rm -p 4000:4000 -v "$PWD":/site -w /site ruby:3.4 \
  sh -c "bundle install && bundle exec jekyll serve --host 0.0.0.0"
```

Then open http://localhost:4000.

## Maintenance

- **Dependencies:** [Dependabot](.github/dependabot.yml) opens one grouped pull request per week for the Ruby gems and one per month for the GitHub Actions. If the *CI* check passes, merge it. If PRs are ignored for a long time, GitHub pauses Dependabot. You can resume it under *Insights → Dependency graph → Dependabot*.
- **Ruby version:** set in `.ruby-version`, which Dependabot does not update. Check about once a year that it is still [supported](https://www.ruby-lang.org/en/downloads/branches/) (3.4 is supported until about March 2028).
- **Workflows:** `.github/workflows/ci.yml` builds the site on every pull request, and `.github/workflows/pages.yml` publishes it from `main`.

## License

[MIT](LICENSE). This site is based on the [just-the-docs template](https://github.com/just-the-docs/just-the-docs-template). The deployment workflow is based on GitHub's [starter workflows](https://github.com/actions/starter-workflows/blob/main/pages/jekyll.yml).

[Jekyll]: https://jekyllrb.com
[Just the Docs]: https://just-the-docs.github.io/just-the-docs/
