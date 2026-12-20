# Curlew research charter

**Version:** 0.1 — provisional, 2026-12-19  
**Status:** original proposal retained; G1 blocked pending novelty decision (2026-12-19); no novelty, soundness or performance result yet  
**Canonical repository:** datamathcode/curlew

The [expanded prior-art review](prior-art/SYSTEMATIC-REVIEW.md) supersedes the novelty assessment in the original charter; see [decision register and stop/go gate](prior-art/NOVELTY-GATE.md). The research question, hypotheses and implementation scope below are historical candidates, not permission to advance.

## 1. Problem and thesis

AI-assisted development increases the rate at which candidate programs can be created and changed. A candidate can pass tests and even meet a weak functional contract while exceeding intended authority, introducing effects, exploiting specification gaps, or depending on unverified assumptions. The objective is not to prove that an AI is trustworthy. It is to establish narrowly stated properties of the artifacts it produces.

**Research question:** Can a programming language and verification workflow jointly enforce a separately authorized specification, complete modeled effect constraints, checkable evidence tied to a specific candidate, and a fail-closed execution gate, improving the reliability and cost of AI code creation and repair over matched existing approaches?

A verification result is relative to semantics, a specification, premises, an observation model and a trusted computing base (TCB). Human intent itself is not established by a proof about a formal specification. The language must expose that gap rather than obscure it.

## 2. Design invariants

1. Specification independence: an implementation proposer may suggest a new specification but cannot silently replace or weaken the approved one.
2. Dual obligation: establish required results and bound modeled observable behavior, including permitted effect targets, values, counts and order where specified.
3. Explicit knowledge: no promotion of tests, assumptions, AI predictions or solver timeouts to independently checked proof evidence.
4. Independent authority: approval of an immutable specification, verification of code, and authorization of a particular execution are distinct decisions.
5. Reproducibility: version semantics, dependencies, tool configuration, assumptions and exact accepted artifact digests. Invalidation is conservative.
6. Fail closed: mandatory unresolved obligations, altered artifacts, unsupported constructs, identity mismatches and unauthorized effects deny certified execution.
7. Local and model-neutral: the verifier must work without an AI service; model output is an untrusted input and must not be part of the TCB.

These are research requirements, not guarantees of software currently available.

## 3. Research hypotheses and falsifiers

| ID | Hypothesis | Primary measure | Falsifier |
|---|---|---|---|
| H1 | Explicit closed effect policies and trace checks reduce acceptance of unauthorized-but-functionally-correct candidates. | Unauthorized acceptance / known violating candidates | No reduction against a capability/contract-matched baseline, or accepted counterexample despite a claimed guarantee. |
| H2 | Specification approval binding plus evidence dependency checks reduce undetected spec weakening and stale-proof reuse. | Adversarial bypass acceptance | No reduction against equally protected baseline; accepted stale or substituted authorization invalidates this mechanism. |
| H3 | Structured per-obligation diagnostics improve repair efficiency. | Verified solutions at fixed token/time budget; median repair attempts | No improvement over ordinary diagnostics at comparable success and cost. |
| H4 | Separating evidence classes improves policy enforcement under unknown, timeout, test-only and assumed premises. | Incorrect certification rate under injected failures | Misclassification as certified, or no benefit against a matched explicit-status baseline. |
| H5 | Integrated workflow reduces human review burden without increasing acceptance of incorrect candidates. | Per-task review time and blinded defect detection | No meaningful benefit, increased defect acceptance, or intolerable setup cost. |

H1/H2/H4 also have safety-oriented conformance requirements: an accepted violation within the modeled core is a correctness bug, not a tolerable statistical error. H3/H5 are empirical; no positive result is presumed.

## 4. Scope for the initial milestone

Curlew Core 0.1 is a closed, deterministic, first-order, acyclic language with immutable local variables; typed state cells; an explicit finite trace of reads, writes and staged emissions; mathematical integers and booleans; and QF_LIA verification conditions. The exact fragment and observation model are in [CORE-SPEC.md](CORE-SPEC.md). The [ASSURANCE-PROTOCOL.md](ASSURANCE-PROTOCOL.md) defines the trust and admission model.

Out of scope: arbitrary external-language verification, native compilation, unrestricted IO, real-time guarantees, ownership/heap aliasing, concurrency, cryptographic identity implementation, general termination proving, general information-flow and privacy claims, full specification inference, LLM fine-tuning, and production deployment. No claim of whole-program security follows from the core.

## 5. Comparative research

Start with [PRIOR-ART.md](PRIOR-ART.md). Use Dafny and its framed contracts as the first direct baseline; consider equivalent explicit abstract traces in Dafny, and Why3 or Verus as secondary baselines. The comparison must include a strongest reasonably matched configuration, not a straw-man language that lacks formal verification. Where an external framework implements the same policy with equal rigor, compare ergonomics, proof effort and repair cost, not logical expressiveness.

Separate:
- synthesis from fixed formal specs;
- verification and repair of existing candidates;
- detection of unauthorized behavior while functional results remain correct;
- detection of stale/substituted evidence and spec changes;
- independent specification-quality evaluation.

The fixed contract and reference oracle must be external to the candidate. Use undisclosed held-out task variants where possible and report overlap risk for public examples.

## 6. Development gates

| Gate | Required evidence |
|---|---|
| G0 research foundation | Draft charter, dated prior-art map and draft formal core; explicit open questions. |
| G1 semantic freeze (BLOCKED) | Owner-approved novelty reassessment satisfying the [decision gate](prior-art/NOVELTY-GATE.md); reviewed grammar, typing rules, semantics, policy definition; proof sketch expanded into a rigorous argument; adversarial fixtures frozen. |
| G2 reference interpreter | Typed AST, parser/type checker, deterministic abstract interpreter, documented arithmetic and trace behavior, executable fixtures; no real IO. |
| G3 proof obligations | Soundness argument linking symbolic execution to interpreter semantics; reproducible VCs; solver adapter and counterexample replay; unknown is blocked. |
| G4 evidence gate | Recomputed obligations, supported proof-certificate verification, canonical digest binding, approval/revocation tests, no ambient authority. |
| G5 comparative evaluation | Frozen protocol, pinned versions/models/prompts, matched baselines and ablations, raw results and uncertainty estimates. |
| G6 external release | Review limitations, TCB, security reporting, licensing and documentation. Do not assert production assurance until it is separately earned. |

The repository remains a research artifact. G0 documents are drafts for review; none of the implementation gates is claimed complete. No compiler or reference interpreter work until an explicit positive G1 decision.

## 7. Reproducibility and publication

Before experiments, publish task families, outcome taxonomy, budget and model selection; pin baseline flags, solver limits, seeds where supported and environment specifications. Record all attempts, failures, prompt/tool tokens, wall time and cost where available; exclude no failed trials without a stated protocol reason. Report per-family results, confidence intervals when warranted, and failure analysis. Release original fixtures under the repository license and respect third-party dataset licenses separately.

## 8. Decision log

- D001: Use independent spec and executable core as the research focus; avoid unrestricted language interop initially.
- D002: Start with a tractable acyclic fragment; prioritize semantic clarity over feature breadth.
- D003: Rust is the implementation candidate; Z3 may explore VCs while certificate-producing cvc5/Alethe and Carcara are evaluated separately. No solver, proof format or implementation backend is committed by this charter.
- D004: Treat provenance/authority as explicit verification context, not the truth of natural-language intent.
- D005: The license remains the repository's custom MIT+NO; no third-party material is relicensed by importing a citation or dataset reference.

- D006 (2026-12-19): Expanded prior-art review identifies direct overlaps in the original contribution; hold G1. No alternate thesis approved and no change to the license or core semantics.
