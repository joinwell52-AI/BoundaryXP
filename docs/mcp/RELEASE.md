# 当前版本 / Current release: 0.4.0-rc.13

2026-12-02：rc.13 / B353 新增五项评审后文档工具，生成中文任务书样例和工作模板草案，原评审、失败记录和历史任务保留。Windows / Linux 共 26 个工具、17 项资源。中英文帮助与页面下载均可使用，原有中英分析报告保留。

rc.13 adds five tools for documents derived from an approved review, with frozen review binding, atomic pair saving, cancellation and save-only retry. Document bodies are Chinese; controls/help are bilingual. Original reviews are retained. Existing installations are not replaced by publication.

**[rc.13 更新与用法 / Changes](RC13.md)** · [验收 / Acceptance](RC13-ACCEPTANCE.json) · [实际发布 / Publication](RC13-PUBLICATION.json) · [npm](https://www.npmjs.com/package/boundaryxp-mcp)

## 历史 / History: 0.4.0-rc.12

2026-11-28：Windows `0.4.0-rc.12` / Linux `0.4.0-rc.12-linux.1`，基于 B353。修复运算类型漏交、路径引文重复转义和预算明细共同字段漏填；仅在明确且无冲突的结构及原文条件下补全。原生 Core 已重新编译，返回完整固定加法预算的剩余额度。原始响应和补全记录保留。

rc.12 recompiles the native Core and synchronizes conservative B353 input repairs. Both platform packages retain 21 tools, 17 resources, complete bilingual reports and L2/L3 dictionaries. Release publication does not replace existing client installations or their data.

**[rc.12 更新与验收 / Changes and acceptance](RC12.md)** · [实际发布回执 / Publication receipt](RC12-PUBLICATION.json) · [npm](https://www.npmjs.com/package/boundaryxp-mcp)

## 历史：0.4.0-rc.11

2026-11-18：Windows `0.4.0-rc.11` / Linux `0.4.0-rc.11-linux.1` 已发布，基于 B348。一次分析保存完整中英报告，共用 Core 核验；API 模式先连接获取型号再保存；证据面板可折叠。原生计算算法未改，旧任务、失败记录、字典与配置保留。仍为 rc 预发行版。

Both platform archives were anonymously downloaded and matched the audited bytes. The official Registry rc.11 entry was read back successfully. Complete bilingual reports share calculation receipts; optional provider connection/model discovery and evidence disclosure follow B348. Publication does not forcibly upgrade existing installations.

**[rc.11 验收 / Acceptance](RC11.md)** · [发布回执 / Publication receipt](RC11-PUBLICATION.json) · [npm 同页安装 / In-page setup](https://www.npmjs.com/package/boundaryxp-mcp) · [目录状态 / Directory status](DISCOVERY.md)

## 历史：0.4.0-rc.10

2026-11-17：基于 **B345** 的 MCP 更新，Windows `0.4.0-rc.10`，Linux `0.4.0-rc.10-linux.1`。仍为 rc 预发行，21 个工具、17 项资源。

- L2 为 8 个 JSON＋README，L3 为 3 个 JSON＋README；MCP 与页面使用同一校验和保存流程。
- 字典页面双标签、五步导入、名称和绑定刷新保留；旧 rc.9 字典与 JSON 工具合同继续兼容。
- 模型设置独立保存，密钥掩码展示、留空保留；默认宿主 LLM 模式无需额外 API Key。
- 同步 B345 生成指令、流式接收记录与数学 JSON 转义处理；原生计算器算法未改。
- rc.9 → rc.10 复制迁移、双向回滚通过，原任务、失败记录、字典绑定和客户端配置保留。

**[rc.10 验收与摘要 / Acceptance and hashes](RC10.md)** · [npm 同页中英安装](https://www.npmjs.com/package/boundaryxp-mcp) · [中文规范](npm/guides/DICTIONARIES.zh-CN.md) · [English specification](npm/guides/DICTIONARIES.md)

rc.10 updates B345 dictionary folders, settings, instructions and response handling without changing the native calculator algorithm. Both platforms retain old data and dictionaries. Exact-package checks, host analysis and replay scopes are documented separately in the linked acceptance record. Original Core source remains private. Publication does not forcibly restart existing clients.

## 历史：0.4.0-rc.9

2026-11-16：L2 行业与 L3 企业自定义字典版，**21 个工具、17 个资源**，仍为 Windows x64 / B-335 的 rc 预发行版。新增 `bx_dictionary_format`、`bx_dictionary_validate`、`bx_dictionary_import`；工作台支持上传或粘贴 JSON、校验、导入和显式绑定。

[npm 同页中英安装](https://www.npmjs.com/package/boundaryxp-mcp) · [rc.9 Release 与编译包](https://github.com/joinwell52-AI/BoundaryXP/releases/tag/mcp-v0.4.0-rc.9) · [中文字典规范与示例](npm/guides/DICTIONARIES.zh-CN.md) · [English dictionary specification and examples](npm/guides/DICTIONARIES.md)

- UTF-8 JSON、JSON Schema、中英文 L2/L3 示例均随包提供，并可通过 MCP 资源直接读取。
- 字典按 ID、层级、版本保存；重复导入幂等，同版本不同内容拒绝覆盖。导入不会修改任务或自动绑定，旧版本与历史报告保留。
- 最终 tgz 安装后完成标准 stdio 功能检查：四份示例、格式错误、版本冲突、查询绑定、重启保留、两项原生计算及报告复验。计算输入为明确标注的集成测试 fixture，不冒称新增真实模型分析。
- rc.8 升级与双向回滚的任务、绑定、配置和自定义字典保留已核对。一次依赖安装超过测试框架 10 分钟时限；保留该超时记录，安装完成后另行运行独立核验并通过。最后一次文档调整后的 266 个非 Markdown 清单项与升级测试包相同，最终 tgz 另行完成新装功能验收。
- 归档 SHA-256：`3d85d42050fadf94228d88545bb7bd5c21cbd81bdb91a34889c28d06a7cb7750`。Core 二进制不变；不交付原始 Core 源码。未改动已有用户安装或 58618。

**rc.8 可以直接升级，无需卸载。** 旧更新器固定检查 18 个工具，需要一次性使用 rc.9 bootstrap 安装器。管理安装与直接 npx 用户分别按[中文升级指南](npm/INSTALL.zh-CN.md#升级)或[English upgrade guide](npm/INSTALL.md#updates)操作，保留原路径和数据副本。

rc.9 adds custom L2/L3 dictionary format, validation and import through MCP and the workbench, with bilingual examples and 21 tools / 17 resources. Exact-package stdio checks passed, including immutable versions, preserved tasks/bindings, restart and native calculation/report rechecks using an explicit integration fixture. An installation run exceeded its test-runner timeout; independent post-installation and rollback verification passed afterward. The unchanged executable content was checked by manifest, and the final archive was installed and tested separately. Existing installations are not forcibly upgraded. See the attached ACCEPTANCE.json for scope and limitations.

## 历史：0.4.0-rc.8

2026-11-15：公开发布宿主 LLM 分析接入版，仍属于 rc 预发行系列。标准 stdio MCP，18 工具、10 资源。默认使用当前宿主聊天模型，无需额外 API Key；兼容模型 API 模式保留为可选配置。

[npm 与同页中英安装](https://www.npmjs.com/package/boundaryxp-mcp) · [rc.8 Release](https://github.com/joinwell52-AI/BoundaryXP/releases/tag/mcp-v0.4.0-rc.8) · [官方 MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.joinwell52-AI%2Fboundaryxp/versions/0.4.0-rc.8)

- 宿主读取完整 prepare 规范，由 LLM 分析，再通过 complete 提交；原生 Core 独立核验提交的计算输入并保存结果。MCP 本身不是模型。
- 页面支持宿主模式设置、复制分析请求和项目深链接；原文、LLM 判断、计算回执、报告与复验分别保留。
- B-335 原生 Core 字节保持不变。交付包不含原始 Core 实现源码；适配器、UI 与必要资源随包交付。
- 归档 SHA-256：`498d0c297c7269c1b2240d823175ce854b454c5e742fce58301315a57aff5929`，3,947,237 bytes，278 个成员。
- 本地回归、损坏包拒绝、旧版升级、活动连接延后切换、数据复制迁移及双向回滚通过。旧任务、配置及失败记录保留。
- 真实宿主模型案例已在本地候选版完成；最终归档重新提交同一保存的真实响应，4 项计算通过、无 invalid，报告复验一致。该归档验收是回放，不冒称新模型请求。
- 现有连接不强制重启。需要更新运行资源时，管理安装使用复制迁移；不要跳过迁移检查或同时以两个版本写入同一目录。

The published rc.8 prerelease adds current-host LLM analysis over standard MCP, with optional server-side model API profiles. The native B-335 Core is unchanged. Exact-package upgrade, rollback, preserved-history checks and replay of a saved real host response passed (four verified calculations and matching recheck report). Browser guidance and direct project links were checked. Existing clients and the separate local workbench are not forcibly changed.

## 历史：0.4.0-rc.7

2026-11-14：npm 首页改为同页的完整中文与英文独立章节。顶部“简体中文 / English”和两种安装入口均跳转本页对应章节；客户阅读中文和完整安装说明不必离开 npm。

[npm 默认入口](https://www.npmjs.com/package/boundaryxp-mcp) · [中文](https://www.npmjs.com/package/boundaryxp-mcp#简体中文) · [English](https://www.npmjs.com/package/boundaryxp-mcp#english) · [rc.7 Release](https://github.com/joinwell52-AI/BoundaryXP/releases/tag/mcp-v0.4.0-rc.7)

- 包 SHA-256：`da10e331c3bac74db2e88e5c0fd74a83c84d92a75801cf6be743fd4a1edc22e8`，3,940,651 bytes，277个归档成员。
- 本地归档和 npm 新装通过：18 工具、10 资源、中英多 DEV 导入和工作台 HTTP 200，零模型调用；匿名下载与验收包完全一致。
- 已实际点击 rc.7 页面四个导航入口，地址均保留在 npm 同页；完整安装命令一致，39 个页内标题锚点通过静态核对。默认公开页的缓存同步与指定版本页面分开核对。
- 官方 MCP Registry rc.7 已登记并读回。Core、运行资源、适配器执行代码和依赖与 rc.6 一致；未改动 58618、既有任务或配置。

The rc.7 documentation release includes full Chinese and English introductions and installation guides on the same npm page. All four in-page navigation links were exercised. Public registry installation and exact archive verification passed. Core and runtime behavior are unchanged.

## 历史：0.4.0-rc.6

2026-11-14：npm首页使用英文正文，顶部提供“简体中文 / English”独立入口；中文产品介绍及两份完整安装指南分别维护，不逐段混排。仓库首页、MCP导航和旧guides入口同步。

[中文介绍](npm/README.zh-CN.md) · [English introduction](npm/README.md) · [中文安装](npm/INSTALL.zh-CN.md) · [English installation](npm/INSTALL.md) · [rc.6 Release](https://github.com/joinwell52-AI/BoundaryXP/releases/tag/mcp-v0.4.0-rc.6)

- 包 SHA-256：`d243eeab864a99770dbf7258bc3b64df2d674ff31cdaa97871747e606fe3c1b2`，3,928,786 bytes，276个归档成员。
- 本地归档和npm新装均通过：18工具、10资源、两份中英多DEV导入、工作台HTTP 200，零模型调用。npm匿名下载与本地最终包逐字节一致。
- 四份语言文档与包内源文件一致，英文正文不混入中文段落；两份安装指南的命令块完全相同，9个公开文档目标均HTTP 200。
- 已实际打开npm rc.6，点击中文介绍、中文安装、English安装切换，并核对仓库双语首页。
- 仅文档和版本元数据改变，Core、运行资源、适配器执行逻辑及依赖身份与rc.5一致。未访问或更改58618、既有任务和配置。

The rc.6 documentation release provides separate English and Simplified Chinese product and installation pages. Exact-archive and public npm installation checks passed. The npm language link and both installation pages were opened in the browser. Runtime behavior is unchanged.

## 历史：0.4.0-rc.5

2026-11-14：按公开仓库的产品定义修正npm说明；恢复旧 `guides/README.md` 入口，使用完整公开链接，分清固定版本npx接入与管理安装自动更新。产品仓库现已公开，核心实现源码仍在独立私有源码仓库维护。

[npm产品页](https://www.npmjs.com/package/boundaryxp-mcp) · [rc.5 Release](https://github.com/joinwell52-AI/BoundaryXP/releases/tag/mcp-v0.4.0-rc.5) · [目录状态](DISCOVERY.md)

- 包 SHA-256：`dc03511dc1e91d024e2ba17ba24f420b345224acc039541959fb45940e133c41`，274个归档成员。
- 本地归档新装、npm匿名下载字节核对、npm新装和stdio调用通过：18工具、10资源、两个中英多DEV示例、工作台HTTP 200、零模型调用。
- npm README 中10个不同的公开指南链接全部返回200；旧入口在浏览器中实际打开正常。
- Cursor插件清单变量替换后的真实 `npx.cmd` 入口启动通过，发现18工具、10资源并打开页面。此项是标准输入输出验收，不冒称Cursor市场已经上架或本轮做过新的IDE界面分析。
- 只有文档、package版本和锁文件根版本改变；Core、完整runtime、可执行适配器和依赖身份与rc.4相同。未修改既有任务、宿主配置或58618。

The documentation-only release aligns the npm introduction with the public product repository and repairs guide links. Public-registry installation, actual stdio entry points and the workbench passed isolated checks. Marketplace approval remains separate. Existing installations are not forcibly upgraded.

## 历史：0.4.0-rc.4

2026-11-14：重写npm中英文产品介绍，补齐7+1八个维度、父子任务与多个DEV案例、LLM判断和计算复核的关系、报告内容和使用流程；增加官方Registry身份与检索关键词。未改变B-335 Core、适配器运行逻辑、页面或依赖版本。

[npm产品页](https://www.npmjs.com/package/boundaryxp-mcp) · [rc.4 Release](https://github.com/joinwell52-AI/BoundaryXP/releases/tag/mcp-v0.4.0-rc.4) · [目录收录](DISCOVERY.md)

- SHA-256：`d1be10f19090431352f5b92a55f093aad69b49dc74acb8528caa0ad417509643`。
- 从npm匿名下载与本地最终包完全一致；从npm重新安装及真实stdio验收通过，18工具、10资源、2份中英多DEV示例、页面HTTP 200、零模型调用。
- 浏览器已确认npm页面实际显示rc.4及新版7+1介绍。官方MCP Registry发布成功并已读回记录。
- 只改变README、安装/发布说明、CHANGELOG和包身份元数据；rc.3的升级回滚及模型/IDE证据按未变组件复用，不声称本次新增模型或Cursor界面验收。
- 既有任务、配置、失败记录和58618不变；六项附件包含编译包、指南、摘要、依赖、notices与脱敏验收。

The rc.4 release changes documentation and discovery metadata only. Core, executable adapter logic, runtime resources and dependency versions are unchanged. Public-registry installation and actual stdio calls passed; no new model analysis is claimed.

## 历史：首次npm发行 / First npm release

**boundaryxp-mcp 0.4.0-rc.3 · B-335 · 2026-11-14 · Windows x64 · MIT**

[npm公开安装入口](https://www.npmjs.com/package/boundaryxp-mcp) · [GitHub预发行](https://github.com/joinwell52-AI/BoundaryXP/releases/tag/mcp-v0.4.0-rc.3) · [完整安装说明](npm/INSTALL.md)

这是首次npm发行。此前rc.2是本机及Cursor的内部测试包，不是此前npm版本。发布指定next渠道；registry首次发行后实际返回next和latest均指向0.4.0-rc.3，包版本仍明确标为预发行。This is the first npm release; earlier local rc.2 packages were internal tests.

## 包身份 / Identity

- 文件：`boundaryxp-mcp-0.4.0-rc.3.tgz`
- 大小：3,921,067 bytes；274个归档成员。
- SHA-256：`6b751dec9d690afb61b2627dda1e3d1baf59948c27a2719fb5dcf26f342a40aa`
- 原生Core：`e41e0dc3e853d2fc52425d4d660b9a91caea1a897ac756770520efd7ecfeee2c`
- Runtime manifest：`85b6324362c4ea94c41a529d85fab3567ecdedd6e7829941ea7b1785d5a2c3f9`

安装包不含核心C++和原JavaScript Core源码、账号、凭据或个人任务。接口、UI、提示词及必要资源仍可读。B-335核心及运行资源与此前验收版本完全一致。MIT许可保持不变，第三方组件各保留原许可。

## 实际验证 / Verification

- npm发布命令成功；等待registry处理完成后匿名下载，同本地验收tgz逐字节一致，SHA-512与registry一致。
- 从npm重新安装精确版本，通过真实managed安装及原生MCP自检；18工具、10资源、中英帮助、页面HTTP 200。
- 中英文完整任务分别导入，均保留一个父任务和两个DEV子任务；校验、保存新项目及读取列表成功，零模型请求。
- 本机rc.2测试包到最终rc.3的升级、连接保持、重新连接、回滚、篡改拒绝通过；8个测试任务文件及宿主/profile配置保持一致。
- 适配器回归51项：47通过、0失败、4个专用夹具项另行记录；本次执行真实安装及迁移。依赖审计零漏洞。
- Core、625案操作数对比、真实模型及Cursor/Codex界面历史证据按未变组件摘要复用；本次不冒称新的模型分析或IDE界面验收。

The exact public archive was anonymously downloaded and installed from npm, then exercised through native stdio calls and its HTTP workbench. This is engineering publication acceptance, not a new model-accuracy claim. Earlier immutable-component evidence is explicitly reused.

## 同步附件 / Assets

安装包、指南ZIP、SHA256SUMS、DEPENDENCIES、THIRD-PARTY-NOTICES、ACCEPTANCE共六个附件。GitHub仓库当前仍为私有，其可见性与npm公开包不同；不需要访问GitHub才能从npm安装。原论文Release及[rc.2内部测试记录](rc2/RELEASE.md)保留。

现有用户任务、配置和失败记录不作为测试目录；未访问或修改58618。未来切换GitHub公开可见性前仍需完成历史PR引用清理。
