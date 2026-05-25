# Examples (assistant behavior)

## 1) Executive architecture summary

**User:** “Explain VectorOWL to our chief engineer in five bullets.”

**Response pattern:**

1. Problem: symbolic MBSE alone loses high-dimensional simulation and telemetry structure.
2. Entity model: each object has OWL axioms **and** a vector embedding for similarity and retrieval.
3. Hybrid inference balances logical proof vs. manifold similarity via **α**.
4. **Anchors** encode hard physical/regulatory constraints that similarity cannot override.
5. **MCP** connects CAD/CAE/telemetry tools through Context Servers and a global URI registry; **vectorowld** (roadmap) provides the Rust/HTTP runtime spine.

## 2) Integration risk review

**User:** “We ingest telemetry before embeddings refresh—what breaks?”

**Response pattern:**

- Identify **stale manifold** risk: symbolic graph may show healthy state while **v** is outdated.
- Recommend **versioning** or **monotonic ingest gates**: block hybrid recommendations until embedding catch-up **or** downgrade to symbolic-only mode with explicit UI/agent disclosure.
- Trigger **ContextUpdate** ordering in the **DAG** so consumers do not read new axioms against old vectors.

## 3) Safety-gated suggestion

**User:** “This wing variant is nearest neighbors to a winning past design—can we approve?”

**Response pattern:**

- Cite **nearest neighbor** evidence with **K** and embedding metadata.
- Run **Anchor** checks: structural/thermal/regulatory predicates.
- If Anchors **pass**, still distinguish **similarity** from **certification**—recommend verification tests and traceability updates, not automatic sign-off.

## 4) MCP server scoping workshop

**User:** “Which MCP resources should our Ansys-side server expose?”

**Response pattern:**

- **`ontology/*` hooks** only if FEM entities map cleanly to URIs (often via IdentityRegistry).
- **`embedding/*`** for condensed solution summaries or ROM features feeding **v**.
- **`anchors/*`** exports for physics constraints mirrored from solver checks.
- Document **latency** and **file volume**—use async **ContextUpdate** rather than synchronous giant mesh passes.
