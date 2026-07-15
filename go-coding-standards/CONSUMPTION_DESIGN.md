# Codex Skill 消费层设计

## 目标

将本仓库作为规则的唯一规范源，生成一个可被 Codex 自动发现、按需加载并在生成代码、修改代码和 Code Review 中稳定引用规则编号的 Skill。

消费层不改写规则语义，只负责：

- 判定项目事实和变更边界；
- 选择与任务相关的领域文档；
- 按适用条件过滤规则；
- 按必须、推荐、可选等级执行或报告；
- 在结论中引用稳定规则 ID。

## 建议形态

建议生成独立 Skill 产物，而不把当前仓库根目录直接当作 Skill：

```text
go-coding-standards/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── applicability.md
    ├── style.md
    ├── naming.md
    ├── comments.md
    ├── errors.md
    ├── control.md
    ├── functions.md
    ├── dependencies.md
    ├── tests.md
    └── design.md
```

当前仓库的 Markdown 文档仍是唯一手工维护源。`references/` 由构建步骤复制和重命名，不在两处手工维护规则。生成产物可安装到 `${CODEX_HOME:-$HOME/.codex}/skills/go-coding-standards`。

## SKILL.md 职责

`SKILL.md` 保持精简，只包含以下流程：

1. 判定任务模式：生成、修改、审查或解释规范。
2. 只收集当前任务所需的项目事实。
3. 必须先读取 `references/applicability.md`。
4. 根据变更文件和任务类型只加载相关领域文档。
5. 过滤不满足适用条件的规则。
6. 生成或修改时默认遵循必须和推荐规则；审查时使用变更边界和等级报告策略。
7. 报告具体问题时携带规则 ID；如因项目事实不明只能得出条件结论，必须明示该条件。

Skill 的 description 应同时覆盖“编写或修改 Go 代码”、“审查 Go 代码”和“查询本 Go 规范”三类触发语义，因为 description 是 Codex 决定是否加载 Skill 的主要依据。

## 领域路由

| 变更或任务 | 按需加载的 reference |
|---|---|
| 任何 Go 源码生成或修改 | `style.md`, `naming.md`, `comments.md` |
| error、panic、recover、Goroutine 或日志 | `errors.md` |
| if、for、range、switch 或复杂分支 | `control.md` |
| 函数签名、defer、锁、行数或嵌套 | `functions.md` |
| `go.mod`、`go.sum`、vendor、README 或提交规模 | `dependencies.md` |
| `*_test.go`、mock、HTTP 测试或资源测试 | `tests.md` |
| 跨 package 设计、重构、可读性或架构审查 | `design.md` |
| `.proto` 定义 | `naming.md` |

领域路由可以重叠。例如修改 HTTP handler 及其测试时，需要同时加载 style、naming、comments、errors、control、functions 和 tests，但无需为单一函数修改自动加载全部 design 规则。

## 等级消费策略

| 模式 | 必须 | 推荐 | 可选 |
|---|---|---|---|
| 生成代码 | 必须满足 | 默认满足，有项目理由时可偏离 | 只在明显改善结果时采用 |
| 修改代码 | 不得新增或加剧违反 | 在当前任务范围内默认改善 | 不为此扩大变更 |
| Code Review | 报告变更触发的违反 | 作为不阻断的改进建议 | 默认不报告 |
| 规范问答 | 说明硬约束及例外 | 说明默认倾向及偏离空间 | 明确其不构成默认问题 |

## 构建步骤

1. 使用 `skill-creator` 提供的 `init_skill.py` 初始化 `go-coding-standards` Skill，仅创建 `references/` 资源目录。
2. 编写精简 `SKILL.md`，使用命令式流程并保持在 500 行以内。
3. 将 `APPLICABILITY.md` 和 9 份领域文档复制为 `references/` 的发布名称。
4. 根据 Skill 内容生成 `agents/openai.yaml`。
5. 使用 `quick_validate.py` 验证 Skill 结构和 frontmatter。
6. 使用至少三类真实请求前向测试：生成代码、Code Review、技术栈条件不成立的负例。

## 暂不引入的复杂度

- 首版不引入规则数据库、向量检索或自定义 MCP。
- 首版不为每条规则生成单独文件，避免过度切片。
- 首版不依赖自动规则解析器；稳定规则 ID 和领域文档已足以支持可追溯消费。
- 只在实际使用显示路由或等级判定不稳定时，再增加机器可读索引或构建脚本。

## 待实现前确认

按 `skill-creator` 的创建流程，实际初始化 Skill 前需确认产物位置。建议先生成在本仓库的 `dist/go-coding-standards/` 中作为可版本化产物，再安装到 `${CODEX_HOME:-$HOME/.codex}/skills`；如果不需要发布或协作，也可直接在 Codex skills 目录中创建。
