# Glama rc.14 / B354 verification · 2026-12-13

**Build and native discovery passed; exact rc.14 release creation is blocked by Glama's prior `0.4.0` version.** npm and GitHub rc.14 packages are published independently.

| Field | Observed result |
|---|---|
| Test | `01a27003-f22e-700c-b8e3-2ca3cddcb5a5` |
| Build status / duration | success / 18.8 seconds |
| Public commit | `913de406e35fa0d06e7f6ca1a7ae3be5874e8d22` |
| npm package | `boundaryxp-mcp@0.4.0-rc.14-linux.1` |
| Archive SHA-256 | `49a7c5bbb00374d828dd6b78d263d70cd6a1970d552474c50eef15d5dd545e57` |
| Startup | READY, B-354, `0.1.0-candidate.031-r1.2-ui.354` |
| MCP discovery | 27 tools / 17 resources; includes `bx_documents_instantiate` |
| Runtime manifest | `757be10e0d3be20be4cf974769c028fa76661d154c3b33801ceb268a317a3329` |
| Native Core | `48151c7b57122e20e12eb3a034273426047336c1a65f69e83e50641615db7bdb` |
| Release attempt | Version `0.4.0-rc.14` rejected: “Version must be greater than the latest version (0.4.0).” |

The owner session was restored and repository synchronization requested. The build downloaded the immutable public compiled npm archive, verified SHA-256, installed dependencies without lifecycle scripts and verified the materialized package. It did not receive private Core source, credentials or customer data. No paid hosting was purchased, and no existing installation or 58618 service was changed.

We did not accept Glama's suggested `0.4.1`, delete the old release or relabel npm to bypass version ordering. The old platform ID `0.4.0` remains distinct from the actual npm prerelease. Platform build/startup/discovery is not a semantic accuracy certification, and is not a new hosted business-case run. Complete local Windows/Linux, Docker and browser checks are described in [RC14.md](RC14.md).

[Public listing](https://glama.ai/mcp/servers/joinwell52-AI/BoundaryXP) · [Owner-only build details](https://glama.ai/mcp/servers/joinwell52-AI/BoundaryXP/admin/dockerfile/tests/01a27003-f22e-700c-b8e3-2ca3cddcb5a5) · [Published Linux archive](https://github.com/joinwell52-AI/BoundaryXP/releases/tag/mcp-v0.4.0-rc.14-linux.1).

## 简体中文

rc.14 已在 Glama 实际通过构建、原生启动和 27 工具／17 资源发现，B354 版本及安装包摘要一致。创建 `0.4.0-rc.14` 时，平台因既有 `0.4.0` 的版本排序拒绝，不能标成 Glama 已发布 rc.14。npm、GitHub 的新版编译包已经发布。保留旧发行，不虚增版本；不公开原始 Core 源码，不修改已有安装或 58618。
