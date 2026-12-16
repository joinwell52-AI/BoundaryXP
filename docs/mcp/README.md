[简体中文产品介绍](npm/README.zh-CN.md) | [English product introduction](npm/README.en.md)

# BoundaryXP MCP · BXP

**boundaryxp-mcp 0.4.0-rc.16 · B358 · Windows/Linux x64 · 27 tools / 17 resources**

| 简体中文 | English |
|---|---|
| [7+1 产品介绍](npm/README.zh-CN.md) | [7+1 product introduction](npm/README.en.md) |
| [完整安装与升级](npm/INSTALL.zh-CN.md) | [Installation and upgrades](npm/INSTALL.md) |
| [中文仓库首页](../../README.zh-CN.md) | [Repository homepage](../../README.md) |

[npm](https://www.npmjs.com/package/boundaryxp-mcp) · [Release](RELEASE.md) · [Directory status / 收录状态](DISCOVERY.md) · [Notices](NOTICES.md)

MCP 内置帮助：`bx_capabilities({"language":"zh-CN","help_topic":"tools"})`。

Built-in help: `bx_capabilities({"language":"en","help_topic":"tools"})`.

rc.16 / B358 在生成 7+1 任务书和工作模板前核对主任务、子任务的输入表与交接依赖。数量冲突时先看诊断，确认修订只生成待评审副本。相同岗位的多步任务保留独立编号。用 `bx_documents_get` 读取两份 Markdown、`package_artifact` 和 `workflow_artifact`，用 `bx_artifact_get` 分页读取正文。按 `record.batch_parameters` 将必填值传给 `bx_documents_instantiate`。有可选 `ROWS` 字段时可按原列序和分隔符追加记录，每行一条。维护区间使用整数分钟，开始须早于结束。多个标签页可交错换参下载，无需再调用模型。原件和原评审保留，新批次须独立核对，不自动派发。

rc.16 / B358 checks input tables and handoffs across the main task and subtasks before generating the 7+1 taskbook and template. Review conflicts first. Confirming a correction creates a separate draft for review. Repeated roles keep distinct step IDs. Use `bx_documents_get` for both Markdown files, `package_artifact` and `workflow_artifact`. Read each with `bx_artifact_get`. Pass required `record.batch_parameters` values to `bx_documents_instantiate`. Where an optional `ROWS` field exists, append one record per line with the original columns and delimiters. Enter maintenance windows in whole minutes with start before end. Multiple tabs can download separate batches without another model call. Original files and reviews remain intact. Verify each new batch separately. Nothing is dispatched.

[rc.16 · B358](RC16.md)

[中文 L2/L3 字典指南与示例](npm/guides/DICTIONARIES.zh-CN.md) · [English L2/L3 dictionary guide and examples](npm/guides/DICTIONARIES.md)

rc.13 的准备、提交、读取、取消和只重试保存五项工具继续保留；rc.14 新增模板实例化工具，原评审与历史文档不覆盖。

rc.14 adds template instantiation to the five reviewed-document tools introduced in rc.13. Formal-team taskbooks and templates share stable steps and dependencies; original reviews remain intact.

新增 `bx_documents_instantiate`，详见 [rc.14 完整团队任务书及批次模板](RC14.md)。
