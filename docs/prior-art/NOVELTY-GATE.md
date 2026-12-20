# Novelty decision register and stop/go gate

**Date:** 2026-12-19 | **Status:** G1 BLOCKED — no compiler work authorized by this review.  
**Basis:** [systematic mapping](SYSTEMATIC-REVIEW.md), [competitor matrix](COMPETITOR-MATRIX.md), initial [charter](../RESEARCH_CHARTER.md).

This decision is about research investment, not a conclusion that Curlew cannot be a useful product. No exact equivalence theorem or comprehensive patent analysis has been performed. A useful integration is not automatically a novel language.

## Claim register

| Proposed claim | Closest counterevidence | Decision |
|---|---|---|
| N01 AI-purpose-built formally verified programming language | Rattle, Millipede, Thermite, Djinnlang, Quodlang, Muro, Truss, Vera and others | **Withdraw as novelty.** Domain and motivation crowded. |
| N02 Independent approved spec, implementation and proof | PCC, proof kernels, Djinnlang, Quodlang seals, LOOM role quorum, PC³ | **Withdraw.** This separation is precedent, not a distinguishing claim. |
| N03 Mandatory and permitted observable trace effects, precise counts/order/payloads | Trace/history effects, modal must/may specifications, coverage/resource policies, ETAS, LOOM; equivalent ghost traces/relational proofs | **Withdraw broad claim.** Specific new semantics/theorem would need demonstration. |
| N04 Proof/authorization distinct; reject unauthorized behavior, missing evidence, stale/replayed execution | Proof-carrying authorization, PC², CapProof, PCE, FAVA, AgentCap, Jacquard, LOOM | **Withdraw broad claim.** Compare action and whole-program models. |
| N05 Explicit evidence classes, independently checked proofs vs test/runtime/unknown | Proof carrying code, external proof kernels, gradual verification, Thermite assurance tiers, NOUS and Kōdo profiles | **Withdraw broad claim.** No empirically established improvement. |
| N06 Versioned artifacts, approval binding, proof dependency invalidation | in-toto/SLSA, Dafny/Boogie caching, PC²/CapProof, Quodlang seals, SEMAPRAX, Jacquard, LOOM | **Withdraw.** Existing mechanisms; exact protocol differences not yet evaluated. |
| N07 Structured feedback for AI repair/cost | CEGIS, DafnyBench, Laurel, AxDafny, vericoding, Vera, Vow | **Not shown.** An empirical comparison against matched baselines is necessary. |
| N08 A combination of N02–N06 itself establishes novelty | Integrated LOOM, ETAS, PC², Jacquard, Truss, Thermite, CapProof; existing-verifier-plus-gate null model | **Blocked.** No defensible distinction located. Matching all exact fields is not the criterion. |
| N09 Semantic diff of approved trace contracts and authority across versions | Contract refinement, behavioral subtyping, relational/regression verification, change contracts, semantic policy diff, SEMAPRAX, Jacquard | **Unestablished alternative only.** No claim or pivot approved. |
| N10 Novel adversarial benchmark including weakened spec, missing/extra effects, stale evidence | IronSpec, VERINA, VeriScale, VerifyThisBench, spec gaming/faithfulness literature, CapProof attack evaluation | **Unestablished.** Need corpus/task/oracle-level coverage comparison and distinct gap. |

The charter H1–H5 remain historical, testable proposals but are not validated. We should not spend G2–G4 implementation resources merely to discover whether N01–N08 are novel.

## Stop / go / pivot options

**A — Stop the planned original language research (recommended default):** leave drafts intact, keep this record, and invest elsewhere unless a new falsifiable question survives. No need to commit to a particular adjacent technology.

**B — Bounded kill-test before any implementation (only if owner chooses to reconsider):** use existing tools and paper-level models, not a new syntax, parser, compiler or runtime. Time-box and predeclare the comparison. Ask whether a single, precise assurance question cannot already be answered with a reasonably configured baseline, or whether a significant measured difference justifies a language rather than a library or protocol. Failure is an informative result.

**C — Practical project (owner decision):** pursue usable workflow integration regardless of novelty only if it serves real users at acceptable cost. Label it practical engineering; do not market it as a unique scientific breakthrough.

## Proposed kill-test (not run; design for an optional limited investigation)

Target the strongest counterexamples first, not every catalogue entry.

1. **Control:** encode Curlew Core's finite typed state and explicit event trace in existing Dafny/Why3 or Lean, using immutable approved spec and explicit verification obligations. Match exact integer semantics, allowed targets, values, lower/upper counts, ordering, intermediate states, and complete recomputation of obligations. An abstract gate can be modeled as a state machine and checked separately; do not overclaim a deployed secure gateway. Use fixtures C01–C20 from [evaluation](../EVALUATION.md) and a few original paired semantic/evidence attacks. No real effects. If it admits/denies the same modeled cases, this defeats the claim that a new language is logically required for the core.
2. **Nearest-system controls:** inspect pinned LOOM, ETAS, Jacquard, Quodlang, Thermite, PC² and CapProof, using their appropriate published modes and threat models. Where setup is feasible and license-compatible, run a small original fixture in each relevant tool; otherwise mark documentary comparison only. Do not count missing unrelated features as failures. LOOM/ETAS for positive/negative trace policy; Quodlang for spec seals; Thermite/Truss for evidence; PC²/CapProof for authorization. Rattle/Millipede for language-level verified artifact chain comparison. A baseline can be composed of mature tools.
3. **Optional sharper question:** for versions S0 and S1 of an independently approved specification, with a shared schema/domain and fixed finite trace model, determine whether the change admits an observation previously forbidden, forbids one previously allowed, or removes a previously mandatory obligation. Produce checkable witnesses where possible and a precise certificate/context invalidation decision; treat changes in precondition/domain, postcondition, payload/count/order independently; distinguish policy-envelope differences from actual feasible executions of an implementation. Ordinary relational/contract refinement and policy differencing already express much of this. For finite declared observation length and QF_LIA data, satisfiability of old/new predicates with opposite truth values is an obvious baseline, not an invention. Only pursue if a new theorem, unique threat-model property, or compelling measured gain over existing methods is identified.
4. **Evidence and stopping rules:** fix expected outcomes, supported modes, tool revisions, exact observables, TCB and boundaries before runs. Require reproducible primary evidence for each meaningful difference, include known-good controls, distinguish unsupported from false acceptance, and report no tests as executed until they are. If baselines provide the same property and comparable evidence at tolerable effort, stop the language hypothesis. If the only remaining difference is ergonomics, frame a new, measurable empirical question (review time, proof effort, repair cost) and compare before investing in a new language.
5. **Positive gate criteria (all required):**
   - A single explicit contribution and falsifier, with a clear scientific or user need.
   - Primary source comparison against all directly matched nearest systems and mature approaches; re-run scoped searches and citation tracking after freezing the question; independent review sought.
   - A minimally reproducible counterexample, proof/theorem gap, or preregistered matched empirical result showing a meaningful difference that survives a composition-of-existing-tools counterargument.
   - Explicit account of limits, assumptions, supported task coverage, practical cost, and alternative explanation; no claim based on search silence.
   - Owner makes an explicit proceed/pivot decision and updates the charter, spec and evaluation first. No implementation work until then.

**Current result:** none of the positive gate criteria have been satisfied for a replacement thesis. G1 remains blocked. No tool was built, run or independently proof-audited as part of this review. The project owner has not approved a pivot.
