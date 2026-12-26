# 测试报告说明（`reports/`）

本目录由测试执行方（muse）维护，记录每次测试执行的结果与问题汇总。

## 命名约定

- 文件名：`YYYY-MM-DD-<模块或范围>.md`，例如 `2026-12-26-smoke.md`、`2026-12-27-auth.md`。
- 同一天多次执行可在末尾追加 `-r2`、`-r3`。
- 执行结果状态仅使用：`PASS`（通过）/ `FAIL`（失败）/ `BLOCKED`（阻塞）/ `SKIP`（跳过）。
- 失败项请在 GitHub Issues 中使用缺陷模板提单，并将 Issue 链接回填到报告中。
- 参考模板：[_template.md](./_template.md)。
