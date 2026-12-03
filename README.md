# SEIL-ISR.github.io

Source of the website of the Systems Engineering and Integration Laboratory (SEIL), Institute for Systems Research, University of Maryland. The site is organized around projects: each project page lists its team and its papers, and both lists are filled in from the people files and the shared bibliography.

It is built with the [al-folio](https://github.com/alshedivat/al-folio) Jekyll theme (MIT license, see `LICENSE`), pinned at `al_folio_core` 1.0.15, with the lab's own layouts and styles on top.

## Local preview

```bash
docker compose up
```

Then open http://localhost:8081. Pages rebuild when a file changes. Changes to `_config.yml` need a restart (`docker compose restart`).

## Where things are

| What | Where |
| --- | --- |
| Lab name, affiliation, site address | `_config.yml` (top of the file) |
| Home page statement and banner photo | `_pages/home.md` (`lead`, `banner_image`) |
| Contact details | `_pages/contact.md` |
| People | `_people/`, one file per person |
| Groups on the People page and their order | `_data/people_groups.yml` |
| Projects | `_projects/`, one file per project |
| Figures and animations in project text | `assets/media/<project>/`, placed with `{% include lab/media.liquid path="..." caption="..." %}`; two in a `<div class="lab-media-pair">` sit side by side. Animated GIFs must stay out of `assets/img/`, where the build makes still WebP copies of every image |
| Papers | `_bibliography/papers.bib` |
| News | `_news/`, one file per item |
| Colors and typeface | the first two blocks of `_sass/_custom.scss` (University of Maryland colors as on isr.umd.edu, Source Sans 3) |
| Layouts | `_layouts/` (`home`, `projects`, `project`, `people`) and `_includes/` |

## Add a person

Create `_people/first-last.md`. The file name (without `.md`) is the name that project pages use to refer to the person.

```yaml
---
name: First Last
role: Ph.D. Student, Electrical and Computer Engineering
group: researchers # one of the ids in _data/people_groups.yml
order: 2 # position within the group; people without one come last
image: first-last.jpg # optional, a portrait photo in assets/img/people/, shown at 3:4 (about 600 by 800 px)
website: # optional; a Website link on the card
scholar: # optional, the Google Scholar user id
github: # optional, the user name
linkedin: # optional, the profile name
email: # optional
---
```

Leave a field empty to leave it off the card. Without a photo the card shows a plain silhouette.

## Add a project

Create `_projects/project-name.md`. The body is Markdown.

```yaml
---
title: Project Name
description: One sentence, shown on the Projects page and under the title
importance: 3 # order on the Projects page, 1 first
status: active # optional: active or completed
code: https://github.com/SEIL-ISR/project-name # optional
website: # optional
people: [john-baras, first-last] # file names in _people/
image: assets/img/projects/project-name.svg # optional, shown beside the project on the Projects page
---
```

The project page then shows the text, the team, and the project's papers.

## Banner photo on the home page

Set `banner_image: assets/img/banner.jpg` in `_pages/home.md` (a wide photo, at least 1600 px across). It is darkened so the white text stays readable. Without it the banner is solid dark grey.

## Color mode

The site opens in light mode. The sun and moon button switches to dark mode and back, and a visitor's choice of dark mode is remembered. The default is set at the end of `_includes/metadata.liquid`, the two-state toggle in `_includes/header.liquid`.

## Add a paper

Add the BibTeX entry at the top of its year in `_bibliography/papers.bib`. The list on the site keeps the order of the file. Extra fields the site understands:

- `project = {project-name}` puts the paper on that project's page. For several projects, separate the names with spaces. The match is by substring, so one project's file name must not be contained in another's.
- `arxiv = {2606.06727}`, `doi = {...}`, `code = {https://...}` add the buttons.
- `abbr = {ISSE}` adds the venue badge, and `bibtex_show = {true}` the Bib button.
- `additional_info = {[under review]}` prints a status in place of a venue.

How the project page finds its papers: `_layouts/project.liquid` contains `{% bibliography --query @*[project~={{ page.slug }}] %}`. jekyll-scholar fills in the page's file name before it runs the query, and an empty result prints nothing, so a project without papers has no Publications section. Both points were checked in a local build, including a hyphenated name (`ros2-sysmlv2`) and a paper assigned to two projects.

## Add a news item

Create `_news/YYYY-MM-DD-short-name.md` with one or two sentences. The five newest items appear on the home page; the section is absent while there are none.

```yaml
---
date: 2026-12-15
inline: true
---

One or two sentences, with links where useful.
```

## Before publishing

Everything that has not been confirmed by the lab is marked `TODO(lab)` in the source. Before the site goes public, this must print nothing:

```bash
git grep -n "TODO(lab)" -- . ':!README.md'
```

The repository is private while the site is drafted. GitHub Pages serves an organization site on the free plan only from a public repository, so the repository has to be made public when the site is launched. A push to `main` then builds and deploys the site through `.github/workflows/deploy.yml`.
