---
name: crypto-protocol-implementation
description: Implement, optimize, reproduce, or review cryptographic protocol code against its specification. Use for circuit, transcript, state, sampler, and adapter fidelity and security obligations affected by code changes; not a full proof-validity audit.
---

# Cryptographic Protocol Implementation

Connect the governing specification to the code and the behavior being changed. Keep formal constructions, engineering variants, test fixtures and claimed guarantees distinguishable.

## Workflow

1. Identify the specification/version, target code and exposed interface. Map the relevant algorithms and message schedule to APIs, state, randomness, serialization, checks, outputs and aborts. Mark ideal resources, trusted fixtures and omitted phases.
2. For a correspondence review, report discrepancies. For implementation work, make scoped changes. For optimization, identify the target metric, observed or hypothesized bottleneck, replaced cost and added work before choosing a technique.
3. Identify the contract affected by the change. Byte equivalence, algebraic output equality, distributional equivalence and realization of the same ideal functionality are different obligations. Small edits to challenges, checks, parameters or scheduling can change the protocol.
4. Validate changed behavior with focused checks and the project's required checks; for reviews, report available evidence and gaps. Reuse a security argument only where its contract and hypotheses remain supported, without rewriting the theorem to fit the code.

For MPC, track party-local views and correlation ownership. For proof systems, track statement/witness separation, setup, transcript challenges and acceptance. Functional correctness, memory/runtime safety, specification conformance, cryptographic security, leakage and measured performance require distinct evidence.

## Review, repair, and revalidate

Scale review to the affected contract. A one-line edit can change when a party sees a challenge or releases an output. For substantial implementation or optimization work, use a separate reviewer when available. Supply the request, specification, code or diff, and the commands run with their results. The task owner arranges the review. A delegated reviewer returns findings directly. For routine changes or unavailable delegation, perform a focused self-review.

Before reporting a discrepancy, trace the path from the exposed interface through any relevant guards. Cite the governing requirement and code location, the condition that reaches it, and the observable consequence. Check whether a stated input precondition or the specified variant explains the behavior. Distinguish a static trace from an executed check and a missing security argument from a demonstrated defect. For a diff, compare the path with the base to identify introduced, newly exposed or pre-existing behavior. Qualify attribution if the base is unknown.

Lead with the findings of greatest consequence and group instances with the same cause. If the scoped review finds no discrepancy, say so. In a read-only review, describe any correction in the response. After an authorized repair, revisit the original case and affected callers or peers, including unchanged ones. Rerun the relevant checks and the project's required checks. Use one review-and-revision pass by default. Reopen a finding when new evidence or a relevant change affects it. Report any failing or unavailable check.

## References by task

- [Specification and distributions](references/specification-and-distributions.md): reproductions, variants, samplers, correlations and setup.
- [State and validation](references/state-and-validation.md): peer messages, secret lifetimes, arithmetic preconditions and tests.
- [Optimization strategy and execution](references/optimization-strategy-and-execution.md): bottlenecks and tradeoffs, with selective MPC and ZK routes.
- For MPC optimization, see the [worked examples](references/mpc-implementation-examples.md) on round scheduling, shared arithmetic and Boolean circuits, OT extension, preprocessing and oblivious access.
- [Security preservation and proof reuse](references/security-preservation.md): changed components, parameters or schedules and affected proof obligations.
- [Verification scope and trust](references/verification-scope-and-trust.md): formal evidence, verified code and verification-tool selection.

Load only the implicated references. Return the implemented/reviewed scope, source-to-code mapping, variant/setup qualifications, validation results and unresolved dependencies. For optimizations, state the preserved or changed contract and whether the claimed gain is measured or still hypothetical.
