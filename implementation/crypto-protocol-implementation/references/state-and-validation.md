# State, secrets and validation

## State and parsing

Derive the state machine from the protocol: allowed messages, order, session binding, one-use objects, accepted outputs and terminal rejection. Validate adversary-controlled lengths, canonical encodings, dimensions, padding, counters and bindings before unsafe allocation or unintended mutation.

If the protocol requires a one-use terminal attempt, consume or poison pending state even on rejection; do not leave a failed attempt reusable with modified input. Conversely, do not impose terminal consumption on an interface that explicitly permits retries. Withhold provisional output until the checks required for that recipient's output guarantee have succeeded.

For example, suppose one logical round consumes one preprocessing record and the transport permits retransmission of its cached message. The first send consumes record 7 and leaves the cursor at 8. Two sends in a log are consistent with that contract. Trace the retry caller. Resending cached bytes leaves the cursor at 8. Calling the round constructor again advances it to 9 and consumes a second record. The cursor transition distinguishes the two cases even when an endpoint test only checks the final output.

Document secret ownership through copies, moves, worker failures and early returns. Redact secrets from debug/log/serialization paths. If erasure is claimed or part of the corruption/measurement model, check all relevant owned allocations; wiping a destination does not prove the source was erased. Scope erasure claims to what is actually controlled, and do not imply constant-time or side-channel security from functional tests.

For arithmetic or representation optimizations, connect the caller's actual invariant to the callee's preconditions: canonical versus unreduced residues, limb/carry and intermediate integer ranges, alignment, aliasing, scratch ownership, and exceptional behavior. Check tails and fallback paths as well as the fast path. Preserving the final field value is insufficient if a wider intermediate overflows or the next operation requires a canonical input.

## Meaningful validation

Choose tests from the changed obligation rather than a fixed universal suite:

- Known-answer or independent-reference checks for honest behavior and the exact workload/variant.
- Reconstruction/authentication equations for every generated coordinate and role implicated by the change; checking only a downstream output may miss unused faulty resources.
- Malformed/tampered peer inputs, wrong bindings, rejected reuse and premature-output attempts for affected interfaces. Assert the intended rejection, not an arbitrary error.
- Relevant zero/empty/small instances, constants, repeated outputs, fan-out, padding, non-power-of-two tails, field widths or truncated values.
- Scalar/reference versus streaming/parallel/SIMD equivalence, including stripe boundaries, counters, scratch reuse and error paths. A small full-reference oracle is useful even when the production layout cannot materialize the full object.
- For prover/verifier code, valid and invalid statements/proofs and the relation's public-input/witness encoding; functional rejection tests alone do not establish soundness or zero knowledge.
- For circuit/gadget changes, adversarial witness assignments that violate the intended relation and the mapping of valid statements across representations. An honest witness generator satisfying a removed constraint does not show that the remaining constraints imply it.

Check selectors against live source and confirm tests executed. A changed wrapper must exercise the exact built binary even with custom target directories or profiles. A smoke result covers its selected configuration; broad test counts do not imply ignored performance or alternate-platform tests ran.

Run repository-required checks proportional to the change, preserving unrelated dirty work. Record environment limitations as such, separately from protocol/test failure. Avoid broad refactors or parameter changes merely to make an unrelated check pass.

The guidance on verifying candidate findings and checking for false positives on conforming code draws on the Claude Code team's account of its review process. [Anthropic, October 15, 2026](https://claude.dev/blog/solving-code-review-at-anthropic/)
