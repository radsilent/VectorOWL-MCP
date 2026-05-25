---
name: vectorowl-neuro-symbolic-mbse
description: Applies VectorOWL neuro-symbolic MBSE—OWL plus embeddings, hybrid inference with tunable α, deterministic Anchors, Model Context Protocol (vectorowl-mcp) as coordination runtime, IdentityRegistry and ContextUpdate patterns, alignment with computational model characterization (INCOSE Model Characterization Pattern) in the ontology, neuro-symbolic MBSE (retrieval-augmented generation over knowledge graphs), natural-language graph querying, unstructured data ingestion, and vectorowld roadmap. Use when designing MBSE architectures, safety-critical constraints, OWL+RDF+SPARQL stacks, CAD/CAE/telemetry integration, similarity search over engineering artifacts, model trust metadata, or when the user mentions VectorOWL or Vector Stream Systems.
---

# VectorOWL (Neuro-Symbolic MBSE)

## Acronym disambiguation (say this once per thread)

| Abbreviation | Means | Role in VectorOWL |
|--------------|--------|-------------------|
| **Model Context Protocol** | AI/tool wire protocol (Anthropic-style MCP hosts) | **`vectorowl-mcp`** stdio server → **`vectorowld`** over HTTP |
| **Model Characterization Pattern** | INCOSE / MBSE Patterns WG community pattern: universal **wrapper/metadata** for computational models (trust, lifecycle, VVUQ, envelope) | Express as **OWL individuals/properties** + evidence links; **not** the same binary as `vectorowl-mcp` |

Vector Stream Systems ships **two complementary prose/integration layers** (same product story, **not** the same acronym):

1. **Model Context Protocol server (`vectorowl-mcp`)** — The **stdio** server any MCP-capable host loads: tools/resources that front **`vectorowld`** over **HTTP** (`VECTOROWL_API_URL`). Ontology queries, embedding search, consistency checks, ContextUpdate patterns—**this** is the executable integration surface.

2. **This file (`SKILL.md`)** — Optional **prose** for assistants that ingest folder-based skills. Use it so vocabulary stays aligned; **do not** treat it as a substitute for MCP tools. For requirements-heavy workflows, add separate MCP bridges (e.g. Reqvire CLI, Obsidian vault writers)—see [references/requirements-context-workflows.md](references/requirements-context-workflows.md).

Guide systems design, integration, and AI-assisted workflows using **VectorOWL**: OWL 2 semantics extended with vector embeddings, **hybrid inference** balanced by α, **Anchors** as non-negotiable constraints, and **Model Context Protocol** as the coordination layer against **`vectorowld`** (Rust, HTTP — implementation on the roadmap; MCP adapter ships with your release channel). When programs need **computational-model catalogs** and trust metadata, map characterization fields into the ontology and feed evidence via context servers—not parallel spreadsheets.

Register the server using **`mcp-config.example.json`**: merge the `mcpServers` block into Cursor’s **`~/.cursor/mcp.json`** or **`.cursor/mcp.json`** at the repository root, or Claude Desktop’s **`~/.config/Claude/claude_desktop_config.json`** (Linux). Keep **`vectorowl-mcp`** on `PATH` or pass the absolute path to your built binary; run **`vectorowld`** so `VECTOROWL_API_URL` matches. See **`vectorowl-mcp-skill/README.md`** (section *Register the MCP server*).

## Mental model

Every engineering entity is both **symbolic and geometric**:

- **Symbolic:** URI identity, OWL axioms (`AxiomSet`), constraint evaluation for consistency and traceability.
- **Vector:** embedding `v ∈ ℝ^d` from CAD, CFD/FEA artifacts, telemetry, KPIs—searched via ANN (HNSW).

**Hybrid inference** between entities e₁, e₂ combines logical entailment checks with kernel similarity `K` (cosine or hyperbolic for hierarchies):

`Inference(e₁, e₂) = α · 𝟙(S₁ ⊢ S₂) + (1−α) · K(v₁, v₂)` with **α ∈ [0, 1]** learnable or tuned per domain.

**Anchors** override probabilistic suggestions: scalar inequalities, relational mating constraints, functional physics constraints; evaluated with **SMT or rule engines**; severities Warning / Error / Critical with audit logs.

## Three pillars (architecture)

| Layer | Role |
|-------|------|
| **VectorOWL ontology** | OWL 2 + embeddings; symbolic + manifold; multi-modal ingestion |
| **Anchors** | Deterministic safety/correctness; gates downstream decisions |
| **Model Context Protocol runtime** | Context Servers per tool node; global URI registry; async **ContextUpdate** along dependency DAG; eventual consistency where appropriate |

## Four substrate layers (same roadmap stack)

1. **Ontology:** OWL/RDF triple store, **SPARQL**, formal reasoning over the graph.
2. **Vector:** ANN index, live ingestion from simulation and telemetry.
3. **Anchor:** continuous evaluation of **AnchorRegistry**; violations gate or annotate inference.
4. **Model Context Protocol:** event bus, **IdentityRegistry**, DAG—coordination plane across tools.

## neuro-symbolic MBSE capabilities

VectorOWL implements the neuro-symbolic MBSE research framework (Hanke et al., Proceedings of the Design Society, 2025) for AI-augmented systems engineering:

- **Unstructured data ingestion:** LLMs parse requirements documents, design specs, and engineering notes to auto-generate typed nodes (requirements, functions, logical elements) and edges in the OWL graph—reducing manual modeling overhead.
- **Natural-language graph queries:** Engineers ask plain-English questions (e.g., "Which functions satisfy the energy-efficiency requirement?") and the system translates intent into SPARQL or graph traversals, returning traceable subgraphs.
- **Retrieval-augmented generation (RAG):** The LLM context window is grounded by retrieving relevant graph neighborhoods and vector-similar artifacts before generating answers, ensuring factual accuracy and explainability.
- **Semantic layer as single source of truth:** The OWL ontology normalizes terminologies across Cameo, Enterprise Architect, and custom toolchains, acting as a tool-independent schema.
- **Subgraph visualization:** Query results expose multi-hop dependencies (requirements → functions → logical blocks) in navigable views, lowering the expertise barrier for non-modelers.

## vectorowld (roadmap highlights)

When discussing implementation, align with the public architecture story: **Rust**; **mmap** for large manifolds/axioms; atomic snapshot reads; **Tokio** channels; **HNSW** ANN; **HTTP** API so MCP Context Servers integrate through a stable interface.

## MCP server wiring (production-shaped)

Hosts load MCP servers from JSON config. The repo ships **`mcp-config.example.json`**: `command: "vectorowl-mcp"`, **stdio** transport, environment for **HTTP** back to **`vectorowld`**. When the user is building or running the stack, assume they will **build `vectorowl-mcp` + `vectorowld` from source** or install from their **internal/corporate artifact channel** until public registry publication.

## Model Context Protocol integration checklist

When advising tool integration or assistant workflows:

1. Assign each native tool ID a **stable global URI** via **IdentityRegistry**.
2. Publish **Context Servers** at tool boundaries (CAD, simulation, telemetry pipelines).
3. Propagate changes as **ContextUpdate** events respecting the **dependency DAG**.
4. Never bypass **Anchors** for safety-critical conclusions—surface violations explicitly.
5. Prefer **traceable** chains: symbolic justification + embedding neighborhood + anchor status.

## Task routing (read references on demand)

| Task | Reference |
|------|-----------|
| Layer stack, formulas, comparison vs SysML/twin | [references/architecture.md](references/architecture.md) |
| neuro-symbolic MBSE, NL querying, unstructured ingestion | [references/architecture.md](references/architecture.md) |
| Model Context Protocol patterns, registry, events, HTTP boundary | [references/mcp-runtime.md](references/mcp-runtime.md) |
| Anchor types, solver posture, hybrid gating | [references/anchors-and-hybrid-inference.md](references/anchors-and-hybrid-inference.md) |
| Requirements / models as shared context | [references/requirements-context-workflows.md](references/requirements-context-workflows.md) |
| Example assistant outputs | [examples.md](examples.md) |

## Deliverable patterns (for stakeholders)

- **Architecture brief:** problem (symbolic-only MBSE limits) → VectorOWL entity model → three pillars → substrate layers → Model Context Protocol + vectorowld boundary; optional **characterization** of computational models in OWL (industry pattern alignment).
- **Safety case fragment:** Anchor catalog (scalar/relational/functional), evaluation tool (SMT vs rules), severity and logging, explicit “no override” policy.
- **Integration plan:** per-tool Context Server, URI mapping, event topics, failure modes (partition, stale embeddings, anchor breach).
- **Research disclaimer:** VectorOWL is described as active research / decision-support where the user’s program requires it (see company site and white paper).

## External canonical sources

- Public overview and white paper: `https://vectorstreamsystemsllc.com/vectorowl.html` and linked PDF assets.
- Framework overview (site), including computational model characterization: `https://vectorstreamsystemsllc.com/vectorowl-framework.html#model-characterization`
- MBSE overview & install (Model Context Protocol + Cursor skill): `https://vectorstreamsystemsllc.com/mbse.html`
- Community background (patterns hub): `https://www.omgwiki.org/MBSE/doku.php?id=mbse:patterns`

Always distinguish **marketing / research positioning** from a customer’s verified certification basis—Anchors are the conceptual lever for hard constraints, not a substitute for their qualification process unless they explicitly map them.
