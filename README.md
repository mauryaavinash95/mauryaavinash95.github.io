# mauryaavinash95.github.io

Source of my academic website. It is built with [Jekyll](https://jekyllrb.com/) and the
[al-folio](https://github.com/alshedivat/al-folio) theme (starter from 23 Nov 2026, `al_folio_core` 1.0.15),
and deployed to GitHub Pages by the workflow in `.github/workflows/deploy.yml`.

## Where things are

| To change                               | Edit                                                                 |
| --------------------------------------- | -------------------------------------------------------------------- |
| Home page text, honors, job-market note | `_pages/about.md` (`on_job_market: true/false` toggles the note)     |
| Research page text                      | `_pages/research.md`                                                 |
| Publications                            | `_bibliography/papers.bib`                                           |
| News on the home page                   | one file per item in `_news/`                                        |
| Talks, service                          | `_pages/talks.md`, `_pages/service.md`                               |
| Blog (switched off for now)             | delete `published: false` in `_pages/blog.md`, then add posts as `_posts/YYYY-MM-DD-title.md`. Drafts in `_drafts/` are not committed (see `.gitignore`) |
| Photo                                   | replace `assets/img/prof_pic.jpg` (at least 800 px wide)             |
| Browser-tab icon                        | `assets/img/favicon.svg`; the iOS home-screen icon is `assets/icons/apple-touch-icon.png` |
| Contact and social links                | `_data/socials.yml`                                                  |
| Site title, URL, footer                 | `_config.yml`                                                        |
| Page width                              | `max_width` in `_config.yml`                                         |
| Font size, justified text, colors, figure styles | `_sass/_custom.scss`                                        |

## Adding a paper

Add a BibTeX entry to `_bibliography/papers.bib`. Entries appear in file order within each year, so put new ones at the top.
Besides the standard fields, the site reads these:

| Field                                                              | Effect                                                                         |
| ------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `abbr`                                                             | venue badge, for example `HPDC`                                                |
| `note`                                                             | highlighted line under the venue, for example `Best Paper Award`               |
| `doi`, `arxiv`, `hal`, `html`, `pdf`, `code`, `website`, `slides`, `video`, `poster` | link buttons                                                 |
| `abstract`                                                         | adds an "Abs" button                                                           |
| `selected = {true}`                                                | shows the paper on the home page                                               |
| `area`                                                             | `hpc`, `training`, `inference`, `agents` or `other`                            |

`area` puts the paper in the list under its research area on the research page.
Papers with `area = {other}` appear only on the publications page.
The figure on the research page is plain HTML in `_includes/research/stack.liquid`; edit its text there.

## Adding a news item

Create a file in `_news/`, for example `_news/2027-01-something.md`:

```markdown
---
layout: post
date: 2027-01-15 09:00:00-0600
inline: true
related_posts: false
---

One sentence of news, with [links](https://example.com).
```

The home page shows the month and year of `date`. To show only a year, add `display_date: "2027"`; `date` is then used for ordering only.

## Previewing locally

Ruby 4.0 is installed with Homebrew (`/opt/homebrew/bin/ruby`), and the gems are installed in `vendor/bundle`.

```bash
/opt/homebrew/bin/bundle exec jekyll serve          # add --drafts to include _drafts/
```

Then open <http://localhost:4000>. Pages rebuild when a file is saved, except `_config.yml`: restart the command after changing it. The full path makes the command work in any shell, including ones where
`ruby -v` still reports the old system Ruby 2.6. No `PATH` change is needed.
After a fresh clone, run `/opt/homebrew/bin/bundle config set --local path vendor/bundle` and `/opt/homebrew/bin/bundle install` first.

## Publishing

Commit and push to `master`. The "Deploy site" workflow builds the site and pushes the result to the `gh-pages` branch,
and GitHub Pages serves that branch (repository settings under **Pages**: **Deploy from a branch**, `gh-pages`, `/ (root)`).
The new version is live a few minutes after the push.

GitHub cannot build this site from `master` by itself, because its built-in Jekyll does not support the theme.
If a deploy fails, the run under the **Actions** tab shows which step failed. If it reports a permission error,
set **Actions > General > Workflow permissions** to "Read and write permissions".

## The custom domain

The site is served at <https://avinashmaurya.com>. Three things keep that working:

1. The `CNAME` file at the repository root contains `avinashmaurya.com`. It has to stay in the repository: every deploy
   rewrites the `gh-pages` branch, and without the file GitHub forgets the domain.
2. `url` in `_config.yml` is `https://avinashmaurya.com`.
3. At the DNS provider (BigRock), the bare domain has A records for `185.199.108.153`, `185.199.109.153`,
   `185.199.110.153` and `185.199.111.153`, and `www` is a CNAME to `mauryaavinash95.github.io`.
   Domain Forwarding at BigRock must stay off, because it replaces those A records.

In the repository settings under **Pages**, the custom domain reads `avinashmaurya.com` and **Enforce HTTPS** is ticked.
To go back to `mauryaavinash95.github.io`, delete `CNAME`, restore `url` and clear the custom domain field.

## Local changes on top of the theme

The theme itself lives in Ruby gems, so it can be upgraded with `bundle update`. These files are local:

- `_sass/_custom.scss` and `assets/css/main.scss` (the theme's entry file plus one line that loads `_custom.scss`)
- `_includes/news.liquid` (month-and-year dates and `display_date`)
- `_includes/research/stack.liquid` and `_layouts/brief.liquid` (research figure and compact paper lists)

The previous site (2017 to 2022) is in the git history before this change.
