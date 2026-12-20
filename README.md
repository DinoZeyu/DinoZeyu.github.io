# Zeyu Han — personal academic website

Source of <https://dinozeyu.github.io>: home page, publications, CV and a small gallery, in English and Chinese.

Built with [Offprint](https://github.com/mouwumou/Offprint), the template our lab uses for personal sites (Astro, `scholar` theme). Everything personal lives in `site.yaml`, `content/` and `extensions/`. The rest of the repository is the template as of commit `b68bff9` (2026-09-15), apart from the two local changes listed under [Upgrade from the template](#upgrade-from-the-template).

## Edit the site

| To change | Edit |
| --- | --- |
| Name, title, photo, bio, links | `content/profile.yaml` |
| Papers | `content/publications.yaml` |
| The report on a paper's page (“Overview”) | `content/reports/<paper key>.en.md` and `<paper key>.zh.md` |
| CV: education, experience, teaching | `content/cv.yaml` (its publication list comes from `publications.yaml`) |
| Blocks on the home page | `content/home.yaml` |
| The Miscellanea page | `content/pages/winnie.en.md` and `content/pages/winnie.zh.md` |
| Images and other files | `content/assets/`, published under `/assets/…` |
| News on the home page | `content/news.yaml` |
| How the figure and the report on a paper's page are drawn | `extensions/components/PublicationFigure.astro` and `PublicationReport.astro` |
| How the header of the home page is drawn (links inside the bio) | `extensions/widgets/bio-header.astro` |
| How the News section is drawn | `extensions/widgets/news.astro` |
| How the list of papers on the home page is drawn (year headings) | `extensions/widgets/publication-list.astro` |
| Navigation, languages, modules, redirects | `site.yaml` |

A text field takes either one string or `{ en: …, zh: … }`. Every file is checked against a schema when the site builds: a typo stops the build with a message that names the field, so a broken page is never published. `content/README.md` and `docs/CONTENT-CONTRACT.md` describe every field.

### Put a link in the bio

A paragraph of `bio` in `content/profile.yaml` is plain text, with one addition: a link is written `[words](address)`, and only the words become a link.

```yaml
bio:
  - en: >-
      I am advised by
      [Dr. Jia Zhang](https://www.smu.edu/lyle/departments/cs/people/faculty/zhang-jia).
```

- Keep a link whole on one line. An `https://…` address opens in a new tab; an address that starts with `/` is a page of this site and follows the language of the page.
- No other Markdown is read: `**bold**` is printed as typed.
- The links are drawn by `extensions/widgets/bio-header.astro`, which takes the place of the template's header widget. Without that file the template draws the header itself and prints `[words](address)` as plain text. The news items use the same way of writing a link; both go through `extensions/components/InlineLinks.astro`.
- The description that search engines show for the home page is made from the first paragraph: it keeps the words of a link and drops the address.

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
  figure: assets/publications/figures/example.png
  figureCaption: 'Fig. 1: The caption printed with the figure'
  abstract: >-
    The abstract of the paper, copied word for word.
```

- `year` decides where the paper stands. The home page and the Publications page list the papers under a heading for each year, newest year first; inside a year they keep the order of this file. A paper of a new year gets its heading by itself. On the home page the headings come from `extensions/widgets/publication-list.astro`, which takes the place of the template's widget; without that file the template lists the papers there in one run, with no headings.
- `abstract` is the paper's own abstract, not a summary of it. It is shown on the paper's page, and the same text is used for both languages. In a `>-` block, break lines at spaces only: a line break is read as one space.
- `pdf`, `code`, `data`, `slides`, `poster`, `video` and `website` must be full URLs. A file kept in this repository goes in `content/assets/` and is linked by its public address, for example `https://dinozeyu.github.io/assets/…`. Those addresses need updating if the site moves to another domain.
- Thumbnails are shown at 150 × 94 px and cropped to fit. The current ones are 600 × 376 px PNG or JPEG files in `content/assets/publications/`, most of them cut from a figure of the paper itself; `gcl.png` is cut from the framework figure in the talk slides for that paper (its first four columns). Three are drawings made for this site. `cat-net.png` and `maboost.png` are schematics drawn from the abstract, because those papers have no public PDF; replace them with a real figure when one is at hand. `synthetic-math.png` is a flowchart of that paper's workflow, drawn from its text (Sections 3 to 5).
- `figure` is the picture on the paper's own page, between the links and the abstract; a click on it opens the image file. Use the whole figure that the thumbnail is cut from, about 1600 px wide, in `content/assets/publications/figures/`. `figureCaption` is the caption printed with that figure, in the paper's own words (only its first sentence when the caption runs long); like other text fields it takes one string or `{ en: …, zh: … }`. Both fields are optional: a paper without `figure` has no picture on its page. A `figure` path that points to no file stops the build. For the three drawings the figure is the same drawing at full size, and its caption says “schematic” where the others quote the paper; the drawings are rendered from `figures/cat-net.svg`, `figures/maboost.svg` and `figures/synthetic-math.svg` (to 1600 px wide for the figure, 600 px for the thumbnail).
- `Zeyu Han` in an author list is set in bold. Other spellings to match are listed under `nameVariants` in `content/profile.yaml`.
- The BibTeX in the Cite dialog is generated from these fields. Add a `bibtex: |` block to supply your own, for example to include pages and publisher.

### Write the report of a paper

Below the abstract, a paper's page shows a report under the heading “Overview” (“论文解读” on the Chinese page): the problem the paper takes on, how the method works and what the experiments show, in more detail than the abstract and in the language of the page. The abstract above it stays the paper's own text.

The report is Markdown, one file per paper and language, named after the paper's `key`:

```text
content/reports/han2027example.en.md
content/reports/han2027example.zh.md
```

- A paper that has only the English file shows it on the Chinese page as well. A paper with no file has no report. A file whose name matches no `key`, or no language of the site, stops the build.
- Start the headings at `##`. The reports written so far use `## The problem`, `## The approach`, `## Experiments and results` and `## Takeaways` (`## 研究问题`, `## 方法`, `## 实验与结果`, `## 小结`), and at most one small table.
- Take every statement and every number from the paper. The first line of a file is a comment, `<!-- Source: … -->`, that says what the report was written from; it is not shown on the page. Two reports, `han2026catnet` and `liu2026maboost`, were written from the abstract alone and should be rewritten when the paper is at hand. `han2026gcl` was written from the abstract, the talk slides and the README of the code repository.
- Markdown to watch: text between two `$` signs is set as a formula, so write “5 US dollars”; `~text~` is struck through; a colon directly followed by a word (`:note`) starts a directive, so keep the space after a colon; HTML tags are removed. In Chinese, keep the punctuation outside the bold marks (`**术语**：说明`), or the bold may not close.

### Add a news item

Add an entry to `content/news.yaml`. The home page shows the News section above the publications, newest first, and only the latest five (`count` in `content/home.yaml`); there is no page with the older ones.

```yaml
- date: 2027-01-15 # the day, as YYYY-MM-DD
  text:
    en: '[Paper title](/publications/han2027example) was accepted to Some Conference 2027!'
    zh: '[Paper title](/publications/han2027example) 被 Some Conference 2027 接收。'
```

- A link is written inside the text as `[words](address)`, so that only the paper's title is a link. An address that starts with `/` is a page of this site and follows the language of the page: on the Chinese home page the link above leads to `/zh/publications/han2027example`. Any other address, such as `https://arxiv.org/abs/…`, opens in a new tab.
- Put the text in single quotes: a title usually holds a colon, which YAML would otherwise read as the start of a field.
- The wording follows the lab's other sites: `… was accepted to <venue> <year>!` / `… 被 <venue> <year> 接收。` and `… was released on arXiv!` / `… 已上线 arXiv。`
- The section is drawn by `extensions/widgets/news.astro`, which takes the place of the template's news widget. Without that file the template draws the section itself and prints `[words](address)` as plain text.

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

That workflow differs from the template's in one place: its trigger lists `master` next to `main`, because `master` is the default branch here.

One address of the previous site keeps working through `redirects` in `site.yaml`: `/winnie.html`.

## Upgrade from the template

```bash
git clone https://github.com/mouwumou/Offprint.git ../Offprint
bash scripts/upgrade-from-template.sh ../Offprint
pnpm install --frozen-lockfile && pnpm sync validate && pnpm build:static
```

The script replaces everything except `site.yaml`, `content/`, `extensions/`, `README.md`, `CLAUDE.md` and `.env*`. This repository changes two of the files it replaces, so both changes have to be made again after an upgrade (`git diff` shows them as removed lines):

- `.github/workflows/deploy-pages.yml`: add `master` back to `on.push.branches`, or pushes stop deploying the site.
- `src/pages/[...lang]/publications/[key].astro`: the template's paper page has no place for a figure or a report, so four lines are added to it. Without them the site still builds, but the paper pages lose their figure and their report.

  ```astro
  import PublicationFigure from '../../../../extensions/components/PublicationFigure.astro'
  import PublicationReport from '../../../../extensions/components/PublicationReport.astro'
  ```

  at the end of the imports,

  ```astro
  <PublicationFigure publication={publication} lang={lang} />
  ```

  between `</header>` and the abstract, and

  ```astro
  <PublicationReport publication={publication} lang={lang} />
  ```

  after the abstract, just before `</article>`.

One more thing to know before running it:

- It deletes files that the template does not have, including anything loose in the repository root. Keep your own files inside `content/` or `extensions/`.

## License

The site engine is Offprint, under the MIT license in `LICENSE`. That license covers the code only. The text, photos and paper figures in `content/` remain the property of their authors and publishers.
