# 0.4.0-rc.18 · B361

生成 7+1 任务书、绑定模板参数和换参复核时，支持的列尾单位可以加括号。例如「金额元」与「金额（元）」匹配，原表头和数据保留。元与万元、kg 与 g 仍会被拦截。单位区分大小写，不自动换算。

Taskbook generation, template binding and batch checks now accept optional parentheses around supported trailing units. For example, “Mass kg” and “Mass (kg)” keep their original spelling. Different units or scales such as kg and g still block generation. Units are case-sensitive and values are never converted.

# 0.4.0-rc.17 · B360

rc.17 / B360 生成 7+1 任务书和工作模板时，从评审快照提取原文，按原顺序核对每一行。重复业务键会保留，表后的报告引用单独处理。漏行、错序、重复抄行或引文定位不唯一时，先按诊断修订草案。跨岗依赖使用原任务节点编号。需要独立复算时，先保存并核对独立证据，再读取上游报告、比对并保存正式报告。换参后重新核对各岗位的输入表和可识别的派生字段。

rc.17 / B360 builds the 7+1 taskbook and template from the reviewed source. It preserves repeated keys in their original order and keeps report references outside the table. Correct missing, repeated or reordered rows and ambiguous quotations before saving the pair. Use original task node IDs for handoffs. Where independent checks are required, save and verify independent evidence before reading the upstream report, comparing results and saving the final report. Each new batch is checked across roles for table values and recognized derived fields.

# 0.4.0-rc.16 · B358

rc.16 / B358 在生成 7+1 任务书和工作模板前核对主任务、子任务的输入表与交接依赖。数量冲突时先看诊断，确认修订只生成待评审副本。相同岗位的多步任务保留独立编号。用 `bx_documents_get` 读取两份 Markdown、`package_artifact` 和 `workflow_artifact`，用 `bx_artifact_get` 分页读取正文。按 `record.batch_parameters` 将必填值传给 `bx_documents_instantiate`。有可选 `ROWS` 字段时可按原列序和分隔符追加记录，每行一条。维护区间使用整数分钟，开始须早于结束。多个标签页可交错换参下载，无需再调用模型。原件和原评审保留，新批次须独立核对，不自动派发。

rc.16 / B358 checks input tables and handoffs across the main task and subtasks before generating the 7+1 taskbook and template. Review conflicts first. Confirming a correction creates a separate draft for review. Repeated roles keep distinct step IDs. Use `bx_documents_get` for both Markdown files, `package_artifact` and `workflow_artifact`. Read each with `bx_artifact_get`. Pass required `record.batch_parameters` values to `bx_documents_instantiate`. Where an optional `ROWS` field exists, append one record per line with the original columns and delimiters. Enter maintenance windows in whole minutes with start before end. Multiple tabs can download separate batches without another model call. Original files and reviews remain intact. Verify each new batch separately. Nothing is dispatched.

# 0.4.0-rc.15 · B355

rc.15 / B355 支持从已完成且评审通过的团队任务生成完整 7+1 任务书和模板。同一岗位的多步任务各有稳定编号。`bx_documents_get` 返回两份 Markdown，V2 还提供分步正文 `package_artifact` 和含参数、溯源的 `workflow_artifact`。用 `bx_artifact_get` 分页读取，仅向岗位提供对应步骤正文。按 `record.batch_parameters` 填全 `values` 后调用 `bx_documents_instantiate`，无需模型即可生成新批次。保留行序、列数与分隔符，换参后复核行号引用和前置条件。原记录不变，不自动派发。

rc.15 / B355 generates a 7+1 taskbook and template from completed, approved team tasks. Repeated roles keep distinct step IDs. `bx_documents_get` returns two Markdown files. V2 also exposes `package_artifact` for step bodies and `workflow_artifact` for parameters and provenance. Read all pages with `bx_artifact_get`. Share only the intended step body with each recipient. Supply every value from `record.batch_parameters` to `bx_documents_instantiate` for a new batch without a model call. Preserve row order, columns and delimiters. Recheck row references and prerequisites after substitution. The original is preserved and nothing is dispatched.

# 0.4.0-rc.14 · B354 prerelease / 预发行版

- 完整 FCOP 团队任务书、共享步骤模板；相同岗位保留独立编号、正文、前置条件与本轮 TASK/REPORT 引用。
- 新增 `bx_documents_instantiate`，按明确参数生成新批次任务书，零模型调用，原评审、原文档、失败记录及配置保留。共 27 工具、17 资源。
- Complete formal-team taskbooks and shared-step templates; explicit batch instantiation preserves original documents and executes no task. Native Core is unchanged from B353.
- Pin transitive `cross-spawn` to 7.1.1 to address the Windows injection advisories GHSA-ghv9-86vm-4v8m, GHSA-m6qr-m48x-3xhh and GHSA-w3gc-668g-rf8f. The release dependency audit is recorded separately from historical package audits.

# 0.4.0-rc.13 · B353 prerelease / 预发行版

- 补齐已通过评审任务的中文 7+1 任务书样例和可复用工作模板草案：5 个新 MCP 工具，共 26 工具、17 资源。
- 当前宿主 LLM 撰写，原生 Core 的既有评审独立保留；精确绑定来源、评审、字典和版本。两份文件校验后成对保存，支持取消、失败保留、仅重试保存及中英文界面下载。
- Add reviewed taskbook and workflow draft generation through the current host LLM. Bind exact source/review/dictionary identities; preserve original assessments and failures; publish the validated pair atomically. Five new tools, 26 total; 17 resources.
- Generated documents are Chinese drafts, distinct from the saved bilingual assessment reports. They do not grant authority or establish semantic correctness. Existing installs are not modified by publication.

# 0.4.0-rc.12 · B353 prerelease / 预发行版

rc.12 / B353：修复运算类型漏填、Windows 路径引文重复转义与预算明细共同字段漏填。仅按明确且无冲突的结构和原文补全，原始响应与补全记录保留；原生 Core 输出完整固定预算的剩余金额。

rc.12 / B353: recover omitted operation kinds, an extra Windows-path escaping layer, and missing shared budget-allocation fields only from explicit, unambiguous input and exact source matches. Original responses and adaptation receipts are preserved. The native Core reports remaining complete fixed budget.

# 0.4.0-rc.11 · B348 prerelease / 预发行版

- Save complete Chinese and English seven-step reports from one analysis, sharing evidence and native verification. Read either language and bilingual Markdown through `bx_result_get`; retain old monolingual reports without inventing translations.
- Synchronize explicit provider connection using draft credentials, streamed connection status, model selection invalidation and the evidence panel disclosure.
- Preserve existing tasks, dictionaries, configuration and failed jobs. Native Core algorithms are unchanged; release validation is recorded separately in `mcp/RC11-RELEASE.md` in the private source repository.

# 0.4.0-rc.10 · prerelease / 预发行版 · 2026-11-17

- Adopt the B-345 workbench, instructions, API streaming/receipt handling, request counting and report math-escape decoding. Native Core algorithms and binary remain unchanged; this is not a new semantic-accuracy claim.
- Add complete directory imports over MCP and UI: L2 8 JSON + README; L3 3 JSON + README. Provide separate Chinese/English directories, ZIPs, built-in format help and digest validation. Keep rc.9 single-JSON dictionaries and IDs compatible.
- Separate model and dictionary saves; persist aliases, bindings and private API settings. Blank keys retain existing credentials and only masked keys reach the page. Default analysis remains the current host LLM.
- Keep 21 tools and 17 resources. Runtime changes require copy migration; existing tasks, failures, reports, configuration and old dictionaries remain preserved. Updates do not interrupt active clients or touch a separate workbench installation.

# 0.4.0-rc.9 · prerelease / 预发行版 · 2026-11-16

- Add versioned custom L2/L3 dictionary format, validation and import tools: 21 tools / 17 resources, keeping the original 18 tools compatible.
- Add a bilingual workbench upload/paste dialog, JSON Schema download, four Chinese/English examples and explicit binding through existing settings.
- Preserve built-in identities, prior custom versions, task snapshots and reports; changed content at the same version is rejected. Runtime upgrades use verified copy migration.
- Core binary and B-335 calculation behavior are unchanged. Publication does not replace existing clients. Upgrade from rc.8 with the rc.9 installer once; the old fixed-18-tool probe cannot accept 21 tools. The new probe validates declared tool names and supports rollback.

# 0.4.0-rc.8 · 2026-11-15

- Standard MCP host prepare/complete analysis, without a separate model API key. API profiles remain optional.
- Host-mode page settings and chat handoff; explicit interrupted preparation behavior and preserved histories.
- Same B-335 native Core binary; new MCP runtime requires verified copy migration for existing data.
- 18 tools / 10 resources retained. Chinese and English help, same-page npm installation guides updated.

# 0.4.0-rc.6 (separate language guides)

## 0.4.0-rc.7 · 2026-11-14

- npm 首页改为完整中文、英文独立章节，语言导航和完整安装说明均在同页阅读，无需跳转仓库切换语言。
- npm now contains complete Chinese and English sections with in-page language and installation navigation. Core, runtime, adapter execution logic and dependencies are unchanged.
- 文档更新不修改既有安装、任务、配置或 58618。

- Provide separate English and Simplified Chinese product pages and complete installation, API, upgrade and troubleshooting guides.
- Add direct language navigation for npm and the public product repository.
- Preserve the B-335 Core, runtime, adapter execution logic, dependency identities and existing task/configuration paths.

# 0.4.0-rc.5 (public documentation and installation links)

- Repair public guide links and document the now-public product repository, while keeping implementation source private.
- Add an exact-version npx quick start and separate it from managed automatic updates. Link model setup, multi-DEV examples and tool help directly.
- Preserve the B-335 Core, adapter logic, runtime and dependency versions. No task data or existing host configuration is changed.

# 0.4.0-rc.4 (product introduction and discovery)

- Rewrote the bilingual npm introduction around 7+1 task boundaries, parent/child examples, independent LLM judgment and native calculation receipts.
- Added MCP Registry ownership metadata and search keywords. Metadata preparation does not mean a directory has accepted the listing.
- Updated installation examples; no Core, adapter logic, runtime resources, task data or dependency changes from rc.3.

# 0.4.0-rc.3 (first npm prerelease)

- Use the public package identity boundaryxp-mcp and the next prerelease channel. Retain MIT and ship the unchanged compiled B-335 Core without original Core source.
- Update registry lookup and keep the old private package identities accepted for explicit local migration and rollback. Old rc.2 installations need the new bootstrap once to change package identity.
- Include bilingual installation, API, multi-DEV, tool and recovery guides. Preserve data and configuration; no model, UI, calculation or native-runtime changes.

# 0.4.0-rc.2 (automatic updates, unpublished)

- Opt-in HTTPS registry checks and background archive preparation; automatic activation at the next start after all managed clients exit.
- Preserve active tasks, profiles and host settings. Copy and verify data for opted-in cross-runtime updates; retain old results and failures.
- Reject downgrades, unapproved prereleases, damaged archives and stale candidates. Suppress the rolled-back release in automatic checks.
- Expose managed update status in bx_capabilities, preserving the 18-tool contract and B-335 native Core.
- Bootstrap migration backs up the recognized legacy launcher. No public publication or changes to 58618.

# 0.4.0-rc.1 (release candidate, unpublished)

- The joint-result panel states its whole-document scope in Chinese and English even when a child is selected; saved verdicts and B-335 runtime files remain unchanged.
- Keep the stable B-335 native calculation implementation; add explicit per-check scope metadata so auxiliary checks are not confused with whole-task conclusions.
- Read the help version from package metadata. Preserve separate LLM judgments, program receipts, historical results and immutable data migrations.
- Add reproducible connection diagnostics and private saved-operand parity checks. Release artifacts and public documentation are prepared separately from the private source repository.
- Publication remains a separate, explicitly authorized operation. A release candidate label does not mean all acceptance gates have passed.

# 0.4.0-native.3 (private native candidate, unpublished)

- Accept a single unambiguous JSON object behind model prose or a JSON fence, retain raw-response hashes and framing evidence, and reject ambiguous/multiple objects. No extra model request or automatic retry.
- Document the existing Boolean AST and variable-name contract; require a literal true child for parent-only consistency checks. Invalid operations remain explicit failures rather than guessed formulas.
- Source import adds portable B-335 baseline preparation, pinned toolchain inputs and documented local build gates. Source synchronization does not activate or publish a product.
- Independent LLM judgments and calculator receipts remain separate; compare conclusions for the same target and proof scope. Auxiliary rule checks are not full child-task conclusions.

# 0.4.0-native.1 (private native candidate, unpublished)

- B-335 C++20 / Node-API 8 core for Windows x64; no original JavaScript Core, C++ source, bytecode or source fallback in the delivery package.
- Curated local host/UI, bilingual help and 18 unchanged MCP tools; multi-DEV tasks, dictionaries, reports and native recheck share one data store.
- Verified copy migration across runtime identities with an explicit `--migrate-data`, retained source data and paired release/data rollback.
- Translation uses the task's configured provider/model; optional Codex report transport retains one-request/no-retry behavior.
- Full-width joint report on tablet/desktop layouts; no changes to the existing 58618 installation.
- No public release, no automatic installation switch, and no macOS/Linux/ARM64 acceptance claim.

# 0.3.0-rc.1 (unpublished)

- Generic `@boundaryxp/mcp` candidate identity and `bxp` command; 18 MCP tools and existing task contracts retained.
- Shared authenticated loopback broker for matching stdio clients; independent lifecycle from any one host process.
- Standard npm root dependency installation, with fixed B-333 runtime bytes; no second runtime install for new packages.
- Explicit registry version checks, HTTPS downloads, archive integrity and package identity checks before activation.
- Local managed installation, immutable releases, probes, state-preserving updates and rollback; no public publish or automatic rollout.
- Bilingual installation/recovery help and portable client configuration. Compatibility from the old preview package is tested independently of live installations.
