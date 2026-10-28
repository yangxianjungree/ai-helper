---
title: "AI 任务工作区"
type: ai-task-workspace
status: draft
schema_version: 1
created: YYYY-MM-DD
updated: YYYY-MM-DD
project_id: ""
task_id: ""
code_repository: ""
code_branch: ""
code_worktree: ""
phase: context
owner: ""
related: []
---

# 任务入口

项目：
任务：
目标：
完成定义：
当前阶段：context / contract / implementation / verification / delivery

# 人与 AI 的职责

## 人需要确认

- 目标和优先级：
- 当前有效资料：
- 业务边界和风险：
- 实现契约：
- 合并、发布或回滚决定：

## AI 可以执行

- 读取的资料和代码：
- 允许修改的文件或模块：
- 允许运行的命令：
- 需要提交的验证证据：

## 代码执行区

- 工作树策略：当前工作树 / 独立分支 / 独立 worktree
- 开始时的分支与未提交改动：
- 是否有其他协作者同时写入：
- 禁止操作：未授权的清理、覆盖、推送、合并、部署或生产数据变更

# 工作区文件

| 文件 | 用途 | 状态 |
| --- | --- | --- |
| `context-packet.md` | 任务最小上下文 | draft / confirmed |
| `implementation-contract.md` | 行为和修改边界 | draft / confirmed |
| `traceability-matrix.md` | 需求到测试追踪 | draft / verified |
| `evidence/` | 测试与验证证据 | pending / collected |

# 当前计划

| 切片 | 目标 | 允许修改范围 | 验证点 | 状态 |
| --- | --- | --- | --- | --- |
|  |  |  |  | pending |

# 会话记录

## 已完成

## 验证结果

## 未决问题与风险

## 实际修改范围

## 下一步

## 需要人决定的事项

# 交付检查

- [ ] 当前任务使用的资料版本已确认。
- [ ] 实现契约已经过人确认。
- [ ] 修改范围没有超出契约。
- [ ] 测试、静态检查或人工验证结果已记录。
- [ ] 未解决风险、偏差和回滚方式已说明。
- [ ] 人已决定合并、发布、返工或暂停。
