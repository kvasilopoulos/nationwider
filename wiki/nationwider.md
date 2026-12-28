---
title: nationwider
type: project
status: active
created: 2026-12-27
updated: 2026-12-28
sources: []
tags: [project, tool]
verified_commit: ab26df18b63930e196bb061a6486a396ba3f8066
files: [DESCRIPTION, R, data-raw, .github/workflows]
---
# nationwider

R package that downloads Nationwide's UK house price index workbooks as tidy tibbles. CRAN archived it on 2021-07-29 for a policy violation. Decided on 2026-12-28: no resubmission for now, the package is distributed from GitHub only.

## Stack
R, with httr, readxl, tidyr and zoo. No API key. Imports: `DESCRIPTION`.

## Run and test
`devtools::load_all()`, `devtools::test()`, `devtools::check()`, `devtools::document()`. Most tests need the network. CI is GitHub Actions from the r-lib/actions v2 templates (`.github/workflows/`).

## Layout
- `R/` `ntwd_get(id)` picks a reader by dataset id; `ntwd_dataset` (internal data) holds the ids and download links
- `data-raw/` builds that list
- The pkgdown site is deployed to `gh-pages` by the workflow

## Pages
- [Nationwide](integrations/nationwide.md): where the files come from and what breaks

Related: [[projects/ukdash/ukdash]] and [[projects/05-app/05-app]] cover the same UK series. [[conventions]].
