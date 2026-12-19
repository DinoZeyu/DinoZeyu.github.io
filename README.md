# Zeyu Han — personal academic website

Source of <https://dinozeyu.github.io>: home page, publications, CV and a small gallery, in English and Chinese.

Built with [Offprint](https://github.com/mouwumou/Offprint), the template our lab uses for personal sites (Astro, `scholar` theme). Everything personal lives in `site.yaml` and `content/`. The rest of the repository is the template as of commit `b68bff9` (2026-09-15), with one exception noted under [Deployment](#deployment).

## Edit the site

| To change | Edit |
| --- | --- |
| Name, title, photo, bio, links | `content/profile.yaml` |
| Papers | `content/publications.yaml` |
| CV: education, experience, teaching | `content/cv.yaml` (its publication list comes from `publications.yaml`) |
| Blocks on the home page | `content/home.yaml` |
| The Miscellanea page | `content/pages/winnie.en.md` and `content/pages/winnie.zh.md` |
| Images and other files | `content/assets/`, published under `/assets/…` |
| Navigation, languages, modules, redirects | `site.yaml` |

A text field takes either one string or `{ en: …, zh: … }`. Every file is checked against a schema when the site builds: a typo stops the build with a message that names the field, so a broken page is never published. `content/README.md` and `docs/CONTENT-CONTRACT.md` describe every field.

### Add a paper

Append an entry to `content/publications.yaml`:

```yaml
- key: han2027example # letters, digits and hyphens; becomes /publications/han2027example
  title: 'Paper title'
  authors: [Zeyu Han, Co Author]
  year: 2027
  venue: Conference or journal name
  type: conference # journal | conference | preprint | workshop | thesis
  selected: true
  arxiv: '2701.00001' # the id, not a URL
  doi: 10.1234/example # the id, not a URL
  code: https://github.com/…
  thumbnail: assets/publications/example.png
  abstract: >-
    The abstract of the paper, copied word for word.
```

- `abstract` is the paper's own abstract, not a summary of it. It is shown on the paper's page, and the same text is used for both languages. In a `>-` block, break lines at spaces only: a line break is read as one space.
- `pdf`, `code`, `data`, `slides`, `poster`, `video` and `website` must be full URLs. A file kept in this repository goes in `content/assets/` and is linked by its public address, for example `https://dinozeyu.github.io/assets/…`. Those addresses need updating if the site moves to another domain.
- Thumbnails are shown at 150 × 94 px and cropped to fit. The current ones are 600 × 376 px PNG or JPEG files in `content/assets/publications/`, most of them cut from a figure of the paper itself; `gcl.png` is cut from the framework figure in the talk slides for that paper (its first four columns). Two are schematics drawn for this site, because those papers have no public PDF: `cat-net.png` and `maboost.png`. Replace them with a real figure when one is at hand.
- `Zeyu Han` in an author list is set in bold. Other spellings to match are listed under `nameVariants` in `content/profile.yaml`.
- The BibTeX in the Cite dialog is generated from these fields. Add a `bibtex: |` block to supply your own, for example to include pages and publisher.

### Add a news item

Create `content/news.yaml`. The home page then shows a News section above the publications:

```yaml
- date: 2027-01-15
  text: { en: One line of news., zh: 一句话近况。 }
  href: /publications/han2027example # optional
```

## Preview locally

Needs Node 22 or newer and pnpm; `corepack enable` provides the pinned pnpm version.

```bash
pnpm install
pnpm dev             # http://localhost:4321, reloads on save
pnpm sync validate   # check content/ against the schemas
pnpm build:static    # the production build, in dist/
```

## Deployment

A push to `master` runs `.github/workflows/deploy-pages.yml`, which builds the site and publishes it to GitHub Pages. This requires **Settings → Pages → Build and deployment → Source** to be set to **GitHub Actions**.

That workflow is the one file that differs from the template: its trigger lists `master` next to `main`, because `master` is the default branch here.

Two addresses of the previous site keep working through `redirects` in `site.yaml`: `/winnie.html` and `/data/Zeyu_Han_CV.pdf`.

## Upgrade from the template

```bash
git clone https://github.com/mouwumou/Offprint.git ../Offprint
bash scripts/upgrade-from-template.sh ../Offprint
pnpm install --frozen-lockfile && pnpm sync validate && pnpm build:static
```

The script replaces everything except `site.yaml`, `content/`, `extensions/`, `README.md`, `CLAUDE.md` and `.env*`. Two things follow from that:

- It restores the template's `deploy-pages.yml`. Add `master` back to `on.push.branches` afterwards, or pushes stop deploying the site.
- It deletes files that the template does not have, including anything loose in the repository root. Keep your own files inside `content/`.

## License

The site engine is Offprint, under the MIT license in `LICENSE`. That license covers the code only. The text, photos and paper figures in `content/` remain the property of their authors and publishers.
