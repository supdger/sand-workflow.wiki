# 版本更新

当前公开版本为 **1.0.7 预览版**，尚无稳定版。公开发行历史中只有这一个版本，本页仅记录它；完整列表见 [Releases](https://github.com/supdger/sand-workflow/releases)。

## 1.0.7（预览版，2026-09-21）

- 从独立 SandWorkflow 仓库重新构建预览包，包内文档明确 `supdger/sand-workflow` 为唯一权威来源。
- 此 PostgreSQL 工作流包提供流程定义、发布、发起、审批、待办与抄送查询；这些能力是 1.0.7 的现有基线，不表示本次重构包新增所有能力。

### 升级影响

- 仅 PostgreSQL，不提供 MySQL 数据原地迁移。首次安装与卸载会删除对应工作流表；先备份，已有数据不要通过重装修复。
- Release 沿用此前安装与卸载证据；真实升级和完整工作流验收仍待完成。预览包或文档发布不等于目标宿主业务通过。

依据：[公开预览 Release](https://github.com/supdger/sand-workflow/releases/tag/sandworkflow-v1.0.7-preview-ddea7b6)，标签 `sandworkflow-v1.0.7-preview-ddea7b6`（`ddea7b609b55d4f7c9b62c23ea9f1970e6fe2607`）。完整已公开历史见 [Releases](https://github.com/supdger/sand-workflow/releases)。没有可靠依据的中间版本不补写变化或发布日期。

## 完整历史与下一步

- [完整发行历史与下载](https://github.com/supdger/sand-workflow/releases)：已公开版本、安装资产和发行状态。
- [完整更新日志](https://github.com/supdger/sand-workflow/blob/main/CHANGELOG.md)：逐版源码变化；对应版本是否发行仍以 Releases 为准。
- [版本与验收范围](SandWorkflow-Versions)：当前行为、兼容范围及尚待完成的验收。
- [安装、升级与卸载](SandWorkflow-Installation)：准备备份、核对包和执行生命周期的操作步骤。

[文档首页](Home)
