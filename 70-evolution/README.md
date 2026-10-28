# Evolution：框架与经验演进

这里管理“这套方法为什么改变、影响了什么、如何迁移”的记录。

- [`framework-status.md`](framework-status.md)：当前框架版本、默认规则和待复查项。
- [`compatibility-matrix.md`](compatibility-matrix.md)：判断结构、资产和安全边界变化是否兼容。
- [`../docs/source-versioning.md`](../docs/source-versioning.md)：项目需求与设计资料的权威版本及冲突处理规则。
- `decisions/`：架构决策记录（ADR），记录重要判断及其证据。
- `migrations/`：迁移清单，记录旧资产到新资产的升级结果。

## 什么时候需要记录

- AI 模型、API、工具或依赖的行为发生变化；
- 一套提示词或工作流在真实任务中被证明效果不佳；
- 原本通用的经验被发现只适用于某些边界；
- 目录、元数据、状态或安全规则发生变化。

小的文字修正不必建立决策记录；改变默认用法、输入输出、风险边界或目录职责时必须记录。
