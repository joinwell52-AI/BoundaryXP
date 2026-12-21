[简体中文产品介绍](npm/README.zh-CN.md) | [English product introduction](npm/README.en.md)

# BoundaryXP MCP · BXP

**boundaryxp-mcp 0.4.0-rc.18 · B361 · Windows/Linux x64 · 27 tools / 17 resources**

| 简体中文 | English |
|---|---|
| [7+1 产品介绍](npm/README.zh-CN.md) | [7+1 product introduction](npm/README.en.md) |
| [完整安装与升级](npm/INSTALL.zh-CN.md) | [Installation and upgrades](npm/INSTALL.md) |
| [中文仓库首页](../../README.zh-CN.md) | [Repository homepage](../../README.md) |

[npm](https://www.npmjs.com/package/boundaryxp-mcp) · [Release](RELEASE.md) · [Directory status / 收录状态](DISCOVERY.md) · [Notices](NOTICES.md)

MCP 内置帮助：`bx_capabilities({"language":"zh-CN","help_topic":"tools"})`。

Built-in help: `bx_capabilities({"language":"en","help_topic":"tools"})`.

- **表头单位**　生成 7+1 任务书、绑定模板参数和换参复核时，支持的列尾单位可以加括号。例如「金额元」与「金额（元）」匹配，原表头和数据保留。元与万元、kg 与 g 仍会被拦截。单位区分大小写，不自动换算。
- **7+1 任务书**按评审原文逐行核对，保留重复业务键和行序。表后的报告引用单独处理。漏行、错序、重复抄行或引文定位不唯一时，需先修订草案。
- **跨岗交接**使用原任务节点编号。要求独立复算时，先保存并核对独立证据，再读上游报告、比对并保存正式报告。
- **复用工作模板**时，各岗位会重新核对新批次的输入与派生字段。换参无需再调用模型，原件保留，不自动派发。

- **Column units**  Taskbook generation, template binding and batch checks now accept optional parentheses around supported trailing units. For example, “Mass kg” and “Mass (kg)” keep their original spelling. Different units or scales such as kg and g still block generation. Units are case-sensitive and values are never converted.
- **7+1 taskbooks** keep repeated business keys in source order and separate report references from data rows. Correct missing, duplicated or reordered rows and ambiguous quotes before saving.
- **Handoffs** use the original task node IDs. For independent checks, save and verify evidence before reading upstream results, comparing them and saving the final report.
- **Reusable templates** recheck table values and recognized derived fields across roles for each new batch. Changing parameters requires no model call, preserves the original and never dispatches work.

[rc.18 · B361](RC18.md)

[中文 L2/L3 字典指南与示例](npm/guides/DICTIONARIES.zh-CN.md) · [English L2/L3 dictionary guide and examples](npm/guides/DICTIONARIES.md)

rc.13 的准备、提交、读取、取消和只重试保存五项工具继续保留；rc.14 新增模板实例化工具，原评审与历史文档不覆盖。

rc.14 adds template instantiation to the five reviewed-document tools introduced in rc.13. Formal-team taskbooks and templates share stable steps and dependencies; original reviews remain intact.

新增 `bx_documents_instantiate`，详见 [rc.14 完整团队任务书及批次模板](RC14.md)。
