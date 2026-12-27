---
title: Nationwide
type: concept
status: active
created: 2026-12-27
updated: 2026-12-27
sources: []
tags: [vendor, scraping]
verified_commit: ab26df18b63930e196bb061a6486a396ba3f8066
files: [R, data-raw]
---
# Nationwide

The package reads Excel workbooks from Nationwide's house price index download page. There is no API.

## Auth
None.

## Data exchanged
One workbook per dataset id. The links are stored in the package, not looked up at run time, so a link that moves needs a new release.

## Failure modes
- Each workbook has its own header rows and date format. The generic reader only handles `Q1 1973` style dates.
- Old underscore ids (`new_prop`) are translated to the current dashed ones.

## Code and docs
`ntwd_tf()` downloads; `ntwd_get_*()` parse.

Related: [[projects/nationwider/nationwider]], [[conventions]].
