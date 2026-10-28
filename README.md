# AI Helper

这是一个面向日常研发工作的 AI 协作知识库与实践项目。

目标不是收集“看过的资料”，而是持续沉淀三类可复用资产：

- 可复用的知识：概念、判断标准、排障经验和参考资料。
- 可复用的协作方式：提示词、工作流、检查清单和自动化脚本。
- 可验证的实践记录：实验结果、项目上下文、失败案例和复盘结论。

## 从哪里开始

| 需求 | 入口 |
| --- | --- |
| 先记下来，之后再整理 | [`00-inbox/`](00-inbox/) |
| 查找已经沉淀的知识 | [`10-knowledge/`](10-knowledge/) |
| 查找或新增提示词 | [`20-prompts/`](20-prompts/) |
| 查找可复用的工作方法 | [`30-workflows/`](30-workflows/) |
| 整理大量需求与设计资料 | [`context-distillation-v1.md`](30-workflows/development/context-distillation-v1.md) |
| 按契约进行 AI 辅助编码 | [`spec-to-code-v1.md`](30-workflows/development/spec-to-code-v1.md) |
| 记录一次 AI 实验 | [`40-experiments/`](40-experiments/) |
| 管理具体项目上下文 | [`50-projects/`](50-projects/) |
| 查看多项目落地方法 | [`docs/project-operations.md`](docs/project-operations.md) |
| 管理需求与设计文档版本 | [`docs/source-versioning.md`](docs/source-versioning.md) |
| 做周/月度复盘 | [`60-reviews/`](60-reviews/) |
| 查看整体架构脑图 | [`docs/architecture.html`](docs/architecture.html) |
| 查看架构与演进规则 | [`docs/architecture.md`](docs/architecture.md) |
| 查看项目验收标准 | [`docs/acceptance.md`](docs/acceptance.md) |
| 查看 AI 与人的职责及工作区规则 | [`docs/ai-collaboration.md`](docs/ai-collaboration.md) |
| 记录框架和经验变化 | [`70-evolution/`](70-evolution/) |
| 处理旧版本兼容和迁移 | [`docs/compatibility.md`](docs/compatibility.md) |
| 需要新建文档 | [`templates/`](templates/) |
| 放置可重复执行的脚本 | [`90-automation/`](90-automation/) |

## 推荐工作流

```text
捕获（00-inbox）
    -> 归类（知识 / 提示词 / 工作流 / 实验 / 项目）
    -> 验证（记录事实、样例和限制条件）
    -> 沉淀（使用模板补齐元数据）
    -> 复盘（每周或每月淘汰、合并、升级）
```

## 最小记录标准

每次重要的 AI 协作至少记录：

1. 背景和目标：当时要解决什么问题。
2. 输入和约束：上下文、假设、权限、数据敏感性。
3. AI 输出：关键提示词或链接到对应提示词文件。
4. 验证结果：哪些有效，哪些错误，如何验证。
5. 可复用结论：下次如何更快、更安全地完成。

涉及代码、配置或生产数据时，默认脱敏，并保留人工复核、测试和回滚步骤。

## 命名与元数据

- 稳定知识使用 `kebab-case.md`，例如 `typescript-error-boundary.md`。
- 时间记录使用 `YYYY-MM-DD-topic.md`，例如 `2026-10-27-api-debugging.md`。
- 新文档优先复制 [`templates/`](templates/) 中的模板。
- 文档顶部使用 YAML front matter：`title`、`type`、`status`、`created`、`updated`、`tags`。
- `draft` 允许不完整；`active` 正在使用；`active-legacy` 仍在使用但不再新增依赖；`experimental` 正在验证；`evergreen` 已验证且可长期复用；`needs-review` 受变化影响待复查；`superseded` 已被新方案替代；`archived` 不再作为默认方案。

## 维护节奏

- 日常：把未整理内容放进 `00-inbox/`，不要在多个目录重复保存。
- 每周：处理 inbox，更新提示词和工作流的验证状态。
- 每月：在 `60-reviews/` 记录高频问题、失败模式和下一步实验。
- 每季度：合并重复内容，归档过时方案，更新索引和自动化脚本。
- 发生框架或经验变化时：先记录决策，再标记影响范围，最后分批迁移。

## 目录约定

带 `README.md` 的目录是稳定入口；同级内容按主题或时间继续细分即可。目录不追求一次设计完，优先让真实使用产生结构，再根据检索频率调整。

整体架构和生命周期见 [`docs/architecture.md`](docs/architecture.md)；可视化版本可直接打开 [`docs/architecture.html`](docs/architecture.html)。
