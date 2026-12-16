[简体中文产品介绍](npm/README.zh-CN.md) | [English product introduction](npm/README.en.md)

# BoundaryXP MCP · BXP

**boundaryxp-mcp 0.4.0-rc.15 · B355 · Windows/Linux x64 · 27 tools / 17 resources**

| 简体中文 | English |
|---|---|
| [7+1 产品介绍](npm/README.zh-CN.md) | [7+1 product introduction](npm/README.en.md) |
| [完整安装与升级](npm/INSTALL.zh-CN.md) | [Installation and upgrades](npm/INSTALL.md) |
| [中文仓库首页](../../README.zh-CN.md) | [Repository homepage](../../README.md) |

[npm](https://www.npmjs.com/package/boundaryxp-mcp) · [Release](RELEASE.md) · [Directory status / 收录状态](DISCOVERY.md) · [Notices](NOTICES.md)

MCP 内置帮助：`bx_capabilities({"language":"zh-CN","help_topic":"tools"})`。

Built-in help: `bx_capabilities({"language":"en","help_topic":"tools"})`.

rc.15 / B355 支持从已完成且评审通过的团队任务生成完整 7+1 任务书和模板。同一岗位的多步任务各有稳定编号。`bx_documents_get` 返回两份 Markdown，V2 还提供分步正文 `package_artifact` 和含参数、溯源的 `workflow_artifact`。用 `bx_artifact_get` 分页读取，仅向岗位提供对应步骤正文。按 `record.batch_parameters` 填全 `values` 后调用 `bx_documents_instantiate`，无需模型即可生成新批次。保留行序、列数与分隔符，换参后复核行号引用和前置条件。原记录不变，不自动派发。

rc.15 / B355 generates a 7+1 taskbook and template from completed, approved team tasks. Repeated roles keep distinct step IDs. `bx_documents_get` returns two Markdown files. V2 also exposes `package_artifact` for step bodies and `workflow_artifact` for parameters and provenance. Read all pages with `bx_artifact_get`. Share only the intended step body with each recipient. Supply every value from `record.batch_parameters` to `bx_documents_instantiate` for a new batch without a model call. Preserve row order, columns and delimiters. Recheck row references and prerequisites after substitution. The original is preserved and nothing is dispatched.

[rc.15 · B355](RC15.md)

[中文 L2/L3 字典指南与示例](npm/guides/DICTIONARIES.zh-CN.md) · [English L2/L3 dictionary guide and examples](npm/guides/DICTIONARIES.md)

rc.13 的准备、提交、读取、取消和只重试保存五项工具继续保留；rc.14 新增模板实例化工具，原评审与历史文档不覆盖。

rc.14 adds template instantiation to the five reviewed-document tools introduced in rc.13. Formal-team taskbooks and templates share stable steps and dependencies; original reviews remain intact.

新增 `bx_documents_instantiate`，详见 [rc.14 完整团队任务书及批次模板](RC14.md)。
