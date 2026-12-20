# Curlew

**A verification-native programming language research project for AI-generated software.**

Curlew investigates whether a language designed for AI-assisted software construction can make intent, implementation, verification evidence, and authorization independently enforceable and auditable.

> Never require trust in the intelligence that produced a program when evidence can establish the properties of the program itself.

## Status

**Research gate G1 blocked (2026-12-19).** The expanded prior-art mapping found substantial overlap with existing AI-native verification languages and proof/effect/authorization systems. Novelty for the present thesis is not established. No compiler implementation or automatic pivot; see the decision gate below.

## Research foundation

- [Research charter](docs/RESEARCH_CHARTER.md) — hypotheses, non-goals and gates.
- [Prior-art map](docs/PRIOR-ART.md) — initial scoping review (historical foundation).
- [Expanded systematic prior-art mapping](docs/prior-art/SYSTEMATIC-REVIEW.md) — coverage, methods and limitations.
- [Competitor matrix](docs/prior-art/COMPETITOR-MATRIX.md) — close system and mechanism comparisons.
- [Novelty decision gate](docs/prior-art/NOVELTY-GATE.md) — stop/go criteria; current thesis blocked.
- [Search log](docs/prior-art/SEARCH-LOG.md) — query and source records.
- [Core 0.1 specification](docs/CORE-SPEC.md) — proposed syntax, semantics, effects and verification obligations.
- [Evidence and assurance protocol](docs/ASSURANCE-PROTOCOL.md) — independent proof, provenance, authorization and admission.
- [Evaluation protocol](docs/EVALUATION.md) — matched baselines, adversarial fixtures and reproducibility.

The initial drafts are retained for historical evaluation, not implemented features or proven results. G1 must be explicitly reopened before language design is frozen or implementation begins.

## Design direction

- **Independent specification:** express required behavior and permitted effects separately from implementation candidates.
- **Semantic containment:** investigate whether every modeled observable behavior of an implementation lies within its authorized behavior envelope, while required behavior is satisfied.
- **Evidence-aware typing:** distinguish machine-checked proofs, runtime checks, empirical tests, assumptions, predictions, unresolved claims, and counterexamples.
- **Independent verification:** treat AI-generated implementations and proof candidates as untrusted inputs. Verification must not be delegated to an AI's self-assessment.
- **Authorization and execution:** distinguish correctness against a specification from permission to execute. Do not silently accept unresolved mandatory obligations.
- **Incremental verification:** bind evidence to versioned artifacts and dependencies so affected evidence can be invalidated and rechecked after changes.

Formal guarantees will be limited to the properties, semantic model, assumptions, and trusted computing base actually established. Formal verification alone cannot establish that a specification faithfully captures human intent.

## Historical proposed architecture (not approved for implementation)

A dual-layer design: a specification and verification core independent of a native executable language, with soundly modeled foreign-language integration as a possible later research direction.

Initial research candidates include a Rust implementation, SMT-based proof-obligation discharge (e.g., Z3), independently checkable evidence where feasible, and a restricted reference interpreter before production code generation. These are provisional choices.

## Research roadmap (paused at step 1)

1. Establish the research charter and systematic prior-art review.
2. Define the core calculus, operational semantics, observation model, and threat model.
3. Specify types, effects, proof obligations, authority boundaries, and evidence provenance.
4. Implement a restricted parser, verifier, and interpreter.
5. Develop structured counterexample feedback and AI repair protocols.
6. Evaluate soundness, reproducibility, defect reduction, unauthorized effects, and repair cost against relevant verification-oriented baselines.

## License

Curlew uses the custom [MIT+NO License](LICENSE), version 1.0. It is an MIT-based source-available license with an exclusion for Anthropic and related parties defined in the license. It is not the standard MIT License and is not presented as an OSI-approved open-source license. The license file governs the permissions granted.

## Canonical repository

https://github.com/datamathcode/curlew
