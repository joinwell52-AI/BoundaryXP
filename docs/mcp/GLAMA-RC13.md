# Glama rc.13 verification · 2026-12-02

**构建、原生启动及协议发现通过；发布被平台旧版编号阻塞。Build, native startup and discovery passed; release creation is blocked by the prior platform label.**

| Item | Observed value |
|---|---|
| Public listing | [BoundaryXP on Glama](https://glama.ai/mcp/servers/joinwell52-AI/BoundaryXP) |
| npm package | `boundaryxp-mcp@0.4.0-rc.13-linux.1` / B353 |
| Build ID | `01a236ca-b566-75e0-ab6d-b7919f57740b` |
| Pinned public commit | `a35e186867d1b25688cb1cbcae1b4a084a773e8e` |
| Build status / duration | `success` / 2m 8.4s |
| Native startup | `READY`, adapter `0.4.0-rc.13-linux.1` |
| Discovery | 26 tools / 17 resources in the build's MCP responses |
| Archive SHA-256 | `c6ad677ff51f6d1b5a6ebbe3363c62347253fc66aee40ddb9f7d597f5f672619` |
| Requested Glama version | `0.4.0-rc.13`; not published |
| Release rejection | `Version must be greater than the latest version (0.4.0).` |

本次先同步公开仓库，再使用 **Build** 单独构建。镜像下载固定 npm 编译包、校验 SHA-256、安装锁定依赖并启动真实原生 MCP。第一次创建发行提示镜像尚未上传完成；等待后重试，平台改为拒绝版本排序。此前平台自动编号 `0.4.0` 对应旧 rc.12 构建，不能将该编号冒称本轮版本，也不为绕过排序虚增产品版本。

条目简介已保存并重新读取 rc.13、26 工具及新文档功能；公开 README 已同步 rc.13。这些说明更新不等于 Glama Latest 已切换。旧平台发布、镜像和记录均保留。已在原支持请求补充新构建与准确报错，请平台做安全的元数据纠正；未重复新建工单。

Only the public product repository and immutable compiled npm archive were used. The new build successfully starts the native server and returns the new five document tools. After image upload, manual release creation rejects the real prerelease because the earlier auto-generated stable-looking label sorts higher. The prior rc.12 image is not replaced, renamed locally or relabeled as rc.13 evidence. Owner-side description and README updates are separate from release activation. Support has received a follow-up requesting metadata correction without restarting or migrating existing instances.

这是平台启动和协议发现验证，不是新的模型案例、任意任务语义准确率认证或付费托管开通。完整产品验收见 [rc.13](RC13-ACCEPTANCE.json)。未公开原始 Core 源码，未修改已有安装、任务、字典、配置或 58618。

[Admin build record](https://glama.ai/mcp/servers/joinwell52-AI/BoundaryXP/admin/dockerfile/tests/01a236ca-b566-75e0-ab6d-b7919f57740b) requires owner access. This document records the observed result publicly; it does not claim the blocked release was published.
