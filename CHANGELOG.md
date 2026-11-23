---
changelogVersion: 1
plugin: "visduo_audit-log-report"
version: "1.5.0"
locale: "en"
translations:
  zh-CN: CHANGELOG.zh-CN.md
---
# Changelog

## [1.5.0]

### Added

- Record task submissions at the `egress` stage with **Task submission records**, so a task is audited before it finishes.
- Mark every record with `record_kind`: `request`, `task_submission` or `task_result`.

## [1.4.0]

### Changed

- Use `https://www.echostack.net/` as the plugin website.
