# SandWorkflow 使用入口

## 版本更新

[查看版本变化、发布状态与升级影响](Changelog)。升级前先读这一页，再按版本与安装指南核对目标环境。

SandWorkflow 为 SandAdmin 提供流程设计、发布、发起、审批、抄送和实例查询。业务人员使用后台页面；管理员负责插件安装与授权；开发者维护插件包和组织适配。

本组文档适用权威源码 `sandworkflow` **1.0.7**。宿主按项目约定为 SandAdmin **0.1.x**；元数据声明 `support = ">=0.1.0"`，不代表所有后续版本已经测试。数据库仅 PostgreSQL，插件连接名为 `pgsql`。独立发布仓为 `supdger/sand-workflow`。本 Wiki 已于 2026-09-30 公开。截至 2026-10-03，公开发行历史有 1.0.7 预览版，没有正式版；只查 latest API 会漏掉预览 Release。文档发布不代表目标宿主验收通过。

| 要完成的事 | 从这里开始 |
| --- | --- |
| 安装插件或管理已有安装 | [安装、升级与卸载](SandWorkflow-Installation) |
| 第一次完成发布、发起、审批、查询 | [完成一条最小流程](SandWorkflow-First-Workflow) |
| 设计业务流程、调整规则与发布新版本 | [设计与发布](SandWorkflow-Design-and-Publish) |
| 办理待办、查看抄送和流程数据 | [处理审批与查询](SandWorkflow-Tasks-and-Data) |
| 为账号分配权限 | [角色与权限](SandWorkflow-Permissions) |
| 排查菜单、待办和条件异常 | [故障排查](SandWorkflow-Troubleshooting) |
| 开发、检查和准备发布包 | [开发与打包](SandWorkflow-Development) |
| 查询版本与已验证范围 | [版本和验收范围](SandWorkflow-Versions) |

这组文档根据当前源码整理，页面动作未在本轮真实宿主实跑。历史记录中的页面加载、空列表或构建通过不能代替有数据业务闭环；详见版本页。
