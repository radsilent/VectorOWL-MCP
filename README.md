# VectorOWL + MCP — MCP-first; optional assistant prose

This package is the **Vector Stream Systems** distribution for **Model Context Protocol** integration—**not** the INCOSE **Model Characterization Pattern** (computational-model metadata). Treat **MCP servers as the product surface** for assistants and automation; markdown bundles are **documentation**, not a substitute transport. For how characterization fits the VectorOWL ontology, see the site framework section on computational models (`vectorowl-framework.html#model-characterization`).

1. **MCP server (`vectorowl-mcp`)** — A **stdio** MCP process (see `mcp-config.example.json`) in front of **`vectorowld`** over **HTTP**. This is what Anthropic-style hosts (Claude Desktop, Claude Code, enterprise gateways, Cursor) load as **tools and resources**. You build or install the binary from your **source tree or release channel**; this folder documents **wire format and host config**.

2. **Optional `SKILL.md`** — Human-readable guidance so any agent that loads folder-based skills stays aligned with VectorOWL vocabulary. **Does not replace** registering `vectorowl-mcp` in the host. Same stack, **different layer**: protocol vs prose.

**Troubleshooting:** `vectorowl-mcp` and `vectorowld` are **not** produced by the static website’s `npm run build`. Build or install them from the [VectorOWL](https://github.com/radsilent/VectorOWL) repository. Until then, MCP hosts will not start a working server.

Content tracks the public site and white paper ([VectorOWL overview](https://vectorstreamsystemsllc.com/vectorowl.html), [MBSE + install](https://vectorstreamsystemsllc.com/mbse.html)). Licensees get a consistent **MCP + assistant** story for customer programs.

## Register the MCP server (why “it doesn’t work”)

Pasting the JSON into random files or chat does **not** register anything. The host reads **one** MCP config file; the **runtime stack** must exist on disk and the **HTTP daemon** must be up.

**What “merge” means:** your config file has a single top-level `"mcpServers"` object with one key per server (`vectorowl-runtime`, `filesystem`, …). Adding VectorOWL means **inserting or updating only the `vectorowl-runtime` key**—never delete unrelated keys unless you intend to remove those integrations. Copy-paste **Python merge scripts** (preserve other servers) live on the [VectorOWL technical page — Try MCP](https://vectorstreamsystemsllc.com/vectorowl.html#try-mcp); the [MBSE install section](https://vectorstreamsystemsllc.com/mbse.html#install) lists the JSON and host file locations in order.

### 1. Put the JSON where the host looks

| Host | Where the `mcpServers` object lives |
|------|-------------------------------------|
| **Cursor** | `~/.cursor/mcp.json` (all projects) **or** `<repo-root>/.cursor/mcp.json` (this workspace ships the same block there). |
| **Claude Desktop (Linux)** | `~/.config/Claude/claude_desktop_config.json` — or **Settings → Developer → Edit Config** in the app. |

After editing, **fully quit and restart** the host so it reloads MCP.

### 2. Install the binaries

- `which vectorowl-mcp` must resolve, **or** set `"command"` to an **absolute** path (Cursor supports `${userHome}` / `${workspaceFolder}` in `command` and `args`; e.g. `"${userHome}/.cargo/bin/vectorowl-mcp"` after `cargo install`).
- **`vectorowld` must be running** before tool calls matter. Start it, then ensure `VECTOROWL_API_URL` (e.g. `127.0.0.1:50051`) matches the daemon’s listen address.

### 3. Cursor stdio shape

Cursor’s MCP docs expect **stdio** entries to include `"type": "stdio"` alongside `command` / `args` / `env`. The shipped `mcp-config.example.json` matches that.

### 4. Debug

In Cursor: **Output** panel → channel **MCP Logs** (connection errors, missing binary, or crashes). You can disable `vectorowl-runtime` under **Settings → Features → Model Context Protocol** until the binaries are installed.

## What this directory contains

- **`mcp-config.example.json`** — Drop-in host config: `command: "vectorowl-mcp"`, env for **HTTP** to `vectorowld`.
- **`SKILL.md`** — Cursor (or compatible) agent skill entry point.
- **`references/`** — Architecture, MCP runtime, Anchors, requirements-and-model workflows.
- **`examples.md`** — Example assistant responses for sales and integration reviews.

## Optional: installing `SKILL.md` for Cursor (or compatible hosts)

**MCP registration** uses `mcp-config.example.json` and does not require this step.

### Option A — Project-local (recommended for one repo)

Copy this directory into your project:

`.cursor/skills/vectorowl-neuro-symbolic-mbse/`

Ensure the folder contains `SKILL.md` at its root (this repo ships it at `vectorowl-mcp-skill/SKILL.md`; the folder name may be `vectorowl-neuro-symbolic-mbse` after copy).

### Option B — Install script (global or project)

From this repository root:

```bash
chmod +x scripts/install-vectorowl-skill.sh

# All workspaces (~/.cursor/skills/vectorowl-neuro-symbolic-mbse)
./scripts/install-vectorowl-skill.sh

# Only this repo (.cursor/skills/vectorowl-neuro-symbolic-mbse)
./scripts/install-vectorowl-skill.sh --project
```

Override the global skills root:

```bash
VECTOROWL_SKILL_HOME="$HOME/.cursor/skills" ./scripts/install-vectorowl-skill.sh
```

## MCP vs bundled `SKILL.md`

| Layer | Role |
|-------|------|
| **`vectorowl-mcp`** | MCP server binary: stdio MCP, tools/resources, talks to **`vectorowld`** via **`VECTOROWL_API_URL`**. Ship your build artifact; wire with `mcp-config.example.json` in Claude Desktop, Cursor, or any stdio MCP host. |
| **`SKILL.md`** | Optional behavioral guide for agents that read folder-based skills; **cannot** substitute queries, validation, or vault writes—those belong in MCP tools (including a separate **Reqvire** or **Obsidian** bridge server if you add them). |

Until **`vectorowl-mcp` / `vectorowld`** are installed from your build or release artifact, hosts can still load **`SKILL.md`** so assistants stay aligned with the architecture narrative—but **executable** requirements workflows need MCP bridges, not markdown alone.

## Commercial distribution

Copyright © Vector Stream Systems LLC. Redistribution or resale of this skill package is permitted only under your agreement with Vector Stream Systems. Technical content reflects the **VectorOWL + MCP** research narrative; customers remain responsible for certification, safety cases, and regulatory compliance in their domains.

## Versioning

Bump the version in this README when you materially change `SKILL.md` or references so licensees can track updates.
