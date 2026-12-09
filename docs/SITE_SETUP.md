# Zijun Xie's academic website

This site uses al-folio v1 with its existing gem-based runtime. Content is primarily in English.
The canonical URL is `https://universe099.github.io` and `_config.yml` sets `baseurl: ""`.

## Content

| Page     | Source                                | Current state                                                  |
| -------- | ------------------------------------- | -------------------------------------------------------------- |
| About    | `_pages/about.md`                     | Name and confirmed research interests; no photo or affiliation |
| Projects | `_pages/projects.md` and `_projects/` | Empty state; no sample projects                                |
| Blog     | `_pages/blog.md` and `_posts/`        | Empty state; no sample posts or external feeds                 |
| CV       | `_pages/cv.md`                        | Markdown placeholder; no unconfirmed biography or PDF          |

Research interests: AI Infrastructure, Efficient LLM Inference, Computer Architecture, Memory Systems, and CXL.

The main navigation contains About, Projects, Blog, and CV. The utility 404 page is also retained.
The original dark mode, responsive theme, Markdown processing, and gem/plugin wiring are preserved.
No local layout, include, Sass, or JavaScript overrides were created, and no dependencies were added.

Default publications, projects, posts, news, teaching entries, book entries, demo pages, and associated sample assets were removed.
The bibliography is empty apart from a maintenance comment. CV data, JSON Resume, coauthors, venues, citations, and repository data contain no sample achievements.
Only the confirmed GitHub username is present in `_data/socials.yml`; the About social block is disabled.
Schools, contact information, papers, photos, and research achievements are intentionally absent until confirmed.

## Editing later

- Edit `_pages/about.md` for the introduction and research interests.
- Add project Markdown files in `_projects/`; the existing project-card templates are retained.
- Add posts as `_posts/YYYY-MM-DD-title.md` with `layout: post`, a title, and a date. The blog lists all posts by default.
  To enable pagination later, change `pagination.enabled` in `_pages/blog.md` to `true`.
- Edit `_pages/cv.md` directly for a Markdown CV. The original CV gem is still available: switch to `layout: cv`
  and `cv_format: rendercv` only after filling `_data/cv.yml` with confirmed details.
- Add only confirmed papers to `_bibliography/papers.bib`. A publications page and the About selected-papers block can be restored when needed.
- Add a real photo only after it is provided. Responsive image generation is disabled until images and ImageMagick are available.
- CV PDF generation and Scholar citation updates are manual workflows until their input data is ready.

## Local validation

Install Ruby and Bundler before running Jekyll. The existing deployment workflow selects Ruby 3.3.5;
`Gemfile.lock` records Bundler 4.0.6. Use the lockfile's Ruby compatibility requirements when preparing the environment.

```bash
bundle install
npm ci
npm run lint:prettier
npm run lint:style-contract
bundle exec al-folio upgrade audit --no-fail
bundle exec jekyll build
bundle exec jekyll serve
```

For PowerShell, use `$env:JEKYLL_ENV = "production"` before the build to match the deployment environment.
The local URL is `http://localhost:4000/`. The bootstrap skill's template command with `--baseurl /al-folio`
does not apply to this root-domain site; build with the configured empty base URL.

### Results from this initialization

- `npm ci`: passed using the existing lockfile; no package or dependency changes.
- `npm run lint:prettier -- --end-of-line auto`: passed. The default `npm run lint:prettier` reports existing
  Windows CRLF line endings in untouched files. No unrelated files were reformatted.
- `npm run lint:style-contract`: passed.
- YAML/JSON and content assertions: passed for identity, URLs, all five interests, navigation, empty collections,
  cleared sample data, workflow syntax, the deployment branch, and the pull-request deployment guard.
- Dependency/runtime comparison against `HEAD`: passed; gem wiring, theme libraries, and Markdown settings are unchanged.
- `git diff --check`: passed.
- `bundle exec jekyll build` and `bundle exec al-folio upgrade audit --no-fail`: attempted but could not start because
  `bundle` is not installed or available on `PATH`. Ruby, RubyGems, and Docker were also not found on `PATH`.
  Jekyll rendering, responsive behavior, and dark-mode interaction have therefore not been tested in a browser.

## Deployment configuration

`.github/workflows/deploy.yml` builds with the site's own `_config.yml`, without overriding `url` or `baseurl`.
It uses the existing Ruby/Jekyll workflow and deploys `_site` to `gh-pages`; deployment is skipped for pull requests.
It no longer fills in an unconfirmed Giscus configuration. The repository remote is
`https://github.com/universe099/universe099.github.io.git`.

When publication is authorized in a future session, check GitHub Settings manually:

- Actions must permit the workflow's `contents: write` permission.
- Pages should use **Deploy from a branch**, branch **gh-pages**, folder **/(root)**, matching `docs/QUICKSTART.md`.

These remote settings have not been inspected or changed. No commit, push, workflow dispatch, or publication was performed during initialization.

## Information to confirm

- Final display name and a short biography.
- Affiliation, education, experience, and dates for the CV.
- Public email and any additional social or academic profiles.
- Projects and papers, including authorship, dates, and public links.
- Optional profile photo and an approved CV PDF.
- Initial blog content and whether comments are wanted.

## File manifest

M = modified, A = added, D = deleted. Paths are relative to the repository root.

Modified and added files:

```text
M  .github/workflows/deploy.yml
M  .github/workflows/render-cv.yml
M  .github/workflows/update-citations.yml
M  _bibliography/papers.bib
M  _config.yml
M  _data/citations.yml
M  _data/coauthors.yml
M  _data/cv.yml
M  _data/repositories.yml
M  _data/socials.yml
M  _data/venues.yml
M  _pages/about.md
M  _pages/blog.md
M  _pages/cv.md
M  _pages/projects.md
M  assets/json/resume.json
A  _books/.gitkeep
A  _news/.gitkeep
A  _posts/.gitkeep
A  _projects/.gitkeep
A  _teachings/.gitkeep
A  docs/SITE_SETUP.md
```

Removed template content and assets:

```text
D  _books/the_godfather.md
D  _news/announcement_1.md
D  _news/announcement_2.md
D  _news/announcement_3.md
D  _pages/about_einstein.md
D  _pages/books.md
D  _pages/dropdown.md
D  _pages/news.md
D  _pages/plugins.md
D  _pages/profiles.md
D  _pages/publications.md
D  _pages/repositories.md
D  _pages/teaching.md
D  _posts/2015-03-15-formatting-and-links.md
D  _posts/2015-05-15-images.md
D  _posts/2015-07-15-code.md
D  _posts/2015-10-20-disqus-comments.md
D  _posts/2015-10-20-math.md
D  _posts/2018-12-22-distill.md
D  _posts/2020-09-28-twitter.md
D  _posts/2021-07-04-diagrams.md
D  _posts/2022-02-01-redirect.md
D  _posts/2022-10-15-rtl.md
D  _posts/2022-12-10-giscus-comments.md
D  _posts/2023-03-20-table-of-contents.md
D  _posts/2023-03-21-tables.md
D  _posts/2023-04-24-videos.md
D  _posts/2023-04-25-audios.md
D  _posts/2023-04-25-sidebar-table-of-contents.md
D  _posts/2023-05-12-custom-blockquotes.md
D  _posts/2023-07-04-jupyter-notebook.md
D  _posts/2023-07-12-post-bibliography.md
D  _posts/2023-12-12-tikzjax.md
D  _posts/2024-01-26-chartjs.md
D  _posts/2024-01-26-echarts.md
D  _posts/2024-01-26-geojson-map.md
D  _posts/2024-01-27-advanced-images.md
D  _posts/2024-01-27-code-diff.md
D  _posts/2024-01-27-vega-lite.md
D  _posts/2024-04-15-pseudocode.md
D  _posts/2024-04-28-post-citation.md
D  _posts/2024-04-29-typograms.md
D  _posts/2024-05-01-tabs.md
D  _posts/2024-12-04-photo-gallery.md
D  _posts/2025-03-26-plotly.md
D  _posts/2025-04-28-marimo.md
D  _projects/1_project.md
D  _projects/2_project.md
D  _projects/3_project.md
D  _projects/4_project.md
D  _projects/5_project.md
D  _projects/6_project.md
D  _projects/7_project.md
D  _projects/8_project.md
D  _projects/9_project.md
D  _teachings/data-science-fundamentals.md
D  _teachings/introduction-to-machine-learning.md
D  assets/audio/epicaly-short-113909.mp3
D  assets/bibliography/2018-12-22-distill.bib
D  assets/html/relativity.html
D  assets/img/1.jpg
D  assets/img/10.jpg
D  assets/img/11.jpg
D  assets/img/12.jpg
D  assets/img/2.jpg
D  assets/img/3.jpg
D  assets/img/4.jpg
D  assets/img/5.jpg
D  assets/img/6.jpg
D  assets/img/7.jpg
D  assets/img/8.jpg
D  assets/img/9.jpg
D  assets/img/book_covers/the_godfather.jpg
D  assets/img/prof_pic.jpg
D  assets/img/prof_pic_color.png
D  assets/img/publication_preview/brownian-motion.gif
D  assets/img/publication_preview/wave-mechanics.gif
D  assets/img/rhino.png
D  assets/json/table_data.json
D  assets/jupyter/blog.ipynb
D  assets/pdf/example_pdf.pdf
D  assets/plotly/demo.html
D  assets/rendercv/rendercv_output/Albert_Einstein_CV.pdf
D  assets/video/pexels-engin-akyurt-6069112-960x540-30fps.mp4
```
