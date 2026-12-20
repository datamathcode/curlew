# Curlew evidence and execution assurance protocol — 0.1 draft

This document defines a candidate admission protocol for [Core 0.1](CORE-SPEC.md). It is a formal workflow model and an interface specification, not an implemented authentication, cryptographic or sandboxing service.

## 1. Actors and trust boundaries

- Intent owner: defines and reviews the formal specification, approves a specific immutable revision and defines execution authority. This is the project's source of authority, not an inference by an AI.
- Proposer: human or AI agent submitting candidate source and optional proof hints/certificates. Untrusted, including every assertion and diagnostic it supplies. Can propose a new spec revision but cannot approve it.
- Verifier: trusted front end/type checker/VC generator, certificate-checking path and independent diagnostic generation. Solver outputs are untrusted candidates unless the experimental trusted-solver profile is explicitly selected.
- Admission controller: checks current policy, approved spec identity, evidence coverage, trusted checker identity, artifact bindings, caller authorization and state freshness.
- Reference interpreter: consumes only the approved Core AST with explicit state cells and staged effects. It has no network, filesystem, process or external service capabilities.

The TCB includes parsing/canonicalization, the type and effect checker, VC generation, certificate-validation semantics, digest and identity assumptions, authorization service, snapshot/transaction boundary and reference interpreter. Solver, proof hints, model, untrusted manifests and prose are outside the intended certified TCB. A malicious maintainer/compromised TCB can defeat the guarantees. Side channels, real effects and distributed execution are out of scope.

## 2. Evidence model: classes, not confidence levels

Every assertion is identified by a versioned, canonical proposition plus its context digest. Model the following as disjoint tagged records (conceptually parametrized by proposition P). Do not treat them as an ordinal confidence ladder.

| Class | Contents or source | Sufficient for mandatory static obligation? |
|---|---|---|
| Predicted(P) | AI/informal candidate claim and provenance | No |
| Tested(P) | Finite observations, inputs and expected outcomes | No |
| RuntimeChecked(P, invocation) | Concrete predicate evaluated in a particular invocation; snapshot/result binding | No, except specifically designated invocation-time checks |
| Assumed(P, authority) | Explicit accepted premise scoped to a different profile or revision | No for Core certified profile |
| SolverValidated(P, context) | UNSAT from configured solver without independent certificate replay | No; experimental profile only |
| Proven(P, context, certificate) | Independently accepted certificate for the exact recomputed formula under certified checker rules | Yes, if context matches and claim is active |
| Unknown(P, reason) | Timeout, missing proof, unsupported construct, undetermined result | No |
| Refuted(P, counterexample) | Replayed witness showing the particular claim false in context | No |
| Invalid(P, reason) | Malformed, stale, mismatched evidence or tool disagreement | No |

No implicit conversion from one class to Proven. The transition to Proven requires an independently checked certificate which refutes the existential counterexample formula. Tests cannot stand in for universal obligations. Runtime checks answer a concrete invocation question; they do not prove all executions. Evidence about a formula does not establish its relevance to the user’s intended task.

Claim provenance must record proof dependencies and semantic context; it is not sufficient to stamp a file or ask a model to confirm a result. Core 0.1 has no arbitrary candidate-supplied axioms, admits, assumes, unchecked proof rules, unsafe blocks or arbitrary verifier plugins. The universally quantified contract premise Pre ∧ Inv is the scoped domain predicate, not an unproven fact about the actual state: admission evaluates it for each concrete invocation. Trusted mathematical semantics and TCB assumptions remain explicit.

## 3. Specification admission

Spec preparation: validate schema/types and policy well-formedness; obtain a concrete typed witness for Pre ∧ Inv and replay with exact evaluation; display required result/effects and allowed envelope to the owner. Suggest independent examples, boundary conditions and mutation checks; a satisfying domain witness is not a sufficiency proof.

Define SpecID = H(domain-tag, semantics_version, canonical_spec_bytes), where H is a collision-resistant digest of unambiguous encoded fields. Approval is a record binding SpecID, owner identity, approval-policy revision, scope, expiry/revocation information. The identity and authentication implementation is unspecified in 0.1. Treat approval as an authenticated relation supplied by a separately trusted authority in the abstract model. Tests must not assert that an untrusted JSON field is authorization. A changed spec creates a new ID and needs independent approval. A spec is not adopted just because a proposal's implementation passes verification under it.

Each invocation must target the current allowed approved revision, not any historical approval. If a policy deliberately permits multiple versions, each must be listed explicitly. Revocation blocks new admissions; already committed invocations are not retroactively undone. During an invocation, authority/state freshness must be serialized with abstract commit, or the staged result is rejected.

## 4. Verification identity and manifest

Separate exact source identity (hash bytes) from normalized AST identity. Comments/formatting may change source bytes without changing canonical AST; until an explicit, sound canonical equivalence rule is implemented, require exact source hash as well. No cross-version proof reuse.

Proposed record fields, not yet wire syntax:

~~~text
Manifest {
  manifest_schema_version,
  semantics_version,
  spec_digest,
  source_digest,
  typed_ast_digest,
  schema_digest,
  policy_digest,
  vc_generator_id, vc_generator_config_digest,
  checker_id, checker_rule_profile_digest,
  runtime_id, runtime_config_digest,
  dependencies: [(kind, digest)],
  approval_reference,
  obligation_set_digest,
  obligations: [{
    obligation_id, kind, normalized_formula_digest,
    source_span, evidence_class, proof_digest?, dependency_digests,
    diagnostic?
  }],
  domain_witness_digest
}
~~~

Encoding and hashing must use versioned, canonical, type-tagged bytes with length-delimited fields, unique keys, exact signed integer encoding, and stable set ordering; do not hash ambiguous string concatenations. H and encoding are G1 choices (SHA-256 and a well-specified canonical encoding are candidates). Obligation IDs must uniquely identify normalized formulas and their context, path and origin; source spans are diagnostic, not proof semantics. Recompute policy/spec/AST hashes, domain witness, and obligation set from trusted inputs. Reject duplicate, missing, extra or conflicting obligation IDs, malformed records, mismatched references, certificates outside the permitted proof rule subset, and cached results based only on an untrusted claimed status. Verify all certificate bytes with the configured checker; verify exact formula translation and deterministic obligation coverage.

This manifest is a descriptive proposal; an unsigned manifest cannot authenticate a person or a tool. Runtime admission relies on independently checking evidence or a separately trusted authenticated verifier record, and on authority checks, not a self-attestation.

### Proof backends

Exploratory profile: use an SMT solver (initial candidate Z3) to diagnose QF_LIA obligations, replay SAT witnesses, and record UNSAT as SolverValidated. This may support debugging and experiments but never certified admission. Certified profile: investigate cvc5's Alethe output with independent Carcara checking, or a small verified/checkable arithmetic proof calculus. Pin versions, validate exact formula/rule coverage, reject unsupported or trusted placeholder rules, and establish semantics of preprocessing and proof reconstruction. If all mandatory obligations cannot be independently checked, the certified profile stays unavailable. See the prior-art map.

## 5. State machine and execution

Candidate lifecycle, with explicit blocking states:

~~~text
Proposed -> WellTyped -> ObligationsGenerated -> EvidenceChecked
         -> CertifiedArtifact (conditional on full Proven coverage)
         -> EligibleInvocation (fresh caller authorization + inputs + state)
         -> Staged (reference interpreter)
         -> Committed (atomic model transition)

Any malformed input, rejected claim, unchecked mandatory obligation,
expired/revoked decision, unsupported feature or mismatch -> Blocked.
~~~

Eligibility uses:
- the canonical typed AST for the exact verified implementation (no reparsing a different file);
- current SpecID approval for the execution environment and a valid invocation-specific authorization binding caller, operation, argument encoding, state snapshot/version, policy, nonce/use scope and expiry as appropriate;
- the complete mandatory obligation set and proof-checked evidence (or trusted authenticated record) from the certified profile, with exact context match;
- a fresh snapshot s0 and concretely evaluated Pre(a,s0) and Inv(a,s0).

An artifact certificate alone authorizes nothing. An approval alone proves nothing. Input-state validity is checked before the abstract execution. In the 0.1 interpreter, Run produces a staged result/store/trace; re-evaluate the postcondition, all intermediate invariants and AcceptPolicy over the staged observation for defense in depth. This is not a substitute for proof. Verify state version and authorization/revocation are still fresh within a trusted atomic commit model; if another invocation modified the snapshot or authority changed before commit, reject without committing staged state/emissions. Single-use authorization must be consumed in that same abstract atomic step when applicable. On evaluation limit, arithmetic mismatch, or unexpected event, discard staged results and flag failure. Do not invoke real effects.

The model commits state and event list together as an abstract value. It does not specify distributed transactionality or real receipt transmission. Real effect adapters must have separate soundness and authority designs.

## 6. Conservative invalidation

Initially re-verify on any change to spec, source, typed AST, semantics, VC generator, proof checker/rules, dependencies, runtime, or approval policy as relevant to the binding. In 0.1 full recomputation is the safe baseline. Future dependency-graph reuse must specify which properties depend on which digest and show it preserves validity and coverage. Approval changes invalidate admission even if a mathematical proof remains valid. A new input or state snapshot requires fresh invocation checks; a universally valid proof need not be re-proved if its static bindings are unchanged. A proof may be logically sound but stale relative to present artifact identity.

## 7. Adversarial test requirements

Reject:
- mutated candidate that carries the old manifest or proof;
- unchanged implementation and weakened/contradictory specification substituted without approval;
- certificate for another formula, altered theory or unauthorized checker configuration;
- fake Proven tag, duplicate/omitted VCs, unknown/timeout, unsupported proof rule;
- valid artifact with no caller authorization or failing domain check;
- stale/replayed one-use approval, changed state, revoked spec/authority before commit;
- hidden read/write/emit in otherwise functionally valid code or missing mandatory emission;
- candidate attempting untrusted assume/admit/import/ambient IO syntax or unmodeled behavior.

For each, identify the first denial stage. Tests must distinguish a valid proof of the wrong specification from a false proof, and a correct program lacking permission from an incorrect program. None of these checks has been implemented as of this draft.

## 8. Acceptance conditions for G1/G4

G1: review the core soundness theorem and proof context, specify encoding and authority model, review adversarial cases and freeze supported rule/feature list. G4: implement independently checked proof acceptance with complete obligation enumeration and fail-closed tests, including negative proofs, replay, drift, precondition failures and simulated revocation races. No production assurance claim until implementation, threat model, verification and authorization reviews are complete.
