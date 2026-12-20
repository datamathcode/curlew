# Curlew prior-art map

**Version:** 0.1 — initial scoping review, 2026-12-19  
**Status:** historical preliminary map; superseded for the novelty decision by the [expanded review](prior-art/SYSTEMATIC-REVIEW.md), [competitor matrix](prior-art/COMPETITOR-MATRIX.md), [search log](prior-art/SEARCH-LOG.md) and [blocked novelty gate](prior-art/NOVELTY-GATE.md). Retained as foundational context; not a patent search or novelty opinion.

## Review method

Targeted searches covered deductive verification languages, permission/effect systems, refinement and trace properties, proof-carrying code and authorization, certificate checking, incremental verification, specification quality, and LLM-assisted verified synthesis. The records below are selected primary papers, project documentation or originating institutions. Claims are limited to the documented capabilities, not an exhaustive comparison of newest versions. A subsequent systematic review should record database, query, date, inclusion/exclusion criteria, screening decisions and backward/forward citation tracking. Recheck evolving tools before experiments.

## A. Foundations and verification infrastructure

| Prior art | Established capability relevant to Curlew | Consequence for our claim |
|---|---|---|
| [Dafny reference manual][1] | Contracts, invariants, frames and termination specifications with automated verification. | Preconditions/postconditions, modifies clauses and solver-driven verification are not novel; baseline must include frames. |
| [F* documentation][2] | Dependent types, effectful programs, proofs, SMT-supported automation and compilation. | Evidence-bearing types and verified effectful programs have strong precedent. |
| [Why3 / WhyML][3] | Deductive verification language and platform targeting several provers; also used as IR by other tools. | Independent verification IR and multiple solver backends are established. |
| [Verus][4] | SMT-aided verification of Rust using specifications, proof code and linear ghost types. | Verified Rust integration and proof-aware ownership are established; interop is a later comparison, not a v0.1 claim. |
| [Viper][5] | Verification IR and tools with permission reasoning over state. | Separate verification layer and permissions are established; do not conflate frames with security-level noninterference. |
| [Lean external kernels][6] | Elaboration to a smaller core checked by a kernel, with independent kernel implementations. | Separating proof automation from proof checking is established. |
| [Lucassen & Gifford, polymorphic effect systems][7] | Types, effects and regions with an effect soundness property. | An explicit effect envelope alone is not a novel type-system contribution. |
| [Abadi & Lamport, refinement mappings][8] | Relation between lower- and higher-level behaviors under state/step mappings. | Behavioral containment is a refinement-style criterion, not a new mathematical notion. |
| [Clarkson & Schneider, Hyperproperties][9] | Properties of sets of traces, including information-flow policies beyond individual-trace properties. | Curlew Core models single-trace properties only. No general confidentiality or noninterference claim. |
| [Necula, Proof-Carrying Code][10] | An untrusted producer supplies evidence of adherence to a consumer's safety policy. | Producer-versus-checker trust separation is established; investigate AI-specific artifact and policy workflows instead. |
| [Bauer et al., proof-carrying authorization][11] | Access control via mechanically assembled and checked proofs. | Correctness evidence and permission checks have established intersections; no first-of-kind authorization claim. |
| [Miller, structure of authority][12] | Least-authority and object-capability design principles. | Deny ambient authority, but acknowledge capability security is prior art. |
| [Pnueli et al., translation validation][13] | Check each compiled translation against its input. | Later source-to-binary assurance needs semantic preservation or translation validation; digest alone does not prove it. |
| [Leino & Wüstholz, fine-grained caching][14] | Dependency-aware reuse of verifier results in Boogie/Dafny. | Incremental verification is established; conservative evidence invalidation is an engineering baseline. |
| [cvc5 Alethe][15] and [Carcara][16] | Certificate output in supported theories and independent checking/elaboration. | Evaluate proof interoperability and rule coverage rather than invent a checker gratuitously. |
| [SLSA build provenance][17] | Structured provenance of build artifacts in an attestation framework. | Content identity and provenance have existing standards; provenance alone is not semantic proof. |
| [CBMC][18] | Bounded model checking via loop unwinding and decision procedures. | Compare bounded checks only with equivalent bounds; acyclic v0.1 has no loop truncation. |

## B. Closest AI and specification research

| Work | Relevance | Implication |
|---|---|---|
| [Solar-Lezama, Program Sketching][19] | Counterexample-guided candidate synthesis. | Structured counterexamples and iterative repair build on extensive CEGIS prior art. |
| [Sun et al., Clover][20] | AI/formal-verification loop checking consistency among code, annotations and documentation; CloverBench evaluation. | Direct competitor for closed-loop AI code verification. Distinguish independent approval and trace-admission policy rather than claiming the verification loop itself. |
| [Loughridge et al., DafnyBench][21] | LLM generation of proof hints for more than 750 existing programs, including feedback retries. | Relevant evaluation baseline for proof repair; not the same task as full implementation synthesis. |
| [Mugnier et al., Laurel][22] | Verifier-guided LLM insertion of helper assertions in Dafny. | Direct repair-feedback baseline; match missing-proof tasks and budgets. |
| [Ma et al., SpecGen][23] | LLM-assisted formal specification generation. | Candidate specs may be generated; they must still be independently reviewed and approved. |
| [Goldweber et al., IronSpec][24] | Sanity checks, specification-testing proofs and mutation testing for formal specifications. | Specification adequacy is a known gap; incorporate these principles rather than treating satisfiability as adequate validation. |
| [Bursuc et al., vericoding benchmark][25] | Formal-spec-to-code synthesis tasks spanning Dafny, Verus/Rust and Lean. | Crucial stronger baseline for fixed-spec synthesis. Distinguish effects/policy and artifact attacks from synthesis-only score. |
| [Hamblin et al., SpecBench][26] | Benchmark for specification-level reasoning in software-engineering agents (preprint, May 2026). | Assess spec review separately from verification; benchmark status and scope require further validation. |

## C. Research gap and competing explanation

The candidate contribution is not a new logical connective or the fact that AI-generated code can be proved. Rather, investigate an integrated specification/implementation/admission protocol in which (i) the independently approved spec and observable behavior envelope are immutable to a candidate author, (ii) effect/functional obligations are checkable and bound to semantic identities, (iii) evidence classes cannot be mistaken for proofs, and (iv) a runtime rejects unauthorized or stale evidence even when functional obligations pass. The evaluation stresses adversarial spec changes, unexpected but functionally benign side effects, omission of required effects, inconsistent preconditions, forged claims and replay.

A plausible null result is that Dafny or another existing verifier plus an appropriately engineered wrapper, authorization service, trace library, and provenance tooling achieves equivalent security and comparable usability. That is a serious baseline, not a criticism to dismiss. Potential publishable results could instead concern workflow ergonomics, reduced overhead, formal integration or an empirically useful adversarial benchmark. A negative result must be reportable.

## D. Follow-up systematic review

Search PLDI, POPL, OOPSLA, ICFP, CAV, TACAS, FM, USENIX Security, S&P, OSDI, ICSE, FSE and arXiv for the intersection of: approved/frozen specification; proof-carrying authorization; trace/effect refinement; proof-carrying build provenance; untrusted AI synthesis; verification bypass/specification gaming; proof-repair feedback; certificate-carrying artifacts. Record date ranges without excluding older foundational work. Revisit especially current competing agent verification systems, Why3/Viper frontends, Alethe support and proof-gaming defenses. Use abstracts for screening and read full texts before claiming novelty. Include contrary findings in the claim register.

## References

[1]: https://dafny.org/dafny/DafnyRef/DafnyRef.html
[2]: https://fstar-lang.org/tutorial/book/intro.html
[3]: https://why3.org/
[4]: https://arxiv.org/abs/2303.05491
[5]: https://www.pm.inf.ethz.ch/research/viper.html
[6]: https://lean-lang.org/doc/reference/latest/External-Kernels/
[7]: https://research.ibm.com/publications/polymorphic-effect-systems
[8]: https://www.microsoft.com/en-us/research/publication/the-existence-of-refinement-mappings/
[9]: https://www.cs.cornell.edu/fbs/publications/Hyperproperties.JCS.pdf
[10]: https://www.cs.cmu.edu/~soonhok/talks/20090807.pdf
[11]: https://collaborate.princeton.edu/en/publications/access-control-on-the-web-using-proof-carrying-authorization/
[12]: https://www.cs.jhu.edu/seminars/2004/fall/october15/mark-miller/
[13]: https://weizmann.esploro.exlibrisgroup.com/esploro/outputs/conferenceProceeding/Translation-validation/993262143603596
[14]: https://www.microsoft.com/en-us/research/publication/fine-grained-caching-verification-results/
[15]: https://cvc5.github.io/docs-ci/docs-main/proofs/output_alethe.html
[16]: https://ufmg-smite.github.io/carcara/
[17]: https://github.com/slsa-framework/slsa/blob/main/spec/build-provenance.md
[18]: https://www.cprover.org/cbmc/
[19]: https://dspace.mit.edu/entities/publication/ba8c3c2f-ab29-4334-bcb1-abcb8da0f6a9
[20]: https://arxiv.org/abs/2310.17807
[21]: https://arxiv.org/abs/2406.08467
[22]: https://arxiv.org/abs/2405.16792
[23]: https://arxiv.org/abs/2401.08807
[24]: https://www.usenix.org/conference/osdi24/presentation/goldweber
[25]: https://arxiv.org/abs/2509.22908
[26]: https://arxiv.org/abs/2605.30314
