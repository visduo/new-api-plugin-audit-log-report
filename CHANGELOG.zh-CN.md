---
changelogVersion: 1
plugin: "visduo_audit-log-report"
version: "1.5.0"
locale: "zh-CN"
---
# Changelog

## [1.5.0]

### Added

- 新增“任务提交记录”，在 `egress` 阶段记录任务提交，任务结束前也能审计。
- 每条记录增加 `record_kind`：`request`、`task_submission` 或 `task_result`。

## [1.4.0]

### Changed

- 插件官网统一为 `https://www.echostack.net/`。
