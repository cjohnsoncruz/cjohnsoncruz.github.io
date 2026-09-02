# Current Website Setup and Functionality

This repository powers the personal academic website at
[`https://cjohnsoncruz.github.io`](https://cjohnsoncruz.github.io). It is a
static Jekyll site built from the **al-folio** academic-portfolio template and
customized for Carlos Johnson-Cruz, PhD.

## Technology and build setup

- **Site generator:** Jekyll, with Liquid templates and Kramdown Markdown.
- **Theme structure:** al-folio source is present in this repository rather
  than installed as a separate remote theme. Shared layouts are in
  `_layouts/`, reusable components in `_includes/`, and styles are authored in
  `assets/css/main.scss` and `_sass/`.
- **Ruby dependencies:** declared in `Gemfile`; they include the Jekyll
  plugins used for scholarly publications, feeds, archives, pagination,
  tabs, image processing, notebooks, sitemaps, and minification.
- **JavaScript tooling:** the only Node development dependencies are Prettier
  and its Liquid plugin. The production site uses bundled JavaScript plus
  selected CDN libraries configured in `_config.yml`.
- **Python dependency:** `nbconvert`, used when notebook content is built.
- **Container development:** `docker-compose.yml` starts the al-folio Docker
  image with the repository mounted at `/srv/jekyll`; the development server
  is exposed on port 8080 (with LiveReload on 35729). The project also has a
  Dockerfile for building an equivalent image.

### Build and deployment

The primary deployment workflow is `.github/workflows/deploy.yml`.

1. A qualifying push to `main` or `master` (or a manual workflow run) starts
   the workflow; pull requests are built but not deployed.
2. The workflow uses Ruby 3.3.5 and Python 3.13, installs `nbconvert`, runs
   `bundle exec jekyll build` in production mode, then removes unused CSS with
   PurgeCSS.
3. For non-pull-request runs, the generated `_site` directory is published by
   `JamesIves/github-pages-deploy-action`.

Other workflow files provide template maintenance/quality checks such as
accessibility, broken-link, formatting, Docker, and Lighthouse-related jobs.
`bin/cibuild` is the minimal local build command, while `bin/deploy` is an
older interactive `gh-pages`-branch deployment script. The GitHub Actions
workflow is the active automated deployment path.

## Site-wide configuration

`_config.yml` contains the public identity and feature switches:

- Site URL: `https://cjohnsoncruz.github.io` with an empty `baseurl`, so it is
  served from the account-site root.
- Identity: Carlos Johnson-Cruz; the title is set to `blank`, which makes the
  header render the configured first and last name.
- Connected public profiles: GitHub, LinkedIn, ORCID, and Google Scholar.
- The navigation is fixed; the footer is fixed; search, bibliography search,
  back-to-top control, dark mode, scroll progress indicator, medium-style
  image zoom, project category support, MathJax, and Masonry project layout
  support are enabled.
- ImageMagick responsive-image generation is enabled for images in
  `assets/img/`, producing WebP variants at 480, 800, and 1400 px. Images are
  lazy-loaded by default, with individual images able to opt out.
- Analytics, search-engine verification, Open Graph metadata, Schema.org
  markup, newsletter signup, Giscus comments, and video embedding for
  publication entries are currently disabled or unconfigured.

## Published pages and current content

| Route | Source | Current functionality |
| --- | --- | --- |
| `/` | `_pages/about.md` + `about` layout | Home/about page with profile photo, UCSF neuroscience/data-science biography, project links, embedded looping research video, zoomable analysis images, selected publications, and social/contact links. The news section is explicitly disabled on this page. |
| `/publications/` | `_pages/publications.md` | Renders `_bibliography/papers.bib` through Jekyll Scholar, grouped by year in reverse chronological order. It includes an in-page bibliography search. Two entries are marked selected and therefore also appear on the home page. |
| `/projects/` | `_pages/projects.md` | Supports Masonry-style cards filtered into `work` and `fun` categories from the `projects` collection. There are currently no files in `_projects/`, so no project cards are published. |
| `/repositories/` | `_pages/repositories.md` + `_data/repositories.yml` | Displays GitHub profile/repository information and profile trophies. The configured repositories are `plot_posthoc_test`, `movie_moods_of_SF`, and `covid_spread_and_business_revenue`. |
| `/cv/` | `_pages/cv.md` + `_data/cv.yml` | Renders an experience/CV page from structured YAML and offers the downloadable `assets/pdf/cv_pdf.pdf`. The CV covers experience, honors, interests, education, and hobbies. |
| `/news/` | `_pages/news.md` + `_news/` | Renders the announcements collection. The three current announcement files are inherited sample content dated 2015–2016. |
| `/404.html` | `_pages/404.md` | Shows a not-found message and redirects to the home page after three seconds. |

The navigation exposes About Me, publications, projects, repositories, and
experience. Search can be opened from the navbar (shown as `ctrl k`), and the
theme toggle supports system, light, and dark preferences stored in browser
local storage.

## Content model and editing guide

- **General/site settings:** edit `_config.yml` for contact information,
  social accounts, enabled features, URLs, and build behavior.
- **Home page:** edit `_pages/about.md`. Its YAML front matter controls the
  profile, selected-publication section, news section, and social links.
- **Publications:** add or update BibTeX entries in `_bibliography/papers.bib`.
  Add `selected={true}` to include an entry in the home-page selection.
- **CV:** edit `_data/cv.yml`; the `cv` layout converts its `map`,
  `time_table`, `nested_list`, and `list` sections into cards. Replace
  `assets/pdf/cv_pdf.pdf` when the downloadable CV changes.
- **Projects:** create Markdown files in `_projects/` with front matter such
  as `title`, `description`, `img`, `importance`, and `category` (`work` or
  `fun`). The existing `_drafts/1_project.md` is an unpublished template/example
  rather than an active project.
- **News and blog:** add dated Markdown files under `_news/` and `_posts/`.
  The only current blog post (`_posts/2024-05-01-tabs.md`) is a template demo
  of the Jekyll Tabs plugin; the configured blog name and description both say
  “under construction.”
- **Repositories:** update `_data/repositories.yml` to change profile or repo
  cards.
- **Media:** local photos, visualizations, video, audio, PDFs, and data live
  under `assets/`. The home page currently uses `prof_pic.jpg`, two research
  PNGs, and `c6_2 veh cells 16x speed.mp4`.

## Rendering behavior and reusable features

The default layout consistently assembles the header, page content, footer,
and optional feature scripts. It supplies responsive Bootstrap-based layout,
custom Sass styling, icon fonts, syntax highlighting, cache-busted local
assets, and a canonical URL.

The theme includes a wider set of reusable capabilities that are not all used
by the current content: responsive figures, publication details and badges,
repository cards, TOC sidebars, tabs, code highlighting/copy controls,
Jupyter notebook rendering, charts, diagrams, maps, image galleries, and
comments/newsletter integrations. Most are loaded only when a page’s front
matter requests them or when the related global feature is enabled.

## Repository-state notes

The repository contains both personal content and unmodified al-folio example
material. The current sample/template content includes the three news items,
the single tabs blog post, the project draft, the “under construction” project
and blog descriptions, and several demonstration assets. These are useful
references for future edits but should be replaced or removed if they are not
intended to appear on the public site.

There are no active project-collection files, so the public projects page is
currently structurally ready but content-empty. The home page is presently the
main curated portfolio surface.
