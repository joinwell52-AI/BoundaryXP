# BoundaryXP rc.15 / B355 · 目录和审核进度

2026-12-16 · [Windows npm](https://www.npmjs.com/package/boundaryxp-mcp/v/0.4.0-rc.15) · [Linux npm](https://www.npmjs.com/package/boundaryxp-mcp/v/0.4.0-rc.15-linux.1) · [官方 MCP Registry](https://registry.modelcontextprotocol.io/?q=boundaryxp) · [发行回执](RC15-PUBLICATION.json)

**安装请以 npm 为准。** Windows x64 选 `0.4.0-rc.15`，Linux x64 选 `0.4.0-rc.15-linux.1`。已有安装请按[复制迁移指南](npm/INSTALL.md#updates)升级，保留原数据。目录更新不会替换本机安装。

| 入口 | 实际核对结果 |
|---|---|
| [Serverdex](https://serverdex.io/server/io-github-joinwell52-ai-boundaryxp) | 已保存并在公开页核对中英文 rc.15 / B355 简介。平台生成的命令仍引用 rc.14，编辑页没有独立的版本字段。 |
| [Glama](https://glama.ai/mcp/servers/joinwell52-AI/BoundaryXP) | 公开说明已显示 rc.15。Linux 构建、启动及 27 个工具和 17 项资源发现通过。平台已有 `0.4.0` 标签，拒绝创建 rc.15 发行。[实测记录](GLAMA-RC15.md) |
| [MCPServers](https://mcpservers.org/servers/www-npmjs-com-package-boundaryxp-mcp) | 已点击请求更新并收到确认。复查时简介仍为 rc.8，文档为 rc.14。 |
| [TensorBlock 网站](https://tensorblock.co/mcp/servers/github-joinwell52-ai-boundaryxp-16b09093) | rc.14 [#9525](https://github.com/TensorBlock/awesome-mcp-servers/pull/9525) 已合并，网站及 [GitHub 主分支](https://github.com/TensorBlock/awesome-mcp-servers/blob/main/docs/developer-productivity--utilities.md)均显示 rc.14。rc.15 [#10026](https://github.com/TensorBlock/awesome-mcp-servers/pull/10026) 已提交审核，尚未合并。 |
| [punkpeye #19484](https://github.com/punkpeye/awesome-mcp-servers/pull/19484) | 已更新到 rc.15，提交检查通过，等待审核。 |
| [OpenAI 社区插件 #57](https://github.com/openai/community-plugins/pull/57) | 候选插件 0.8.0 固定两平台 rc.15 编译包，等待审核。[安装说明](PLUGIN-MARKETPLACE.zh-CN.md) |
| MCPwell、ToolCenter | 分类页未能确认专属入口，不计入已更新清单。 |

## English · What customers can install

Use the npm packages linked above for current binaries. The [Windows guide](INSTALL.en.md) and [Linux guide](linux/INSTALL.en.md) distinguish clean installs from copy migration. Editing a directory listing does not upgrade a local installation.

- Serverdex displayed the new bilingual rc.15 description. Its generated commands still used rc.14. Glama displayed the new README and passed Linux startup and discovery. Glama's release selector still requires a version above its existing `0.4.0`.
- MCPServers acknowledged the refresh request. Its summary and documentation still referred to rc.8 and rc.14 respectively.
- TensorBlock's web profile and merged entry showed rc.14. The rc.15 update [#10026](https://github.com/TensorBlock/awesome-mcp-servers/pull/10026) is ready for review and remains unmerged. Local catalog generation returned 12,220 entries with one BoundaryXP record. Four diagnostics concerned other entries.
- The punkpeye submission check passed. The [candidate plugin](PLUGIN-MARKETPLACE.en.md) pins both compiled packages. Both PRs remain subject to review. No approval or listing in an official client marketplace is implied.

### Plugin acceptance

Windows and Linux x64 with Node 22.19 and 24.19 passed 9/9 each. The additional stdio cases used the published packages and synthetic model output. They checked two DEV steps, role-specific text, batch substitution, matching HTTP and MCP results, and original record retention. The inactive 66-file rc.14 fixture was copied to a separate target on each OS. An active source was rejected. An initial Windows digest expectation was corrected and a separate cold connection timeout passed on rerun. See the [test report](https://github.com/joinwell52-AI/community-plugins/blob/codex/boundaryxp-plugin-20261116/tests/boundaryxp/README.md) for scope and limitations.
