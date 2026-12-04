The [v0.1.0 release](https://github.com/kseniyabaranava/ring-data-sync/releases/tag/v0.1.0) is backed by [acceptance issue #33](https://github.com/kseniyabaranava/ring-data-sync/issues/33), [fresh setup #52](https://github.com/kseniyabaranava/ring-data-sync/issues/52) and [upgrade #53](https://github.com/kseniyabaranava/ring-data-sync/issues/53).

- The fictional workbook contained 1,826 dates. The upgrade retained existing synthetic raw records and workbook-specific column widths.
- Live acceptance verified Oura authorization, a bounded import, scheduled polling with the sheet closed, a controlled error email and a successful recovery.
- The bounded import did not measure completion across the entire possible history. [Issue #59](https://github.com/kseniyabaranava/ring-data-sync/issues/59) records the intermittent observation still tracked separately.

Public evidence uses fictional examples and redacted results.