# 开发、PostgreSQL 约束与发布包

面向维护者。[supdger/sand-workflow](https://github.com/supdger/sand-workflow) 是 SandWorkflow 的权威源码仓；宿主中的安装副本和演示宿主中的同步副本都不是第二份开发源。仓库根目录即插件包根目录。

## 源码结构

| 路径 | 用途 |
| --- | --- |
| `plugin/sandworkflow/` | 后端、配置及生命周期 SQL 副本。 |
| `sandadmin-artd/src/views/plugin/sandworkflow/` | 管理端源载荷。 |
| `install.sql`、`update.sql`、`uninstall.sql` | 包根生命周期 SQL，须与后端同名副本一致。 |
| `info.ini`、`config.json` | 插件元数据与前端依赖声明。 |

本仓不含可运行宿主。安装、升级、卸载和业务验收在维护者指定的隔离演示宿主上进行；正式验收须同时冻结宿主版本与包 revision 并记录两者。写入演示宿主、重载服务、执行数据库生命周期和发布都是单独授权的操作。

## PostgreSQL 契约

仅支持 PostgreSQL，连接名 `pgsql`。新表以 `sand_workflow_` 开头；定义和分组等配置表使用整型 identity，实例、任务、处理人和日志等运行表使用 21 字符 NanoID。JSON 使用 `jsonb`；收件人查询使用 JSONB 包含匹配。不要新增 `sa_*` 业务表或引入 MySQL 方言。

安装会创建七张表并删除同名旧表；不能拿安装 SQL 在有数据环境做重试。升级通过 `Install::update()` 执行当前 SQL 和标识迁移；卸载删除工作流表及菜单关系。MySQL 原地迁移和任意历史 `sa_workflow_*` 转换不在当前包的通用契约内。

## 维护者脚本

下列脚本随维护者源码树的 `release/tools/` 目录提供，不包含在发行 ZIP 中。命令在源码树根目录执行。

更新上游安装结构时，转换工具的参考调用为：

```bash
php release/tools/convert-install-sql.php /path/to/upstream/install.sql
```

输入必须来自已核对版本的上游 SQL；命令会重新生成插件安装 SQL，属于源码写入。该工具不是当前 NanoID 运行结构的完整重建入口，生成结果必须与当前模型、运行标识和菜单逐项审阅，不能直接当作 1.0.7 安装基线。生成后还须保持两份生命周期文件一致。它不执行数据库迁移。

包完整性检查：

```bash
bash release/tools/check-package-integrity.sh
```

它核对包根和后端的版本、三份 SQL、运行版本、许可证及 NOTICE，不证明构建、安装或业务验收通过。

## 构建发布包

通用构建器是 SandPackage 发行版中的 [`server/scripts/build-plugin-package.php`](https://github.com/supdger/sand-package/blob/main/server/scripts/build-plugin-package.php)，用法为：

```text
php server/scripts/build-plugin-package.php <源码目录> <输出目录> <Release tag> <host_min> [host_max]
```

输出目录须已存在且可写。运行它需要带有相应 SandPackage 类和 Composer 自动加载依赖的 PHP 环境。

tag 与兼容值取自计划发布的版本和已核实的宿主范围：不猜 tag，也不在没有证据时写入 `host_max`。构建后检查 ZIP 的文件列表、大小、元数据和校验和。

构建器要求包根存在 `info.ini`、`config.json`、三份生命周期 SQL、`README.md` 和 `LICENSE`。本插件按 AGPL 来源声明另行随包提供 `NOTICE`，以及后端和前端载荷。Wiki 不替代包内法定声明，也不减少既有构建要求的文件。

## 来源与许可证

流程设计器基于 [zhangjinlibra/workflow-web](https://github.com/zhangjinlibra/workflow-web)，当前衍生发行包适用 GNU Affero General Public License version 3。以源码包内 LICENSE 全文和 NOTICE 记录的来源、修改范围为准，保留继承的归属和第三方声明。本插件不是上游官方发行，也不授予上游商标权。
