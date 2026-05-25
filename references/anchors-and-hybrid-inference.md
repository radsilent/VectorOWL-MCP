# Anchors and hybrid inference

## Anchor concept

**Anchors** are **hard predicates** that **cannot** be overridden by statistical similarity or LLM-style suggestions. They are the **ground truth safety and correctness layer** for safety narratives (aerospace/automotive/infrastructure).

## Types (from public spec)

| Type | Example pattern |
|------|-----------------|
| **Scalar** | `f(x) ≤ θ` — e.g., temperature &lt; 150°C |
| **Relational** | Structural adjacency / mating — `x ∈ Neighbors(y)` |
| **Functional** | Physics closure — `y = g(x₁,…,xₙ)` e.g., derived quantity from Navier–Stokes or regulation-mandated computation |

## Evaluation

- **Expression evaluators** for deterministic constraint checking.
- **Severity:** Warning / Error / Critical with **evaluation logs** suitable for audit.

## Gating policy (for assistant behavior)

1. Run **Anchor evaluation** before promoting any design change or operational recommendation as “approved.”
2. If symbolic OWL reasoning **conflicts** with a high-similarity neighbor in embedding space, **report the conflict**—do not silently pick the neighbor.
3. Use **α** in hybrid inference to express *epistemic* weighting between proof and similarity—never as a bypass for Anchors.

## Hybrid reasoning workflow (checklist)

- [ ] Identify **AxiomSets** relevant to the change.
- [ ] Check **OWL-level** entailments or inconsistencies.
- [ ] Query **embedding neighborhood** with explicit **K** and distance reporting.
- [ ] Evaluate **AnchorRegistry** for all bound entities in scope.
- [ ] Summarize **which layer** drove the recommendation and **residual risks**.
