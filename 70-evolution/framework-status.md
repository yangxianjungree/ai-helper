---
title: "AI Helper 框架状态"
type: framework
status: active
framework_version: 0.5.0
created: 2026-10-27
updated: 2026-10-27
tags: [governance, architecture]
related:
  - ../docs/architecture.md
  - ../docs/acceptance.md
  - ../docs/ai-collaboration.md
  - ../docs/source-versioning.md
  - ../templates/ai-task-workspace.md
---

# 当前状态

当前框架版本为 `0.5.0`。本版本在需求与设计资料的权威版本登记、任务上下文包、实现契约和需求到代码追踪规则之上，增加人机职责边界、三层 AI 工作区、协作检查点和任务交接验收，并保留项目级验收、旧资产版本固定、兼容性判断、适配器和分批迁移规则。它解决的是“如何把 AI 使用经验组织起来并持续复用”，不是某一个具体模型或产品的使用手册。

## 当前默认规则

- 未整理内容先进入 `00-inbox/`。
- 知识、提示词、工作流、实验和项目上下文分开保存。
- 重要结论必须有验证方式和适用边界。
- 项目和内容资产按 [`docs/acceptance.md`](../docs/acceptance.md) 进行轻量验收。
- 需求和设计资料通过项目登记表指定当前有效版本；版本冲突时标记 `disputed` 并暂停受影响工作。
- AI 编码任务使用任务上下文包、实现契约和追踪矩阵，不能把未确认假设直接写入实现。
- 人负责目标、业务语义、权威资料、风险接受和最终交付决定；AI 只在确认的上下文、契约和权限范围内执行。
- AI 工作区分为项目控制区、当前任务工作区和代码执行区；任务必须留下当前阶段、实际修改、验证结果和交接记录。
- 人和 AI 不同时修改同一文件；并行或高风险任务使用独立分支或 worktree，临时输出不能自动成为项目事实。
- 变化通过 `70-evolution/decisions/` 记录，通过 `migrations/` 分批迁移。
- 旧方案不无痕覆盖，使用 `needs-review`、`superseded` 或 `archived` 表达状态。

## 待观察事项

- 是否需要增加自动生成全库索引的脚本；
- 提示词评测是否需要统一评分表；
- 不同项目的敏感数据和外部模型边界是否需要更细的分类；
- 新增的资料整理与契约编码工作流在真实项目中的试跑结果。
- 人机职责边界、任务工作区和交接规则在真实项目中的试跑结果。

## 升级条件

当目录职责、文档状态、验证标准或安全边界发生变化时，提升框架版本，并同步更新 `docs/architecture.md`、`docs/architecture.html` 和根目录 `CHANGELOG.md`。
