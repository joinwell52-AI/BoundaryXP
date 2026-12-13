# rc.14 / B354 publication and directory status

Checked December 13, 2026. Public availability, platform build success and PR approval are different states. No customer installation was changed; original Core source remains private.

| Destination | Current observed state |
|---|---|
| [npm](https://www.npmjs.com/package/boundaryxp-mcp) | Windows `latest`/`next`: `0.4.0-rc.14`; `linux`: `0.4.0-rc.14-linux.1`. Both anonymous downloads match the accepted SHA-256 values. The default page subsequently opened in the signed-in browser and showed rc.14 with Chinese/English sections and both installation guides on the same page. An unauthenticated HTTP page request still returned Cloudflare 403; anonymous webpage rendering is not claimed as verified. |
| [Official MCP Registry](https://registry.modelcontextprotocol.io/?q=boundaryxp) | `io.github.joinwell52-AI/boundaryxp`, rc.14 published with the exact npm version reference. |
| [GitHub releases](https://github.com/joinwell52-AI/BoundaryXP/releases) | Windows/Linux rc.14 archives and checksum files published; anonymous downloads match npm. English/Chinese setup, upgrade, taskbook/template and tool documentation updated. |
| [Glama](https://glama.ai/mcp/servers/joinwell52-AI/BoundaryXP) | rc.14 / B354 build and native discovery passed: 27 tools / 17 resources. Release creation rejected because rc.14 sorts below the old platform `0.4.0` label. [Current evidence](GLAMA-RC14.md). No invented stable version or old-release deletion. |
| [Serverdex](https://serverdex.io/server/io-github-joinwell52-ai-boundaryxp) | Existing free claimed listing edited successfully, Saved returned, public description read back as rc.14 / B354 in both languages. Automatically generated version and commands still show rc.13 with `--data-root`. Follow npm's current guide. No paid tier purchased. |
| [TensorBlock #9525](https://github.com/TensorBlock/awesome-mcp-servers/pull/9525) | rc.14 update submitted; open and review required. Prior rc.13 #7644 is merged. Single existing entry changed. Local catalog: 11,930 entries; two pre-existing duplicate URL errors in unchanged marketing-sales and security entries; zero BXP errors. |
| [punkpeye #19484](https://github.com/punkpeye/awesome-mcp-servers/pull/19484) | Existing PR updated to rc.14, upstream drift merged, submission check successful. Both READMEs retain the requested Glama backlink; latest build evidence supplied. Open, maintainer review pending. |
| [OpenAI community plugin #57](https://github.com/openai/community-plugins/pull/57) | Plugin 0.7.0 pins Windows/Linux rc.14. Four Windows/Linux × Node 22.19/24.19 canonical suites passed 9/9 each; actual stdio document cases and 66-file copy migration passed. Compiled-dependency eligibility and marketplace review remain pending. No official-catalog approval claimed. |
| [MCPServers](https://mcpservers.org/servers/www-npmjs-com-package-boundaryxp-mcp) | Existing public npm-linked listing. No rc.14 cache refresh is claimed in this run. |
| Cursor Marketplace | Submission remains paused at the owner's request. |

Plugin integration uses synthetic regression model output, not new business-semantic acceptance. Linux's additional cold-install document test initially exceeded a 60-second client connection timeout; a separate retained rerun passed with 240 seconds. The Windows plugin's external dependency lock initially retained an older cross-spawn entry; it was updated to 7.1.1 and audited/retested before PR publication. Product npm archives already contained the fixed dependency. Unrelated marketplace suites were not rerun. Original failures remain in private evidence.

[Publication readback](RC14-PUBLICATION.json) · [Final package gates](RC14-RELEASE-GATES.json) · [Features and acceptance scope](RC14.md) · [Historical directory records](DISCOVERY.md).

## 简体中文

**已完成发布：npm、官方 Registry、GitHub Windows/Linux 编译发行。** 已完成目录维护：Glama 本版构建和工具发现通过；Serverdex 双语简介已保存并公开读回 rc.14；TensorBlock 已提交新更新 PR，punkpeye 与 OpenAI 社区插件的原 PR 已同步。

**仍需平台处理：** Glama 旧 `0.4.0` 排序阻塞 rc.14 发行；Serverdex 自动命令仍缓存 rc.13；三个 PR 均待维护者审核。MCPServers 缓存未宣称刷新。测试、收录和发布不等于第三方批准，也不等于任意任务语义正确性认证。

没有公开原始 Core 源码，没有替换已有 MCP 安装，没有访问或修改 58618。升级仍应保留原任务、字典、配置和失败历史。
