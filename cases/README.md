# 测试用例说明（`cases/`）

本目录由用例编写方维护，按业务模块划分子目录，例如：

```text
cases/
├─ auth/
│  └─ login.md
├─ goods/
│  └─ goods-list.md
└─ _template.md
```

## 命名与编号约定

- 文件名：小写英文短横线命名，如 `login.md`、`goods-list.md`。
- 用例编号：`TC-<模块缩写>-<三位序号>`，例如 `TC-AUTH-001`、`TC-GOODS-001`。
- 优先级：`P0`（核心主流程）/ `P1`（重要功能与关键异常）/ `P2`（边界与一般体验）。
- 参考模板：[_template.md](./_template.md)。
