# MCP as VectorOWL coordination runtime

Model Context Protocol is the **interoperability and synchronization layer**: not a replacement for OWL or the vector index, but the **operating surface** connecting heterogeneous tools to one logical model.

## Components

- **Context Servers:** Deploy at **tool boundaries** (examples from public narrative: CATIA-class CAD, Ansys-class CAE, MATLAB-class analysis, telemetry buses). Each server exposes **capabilities** aligned with MCP (resources, tools, prompts) per your host implementation.
- **IdentityRegistry:** Maps **local tool identifiers** to **global VectorOWL URIs**. Non-negotiable for traceability—prevents forked identity when the same part exists in PLM vs. meshing prep.
- **ContextUpdate:** Asynchronous events when a model fragment, embedding, or axiom set changes. Propagation follows a **dependency DAG** so downstream consumers refresh in order.
- **Consensus / registry:** Narrative includes **eventually consistent** global registry—document **partitioning**, **rollback**, and **version vectors** when designing customer deployments.

## vectorowld boundary

Public roadmap: **`vectorowld`** in **Rust**, **HTTP** API for MCP-adjacent services, **mmap** for large state, ANN backends for vector tier. Position assistant advice as: **MCP clients** talk to **vectorowld** through the **HTTP REST** API.

## Suggested MCP resource / tool taxonomy (conceptual)

When customers implement a server, align naming with these conceptual buckets:

| Bucket | Purpose |
|--------|---------|
| `ontology/*` | OWL/RDF fragments, SPARQL query helpers |
| `embedding/*` | Neighbor search, batch ingest, index health |
| `anchors/*` | Register predicate, evaluate suite, export violation report |
| `graph/sync/*` | ContextUpdate feed, DAG subscription, IdentityRegistry CRUD |

Exact schemas ship with the **customer’s** vectorowld/MCP product bundle—not duplicated here.

## Failure modes to surface

- **Stale embedding:** Symbolic graph updated but manifold not refreshed—hybrid inference invalid.
- **Anchor breach:** Vector layer suggests action; Anchors forbid—must return **explicit** veto and log.
- **Split-brain URIs:** Registry conflict—halt merge until IdentityRegistry reconciled.
