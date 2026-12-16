# BoundaryXP rc.15 / B355 on Glama

[Public listing](https://glama.ai/mcp/servers/joinwell52-AI/BoundaryXP) · [Public build input](https://github.com/joinwell52-AI/BoundaryXP/commit/12339f6ecda5e9e73d7eb1d3d115969b66b16eaf) · [Compiled package receipt](RC15-PUBLICATION.json)

## 2026-12-16 · Verification

| Check | Result |
|---|---|
| Public README | Synced from GitHub. The listing displayed rc.15 / B355. |
| Glama build | `01a27cd5-5250-7e16-8538-0b1d4109c3e8` succeeded in 2m 3.7s on public commit `12339f6`. |
| Input | [Linux x64 npm archive](https://registry.npmjs.org/boundaryxp-mcp/-/boundaryxp-mcp-0.4.0-rc.15-linux.1.tgz), verified SHA-256 `5644276d8f93c0c4fd2d5ff1553deba0f3af5fccd8ac0f9fa73b1991642ba567`. No private Core source was supplied. |
| Startup and discovery | READY, B-355. MCP server reported `0.4.0-rc.15-linux.1`. Discovery returned 27 distinct tools and 17 distinct resource URIs. |
| Glama release | The platform rejected `0.4.0-rc.15` because it requires a version greater than the existing `0.4.0`. The existing release was retained. |

Use the [Linux installation guide](linux/INSTALL.en.md) for the verified rc.15 package. The Glama release selector has its own history. Build and discovery checks do not measure semantic accuracy or confirm a hosted upgrade.

## 中文核验结果

Glama 公开说明已显示 rc.15 / B355。平台实际下载并校验 Linux x64 编译包，启动成功，发现 27 个工具、17 项资源。Glama 拒绝创建 `0.4.0-rc.15` 发行，原因是平台要求新版本高于已有的 `0.4.0`。旧发行保留，未用其他版本号替代。需要 rc.15 请按 [Linux 安装指南](linux/INSTALL.zh-CN.md) 选择准确版本。构建通过只验证安装、启动和发现，不代表托管实例已升级或业务判断通过认证。
