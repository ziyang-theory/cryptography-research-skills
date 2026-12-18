---
name: crypto-implementation-evaluation-writing
description: Draft, revise, or review cryptography implementation and evaluation sections from code and experimental evidence. Use for supported performance claims, fair comparisons, and identifying missing evidence; not benchmark execution or raw analysis alone.
---

# Crypto Implementation Evaluation Writing

Make clear what was implemented, measured and inferred, and which conclusions the evidence supports. Build the section around its empirical argument rather than a mandatory sequence of headings.

Use established cryptographic terms: name the parties, protocol phases, subprotocols, primitives, or measured operations instead of generic “endpoints” or “layers.” Say whether a measured message is sent or broadcast rather than merely “published”; name PRF outputs, OT messages, and supplied correlations when those are the objects meant. Distinguish supplied correlations from complete retained state. Retain precise implementation terms, such as network endpoints, interfaces, or pipelining, and preserve source-defined usage.

## Workflow

1. Identify the evaluated construction/configuration and the evidence for each result. Fix workload, guarantees, included phases, prepared state/reuse, metric, aggregation and provenance. A compact working table is enough when useful; a local edit need not create planning documents.
2. Describe implementation scope and material deviations so readers know which algorithm produced the data. Distinguish original artifacts, reproductions, ports and transformed variants. Keep the implemented sampler and concrete parameter support separate from the formal theorem.
3. Present results before interpretation. Align comparisons on functionality, guarantees, workload, costs and resource budgets, and disclose differences that could affect the result. When utility varies, give the quality attained at the quoted cost. For a joint performance claim, take all metrics from the same configuration. Label separate optima by variant, including when one minimizes proving time and another minimizes verification time. Separate protocol comparisons on a common workload from whole-system comparisons on an application.
4. Connect observations to a supported explanation and qualified conclusion. Profiles can support an explanation; uncontrolled correlation does not isolate causality. Label untested explanations and proposed optimizations accordingly.
5. Recompute arithmetic and reconcile prose, tables, captions and legends. Keep exclusions, failures and evidence classes discoverable beside affected results.

A component benchmark, ideal-resource fixture or modeled cost is valid evidence for its stated scope, but is not an end-to-end measurement. Builds, tests and smoke runs establish only their tested coverage. Preserve unknowns instead of filling them by unstated extrapolation.

## Review, revise, and recheck

Before delivery, check both the empirical argument and its presentation. For a substantial section or rewrite, use a separate reviewer when available; supply the original request, author preferences, evidence, calculations, and draft or diff. A delegated reviewer returns findings without starting another review chain. For a local edit or unavailable delegation, perform a focused self-review without claiming independence.

Ask for exact unsupported claims or unclear passages, a reason, and minimal proposed corrections. Prefer direct claims, familiar prose, established terms, and clear sentence connections. Apply ASD-STE100-inspired clarity without dictionary restrictions; remove inflated, repetitive, or defensive framing while preserving evidence labels, uncertainty, and exclusions. No change is a valid finding.

Adjudicate suggestions and apply supported edits within scope. After prose edits, recheck affected numbers, causal claims, measurement conditions, and comparisons against the evidence. Use one review-and-revision pass by default; repeat for a concrete unresolved mismatch or new change. Finish with the supported text and specific missing evidence; the review does not authorize new experiments.

## References by task

- [Evaluation method](references/evaluation-method.md): result records, measurement semantics, evidence labels and final checks; read the relevant sections when these are uncertain.
- [Argument and experiments](references/argument-and-experiments.md): substantial sections, comparison design and evidence gaps.
- [Setup, phases and amortization](references/setup-phases-and-amortization.md): role topology, correlation consumption, proof-system setup and reuse.
- [Evidence sources](references/evidence-sources.md) covers historical MPC examples. [Privacy-enhancing technology evaluations](references/pets-evaluations.md) gives paper and figure references for privacy–utility comparisons, batching, dropout and deployment claims.

Match the deliverable: findings for a review, a scoped edit for revision, or a supported section for drafting. Preserve existing notation, wrapping and unrelated prose. Missing evidence calls for a narrower claim or a specific follow-up; run experiments or change code only when the user's task authorizes that work.
