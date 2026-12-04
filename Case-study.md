I wanted to keep years of Oura history in a spreadsheet I could inspect and carry forward as devices changed. This integration is the Oura part of a broader personal tracking project.

## My role and decisions

I defined the scope and acceptance checks, designed the reports, implemented the Apps Script integration and tested the release. I chose Sheets so the owner keeps control of the workbook, and scheduled Apps Script so there is no server to maintain. I separated demo and personal installs so people can explore fictional reports before deciding whether to connect their own Oura account.

## A defect that changed how I tested it

The demo initially selected the raw Sandbox tab when it contained rows. The reports looked plausible while using the wrong dataset. The fix made source selection depend on installation mode. A regression test checked both source tabs after import and refresh, and two live demo runs retained 1,826 unique fictional dates. [Bug #51](https://github.com/kseniyabaranava/ring-data-sync/issues/51) · [Clean install #52](https://github.com/kseniyabaranava/ring-data-sync/issues/52)

## What the release demonstrated

A blank personal workbook connected through OAuth, imported real data and synced with the workbook closed. A separate workbook upgrade retained rows, hand-entered cycle dates and adjusted dimensions. The notification check proved delivery, duplicate suppression and recovery. Full historical traversal was outside this release retest. [Acceptance decision](https://github.com/kseniyabaranava/ring-data-sync/issues/33)

## Preview the output

Three rows from the fictional fixture:

| Date | Steps | Activity score | Sleep (h) | Sleep score | Readiness |
| --- | ---: | ---: | ---: | ---: | ---: |
| 2026-12-31 | 9,685 | 84 | 7.5 | 79 | 85 |
| 2026-12-30 | 8,951 | 83 | 7.4 | 83 | 84 |
| 2026-12-29 | 7,488 | 78 | 7.3 | 77 | 82 |

[See the activity diagram](How-it-works) · [Release v0.1.0](https://github.com/kseniyabaranava/ring-data-sync/releases/tag/v0.1.0)