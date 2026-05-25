# Requirements and models as shared context

Version-controlled engineering programs often maintain **normative statements** (requirements, constraints), **architecture and behavior models**, and **verification evidence** in parallel. VectorOWL is meant to sit across those artifacts so identity, trace links, and tool-fed updates stay coherent.

| Concern | Typical program need | VectorOWL emphasis |
|---------|----------------------|-------------------|
| Source of truth | Traceable specs and decisions | Ontology + embeddings + **Anchors** + MCP **runtime** sync |
| AI / assistant use | Stable context for tools, not stale PDFs | **Native vectors** + hybrid inference + tool **Context Servers** |
| Change management | Impact and coverage when something moves | **ContextUpdate** DAG + **IdentityRegistry** + manifold refresh |

When a workspace keeps requirements or specs in Markdown, YAML, PLM, or another system:

1. Keep **normative statements** and **verification records** where your program owns them.
2. Map enduring elements to **VectorOWL URIs** for graph identity; use MCP to attach **verification evidence** and **simulation summaries** as attributes or linked individuals.
3. Treat **Anchors** as the **hard** representation of standards or safety limits that **must** trace to certification-relevant claims—not as informal notes.

Do **not** assume a particular vendor CLI or schema unless the workspace provides it; adapt naming and paths to the customer’s toolchain.

---

## MCP-first requirements tooling (better than prose-only “skills”)

**Problem:** Folder-based `SKILL.md` bundles teach *behavior* but cannot query the graph, run validation, or write artifacts. **Solution:** register **MCP servers** in the host; use markdown skills only as **operator manuals** if you want.

| Layer | What it is | Role |
|-------|------------|------|
| **MCP: `vectorowl-mcp`** | stdio server → `vectorowld` | Identity, hybrid inference, Anchors, SPARQL-shaped tools, ContextUpdate awareness |
| **MCP: requirements bridge** *(your implementation)* | e.g. thin wrapper over **Reqvire** CLI or your Markdown schema | `validate`, `collect`, `coverage`, `change-impact`, `model` — **executable** quality gates |
| **MCP: Obsidian bridge** *(your implementation)* | Vault I/O + chart generation | Publish **plots, Mermaid, dashboards** next to specs |
| **`SKILL.md` (optional)** | Static text | Vocabulary alignment only — **not** a replacement for the rows above |

Same **architecture story**, **different binaries**: protocol servers do work; prose files do not.

---

## Obsidian as the plot and review surface

Obsidian is a strong **human-facing layer** for requirements programs: local Markdown, Git-friendly, plugins for diagrams and data views. MCP should **generate or refresh** Obsidian artifacts; humans review there.

**Suggested vault layout** (adapt names to your program):

```text
vault/
  requirements/          # canonical Req-markdown or imported specs (source of truth if you choose)
  _generated/            # MCP-written only — plots, dashboards, trace summaries (gitignore or commit)
    coverage/
    impact/
    anchors/
  templates/
```

**What the Obsidian MCP bridge should expose (conceptual tools):**

- **`obsidian_write_note`** — Upsert a note under a path (requirements narrative, weekly status).
- **`obsidian_append_mermaid`** — Inject or replace fenced Mermaid for trace graphs, hierarchy, impact subgraphs.
- **`obsidian_write_chart_manifest`** — Write JSON/CSV + a small Markdown wrapper for **Dataview**, **Charts**, or **Obsidian Charts**-style plugins (or embed static **SVG/PNG** if you prefer no plugin lock-in).
- **`obsidian_sync_from_reqvire`** — Run `reqvire export` / JSON output and map elements to pages + wikilinks.

**Plots that matter for requirements quality:**

- Coverage: requirements vs verification vs implementation (stacked bars or sankey-style flows in Mermaid).
- Change impact: subgraph affected by a commit or baseline delta.
- Anchor status: pass/warn/critical counts over time (simple line or bar from exported metrics).

**Rule:** deterministic numbers come from **Reqvire / vectorowld / anchors**; Obsidian **displays** them. Avoid hand-editing `_generated/` except during bring-up.

---

## End-to-end workflow (concise)

1. Engineers edit normative Markdown (or PLM export) under version control.
2. **Requirements MCP** runs validation and coverage on demand or in CI; emits structured results.
3. **`vectorowl-mcp`** keeps ontology IDs, embeddings, and consistency checks aligned with the same elements where you map them.
4. **Obsidian MCP** refreshes dashboards and diagrams so stakeholders see **plots and trace views** without opening a terminal.
5. Optional **`SKILL.md`** only ensures assistants use the same vocabulary when explaining the above — it does **not** execute steps 2–4.

This split is what makes the stack usable as a **requirements tool** rather than a static prompt pack.
