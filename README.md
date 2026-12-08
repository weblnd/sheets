# Rheology & Chemistry Log — Baker Hughes

A single-file, offline tool for logging WBM milling-fluid rheology and
chemistry data, built for Baker Hughes mud engineering.

**Live: https://weblnd.github.io/sheets/**

## What it does

- Import real Aramco daily mud report files and pull out rheology (mud
  weight, 600/300/200/100/6/3 rpm dial readings, funnel viscosity, gel
  strengths) and chemistry (chlorides, calcium, pH) readings automatically.
- Add readings by hand for samples that aren't in a daily report file.
- Carries forward an existing log so you only need to supply new reports —
  no re-uploading history every time.
- Builds a styled, protected Excel workbook (`.xlsx`) with:
  - Separate rheology charts (YP, 6/3-rpm readings, gel strengths) and
    chemistry charts (chlorides, calcium, pH), each color-coded.
  - A locked version (sheet layout protected, data-entry cells open) and
    an unlocked version (fully editable).
  - The mud engineer's name and email embedded as the file's actual author
    metadata.
- Exports a branded PDF report with data tables and all charts.

## Running it

Open `index.html` in any browser. No install, no server. It loads its
(four) JS libraries from a CDN the first time, then works fully offline —
nothing is uploaded anywhere; everything happens locally in your browser.

## Licence

Internal Baker Hughes tool — not for external distribution.
