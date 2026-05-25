# VectorOWL architecture reference

Concise reference aligned with Vector Stream Systems’ public VectorOWL + MCP material (neuro-symbolic MBSE for aerospace, automotive, infrastructure).

## Problem frame (why hybrid)

- Pure symbolic MBSE (e.g., classical OWL/SysML-centric views) struggles with **high-dimensional, noisy** data: CFD meshes, FEA fields, telemetry streams—discretizing them loses structure.
- Pure data driven / digital-twin physics does not carry **OWL-level traceability** and global constraint vocabulary by default.
- Engineering value is in **closed loop**: formal graph + similarity + governed safety.

## Entity model

Each entity **e**:

`e = ⟨ uri, type, AxiomSet, v ∈ ℝ^d, attributes ⟩`

- **uri / type:** global identity and OWL typing.
- **AxiomSet:** assertions and axioms for constraint evaluation.
- **v:** embedding from multi-modal sources (geometry, simulation summaries, time series features).
- **attributes:** engineering key-values (mass, margins, environment, etc.).

## Hybrid inference

`Inference(e₁, e₂) = α · 𝟙(S₁ ⊢ S₂) + (1−α) · K(v₁, v₂)`

- **α:** tradeoff between logic and manifold similarity—domain-tunable or learnable.
- **K:** cosine or hyperbolic distance kernels for hierarchical or geometric structure.

Use **α** deliberately: low α favors retrieval and anomaly adjacency; high α favors specification compliance proofs.

## Vertical use cases (narrative patterns)

**Aerospace — design reuse**

- Query embedding manifold for **historically successful** configurations similar to new requirements.
- **Anchors** encode regulatory/structural/thermal limits; stage gates require anchor satisfaction.

**Automotive — proactive failure awareness**

- Stream fleet telemetry into the manifold; **ANN proximity** to known failure modes triggers **MCP alerts** early.
- Anchors encode hard operational limits regardless of statistical neighbor stories.

## neuro-symbolic MBSE alignment

VectorOWL aligns with the neuro-symbolic MBSE research framework (Hanke et al., Proceedings of the Design Society, 2025), which proposes retrieval-augmented generation over knowledge graphs for AI-augmented systems engineering:

- **Automatic graph construction:** LLMs parse unstructured engineering documents (requirements, functions, logical elements) and map them into the OWL/RDF graph as typed nodes and edges—reducing manual modeling effort.
- **Natural-language graph querying:** Users ask questions in plain English (e.g., "Which functions satisfy requirement R-042?") and the LLM translates intent into SPARQL or structured graph traversals, retrieving subgraphs with traceability.
- **Semantic layer as single source of truth:** The OWL ontology acts as a tool-independent schema, normalizing terminologies across Cameo, Enterprise Architect, and custom toolchains.
- **Subgraph visualization:** Query results return both textual summaries and navigable subgraph views, making multi-hop dependencies visible without specialized modeling expertise.

## Comparative positioning (feature-level)

| Dimension | Typical SysML v2 posture | Typical digital twin posture | VectorOWL + MCP |
|-----------|---------------------------|--------------------------------|-----------------|
| Reasoning mode | Symbolic/logical | Physics/simulation-centric | **Hybrid neuro-symbolic** |
| Data integration | Manual/API | Real-time streams | **Real-time manifold sync** + graph + unstructured ingestion |
| Query interface | Specialist editors / OCL | Dashboards / SQL | **Natural language + SPARQL + vector search** |
| Safety layer | Static constraints | Simulation validation | **Dynamic deterministic Anchors** |
| AI readiness | Low | Medium | **High** (native embeddings + graph DAG) |

Use this table as **sales engineering** scaffolding, not a substitute for customer-specific benchmarking.
