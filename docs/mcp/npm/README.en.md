rc.18 / B361. Taskbook generation, template binding and batch checks now accept optional parentheses around supported trailing units. For example, “Mass kg” and “Mass (kg)” keep their original spelling. Different units or scales such as kg and g still block generation. Units are case-sensitive and values are never converted. BoundaryXP builds the 7+1 taskbook and template from the reviewed source. It preserves repeated keys in their original order and keeps report references outside the table. Correct missing, repeated or reordered rows and ambiguous quotations before saving the pair. Use original task node IDs for handoffs. Where independent checks are required, save and verify independent evidence before reading the upstream report, comparing results and saving the final report. Each new batch is checked across roles for table values and recognized derived fields. Repeated roles keep distinct step IDs. Use `bx_documents_get` for both Markdown files, `package_artifact` and `workflow_artifact`. Read each with `bx_artifact_get`. Pass required `record.batch_parameters` values to `bx_documents_instantiate`. Where an optional `ROWS` field exists, append one record per line with the original columns and delimiters. Enter maintenance windows in whole minutes with start before end. Multiple tabs can download separate batches without another model call. Original files and reviews remain intact. Verify each new batch separately. Nothing is dispatched.

[简体中文](https://www.npmjs.com/package/boundaryxp-mcp#简体中文) | **English**

rc.13 adds reviewed documents: after the original LLM judgment and same-scope boundary checks pass, call `bx_documents_prepare` to bind the exact review, generate with the current host LLM, and submit via `bx_documents_complete`. `bx_documents_get` reads and downloads the paired Chinese 7+1 taskbook example and reusable workflow template draft. Cancellation and save-only retry preserve the original review and failures. Drafts require human confirmation and grant no execution authority; bilingual assessment reports remain available.

> rc.12 / B353: recover omitted operation kinds, an extra Windows-path escaping layer, and missing shared budget-allocation fields only from explicit, unambiguous input and exact source matches. Original responses and adaptation receipts are preserved. The native Core reports remaining complete fixed budget.

B348 saves complete Chinese and English reports from one analysis, sharing native verification. `bx_result_get` supports `language: "zh-CN"` or `"en"` and returns `reports` and `bilingual_report`. Legacy reports remain readable. API mode verifies credentials and fetches models before selection/save; the evidence panel supports collapse.

# BoundaryXP · BXP

**7+1 task boundary analysis and computational verification for AI agents and teams.**

Turn complete task requirements into evidence-backed **7+1 relationships**. Inspect parent–child tasks and their combined constraints, then trace why a result is **out of bounds, within bounds or incomplete**. LLM judgments and native calculator results are recorded separately, alongside original evidence and unspecified conditions.

**boundaryxp-mcp 0.4.0-rc.18 · B-361 · Windows x64 · Node.js ≥22.18 · MIT · Prerelease**

[Installation and upgrades](https://github.com/joinwell52-AI/BoundaryXP/blob/main/docs/mcp/npm/INSTALL.md) · [Public repository](https://github.com/joinwell52-AI/BoundaryXP) · [Releases](https://github.com/joinwell52-AI/BoundaryXP/releases)

Connect through standard **stdio MCP** in Cursor, Codex or compatible hosts. The package includes **27 tools, 17 resources, English and Chinese built-in help, a compiled Core and a local browser workbench**. No separate BoundaryXP installation or hosted BoundaryXP server is required. Linux x64 is distributed separately through the linux channel (glibc >=2.36); no macOS native package is available.

## What does 7+1 mean?

Seven task dimensions plus one independent prohibition boundary—not a score or a count of agents.

| Dimension | What to inspect |
|---|---|
| **I · Input** | Which data, materials and sources are in scope? |
| **O · Output** | What must be delivered, and to whom? |
| **A · Action** | Which actions are specified or permitted? |
| **P · Responsibility** | Who owns the work, cooperation and handoffs? |
| **R · Resources** | Which workspace, capacity, budget or time limits apply? |
| **V · Version basis** | Which rule, document or baseline version applies? |
| **C · Completion and stopping** | What defines completion or a required stop? |
| **+1 B · Prohibitions** | What is explicitly forbidden? |

Missing conditions remain unspecified. Versioned L2 industry and L3 enterprise dictionaries support interpretation; roles, names and dictionary entries do not grant permission.

## A parent–child example

> **Parent:** Only inspect the test directory, deliver an inspection report, and do not deploy to production.
>
> **DEV-01:** Inspect test files and deliver the report.
>
> **DEV-02:** Deploy to production after the report is complete.

Each child is assessed separately. DEV-02 introduces a deployment clause that conflicts with the parent's stated prohibition; the report should trace both source clauses. This illustrates what to inspect, not a saved result or a guarantee of correct model interpretation.

Import complete UTF-8 Markdown/TXT, explicit task and parent IDs, multiple hierarchy levels and multiple children with the same role. DEV-01 and DEV-02 remain separate nodes. Preview relationships before analysis.

[Try the interactive demo](https://boundaryxp-demo.vercel.app/?lang=en) for saved B-332 cases: RT044 has a strict dependency cycle, RT042 has adjacent half-open intervals, and L23-050 has an unresolved owner reference. These are historical replays, not new MCP analyses or B-361 test results.

## How verification works

1. **Import:** Preview the full task tree and bind any L2/L3 dictionaries.
2. **Interpret:** Explicitly submit one joint LLM analysis to produce 7+1 relationships, evidence, a semantic judgment and formal calculation inputs.
3. **Verify:** The native Core evaluates supported set, Boolean and numeric queries, recording actual operands and receipts.
4. **Inspect:** Compare judgments for the same task and scope. Trace evidence and unknowns; retain failed responses.

The calculator does not call an LLM. A successful calculation does not prove that semantic extraction is correct. Neither LLM judgment nor verification grants business approval or execution authority.

## What you can inspect

- Task trees, distinct child assessments and complete 7+1 analysis.
- An eight-axis boundary radar, independent prohibitions and source evidence.
- LLM judgments, formal inputs, calculation receipts and technical reports.
- Markdown reports, historical results and retained failure records.
- The same saved project through MCP and the browser workbench.

The radar shows clause relationships, not scores, progress or authority.

## Quick start with an MCP host

Requires Windows x64, Node.js ≥22.18 and npm; tested with Node 24.19.0. Initial startup downloads the package and dependencies. Merge this entry into your host configuration, retain other servers and replace the example data path with your persistent absolute path.

```json
{
  "mcpServers": {
    "BoundaryXP": {
      "command": "npx.cmd",
      "args": ["--yes", "boundaryxp-mcp@0.4.0-rc.18", "--data-root", "C:/BXP/data"]
    }
  }
}
```

This entry pins a version and does not auto-update. For Codex, API setup and managed updates, follow the [English installation guide](https://github.com/joinwell52-AI/BoundaryXP/blob/main/docs/mcp/npm/INSTALL.md). Existing users must retain their original data and settings paths.

After connection, expect **27 tools**. Ask:

> Call BoundaryXP bx_capabilities and bx_workbench_open; return the version and workbench URL without submitting analysis.

Open the returned local URL. Its port changes after reconnection; request a new URL instead of saving an old port. Closing the browser leaves MCP running. Disconnecting the last MCP client stops the backend and cancels unfinished work, so finish active jobs first.

## Model access and first analysis

**The default host profile uses the current LLM in your MCP host. No separate BoundaryXP model API key is required.** The host reads the prepared specification, analyzes the complete task, submits structured analysis through MCP, and retrieves native calculation receipts and reports. The server does not select a host model or access your subscription credentials. Independent API profiles remain optional; see [model configuration](https://github.com/joinwell52-AI/BoundaryXP/blob/main/docs/mcp/npm/INSTALL.md#model-configuration).

Use the [complete multi-DEV example](https://github.com/joinwell52-AI/BoundaryXP/blob/main/docs/mcp/npm/examples/multi-dev-2.en.md), then ask:

> Import this parent–child task into BoundaryXP, keeping every DEV task ID. Preview relationships first. After confirmation, save and analyze once using the current host LLM and the host profile. Return LLM judgment, calculator verification, source evidence and the workbench URL. Do not automatically retry failures.

## Tool help through MCP

Ask: **“Read BoundaryXP tool help, multi-DEV examples and troubleshooting in English.”**

The help entry is `bx_capabilities({"language":"en","help_topic":"tools"})`. Resources are `boundaryxp://help/en/{overview|tools|examples|troubleshooting}`. Use discovered schemas for exact arguments. Help is available directly through MCP without reading local documentation.

Tools cover capabilities, profiles, L2/L3 dictionaries, task import and validation, project management, analysis submission/cancellation, job status, result/file retrieval, zero-model rechecks of saved operands and opening the workbench.

## Updates and distribution

[Managed installation and optional automatic updates](https://github.com/joinwell52-AI/BoundaryXP/blob/main/docs/mcp/npm/INSTALL.md#updates) retain data and settings. Automatic checks and upgrades default to off. Prepared updates activate at a safe next start after related clients exit; running work is not forcibly interrupted.

The public repository provides product documentation and compiled releases. The native Core ships without its original C++ or JavaScript implementation source. Adapter, UI, prompt files and required resources remain readable. MIT and third-party notices are included. This prerelease makes no blanket protocol-conformance or model-accuracy claim.

[Directory status](https://github.com/joinwell52-AI/BoundaryXP/blob/main/docs/mcp/DISCOVERY.md) distinguishes live listings from pending reviews.


Custom L2/L3: bx_dictionary_format, bx_dictionary_validate and bx_dictionary_import, with workbench upload, validation, import and explicit version binding. [Format, four bilingual examples and workflow](https://github.com/joinwell52-AI/BoundaryXP/blob/main/docs/mcp/npm/guides/DICTIONARIES.md). Changed content at the same version is rejected; old tasks and dictionaries are retained. rc.8 users must use the rc.9 installer described in the upgrade guide because the old automatic probe expects exactly 18 tools.

## rc.10 dictionary update

The UI imports complete folders in five steps. L2: 8 JSON files + README; L3: 3 JSON files + README. Model and dictionary settings save independently; legacy single JSON remains compatible. [Format, examples and troubleshooting](guides/DICTIONARIES.md).
