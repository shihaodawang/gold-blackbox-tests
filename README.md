# gold-blackbox-tests

公开的黑盒测试协作仓库，采用**用例编写与测试执行分离**模式管理。

## 角色分工

| 角色 | 职责 | 主要目录 |
| --- | --- | --- |
| 用例编写 | 根据需求编写、维护黑盒测试用例与回归用例 | `cases/` |
| 测试执行（muse） | 按用例执行测试、记录结果并提交缺陷 Issue | `reports/`、GitHub Issues |

## 目录结构

```text
gold-blackbox-tests/
├─ .env.example              # 本地测试环境示例（仅含本地脱敏测试账号）
├─ .gitignore                # 忽略 .env、临时产物、依赖目录等
├─ cases/                    # 黑盒测试用例目录
│  ├─ README.md              # 用例编号与编写约定
│  └─ _template.md           # 用例模板
├─ reports/                  # 测试执行报告目录
│  ├─ README.md              # 报告命名与回填约定
│  └─ _template.md           # 报告模板
└─ .github/
   └─ ISSUE_TEMPLATE/        # 缺陷报告 Issue 模板
```

## 协作流程

1. **编写用例**：在 `cases/<模块名>/` 下新建或更新用例文件，提交后标记为待测试（可通过 PR 或 Issue 标签 `ready-for-test`）。
2. **配置环境**：将 `.env.example` 复制为 `.env`，按本地实际运行环境填写配置（`.env` 已被 `.gitignore` 忽略）。
3. **执行测试**：muse 按用例逐条执行，在 `reports/` 中新增对应日期或版本的测试报告，汇总通过/失败/阻塞项。
4. **缺陷流转**：发现失败项时，使用 Issue 模板提交 Bug，注明关联用例编号、复现步骤、预期结果与实际结果。
5. **回归关闭**：修复完成后更新回归用例，由 muse 复测并在对应 Issue 中回填结论后关闭。

## 公开仓库安全规范

> 本仓库为 **Public（公开）仓库**，任何内容均对外可见。

- 仅允许在 `.env.example` 中放置本地测试地址（如 `http://localhost:5173/login?AppKey=1000019`）和脱敏测试账号。
- **严禁提交**真实生产域名、内网 IP、数据库信息、Token/JWT、AppKey、真实账号密码或含敏感数据的截图。
- 报告与 Issue 中的请求/响应示例、截图需提前脱敏。
