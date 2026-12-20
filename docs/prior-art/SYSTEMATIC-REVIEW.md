# Curlew expanded prior-art review

**Review cut-off:** 2026-12-19  
**Status:** structured rapid systematic mapping and novelty triage; not exhaustive, not a patent search, no experiments.  
**Decision:** G1 on hold; do not build a compiler on the present novelty rationale.

## 1. Research question and conclusions

RQ1: What has already been built or proposed to verify machine-generated code against a separately approved specification, including mandatory and permitted effects, independently checkable proof evidence, and execution authorization?

RQ2: Does the proposed Curlew Core 0.1 or assurance protocol introduce a specific, defensible contribution beyond existing results, rather than merely arranging established techniques?

RQ3: If not, what evidence would justify a narrower research direction, or establish that a new language is unnecessary?

**Answer:** No demonstrated technical novelty is established for the existing combination. The foundational components are mature, and recent systems overlap the integration much more directly than the initial review indicated. LOOM is a particularly important counterexample to the suggested combination of effect floors, independently sourced trust, effect-specific authorization and pre-execution checking. ETAS, language-based agent control, CapProof, proof-carrying contracts, No Certificate, No Execution, Jacquard and related work independently occupy nearby design space. Rattle, Millipede, Thermite, Quodlang, Truss and Djinnlang already target AI-generated/agent-written formally checked software from distinct directions. The question is not whether each implements an identical language; research novelty does not require a byte-for-byte duplicate to be undermined.

The present acyclic integer/Boolean calculus gives a transparent experiment, not a new verification theory. It has no executable implementation, theorem mechanization, independently checked certificates, performance evidence or external security review. An exact combination not located in these searches is **not** proof of novelty.

## 2. Search protocol

This extends [the initial map](../PRIOR-ART.md). The unit of analysis is a technical claim/mechanism or a system, not a product name. Search broadly before narrowing; retain contrary evidence. No lower date limit (foundational material matters); upper cut-off 2026-12-19. English-accessible primary articles, preprints, official manuals and public project code/docs; secondary coverage and catalogue entries for discovery only. Include abandoned/experimental implementations and competing proposals, not only successful products. Treat preprints, author claims and independent replication separately. Include adjacent tool/runtime systems when they defeat the rationale for a language.

| Cluster | Concepts and search intent |
|---|---|
| C1 Formal verification | Deductive systems, dependent/refinement types, proof kernels, SMT, symbolic execution, translation validation, certified compilation, CEGIS. |
| C2 Observable behavior | Trace/history effects, state transitions, must/may, modality, lower/upper resources, invariants, effect handlers, capability security, protocol and temporal policies. |
| C3 Trust/evidence | Proof-carrying code/authorization, replay, proof-checking, evidence classes, revocation, fail-closed gates, independent verification and supply-chain attestation. |
| C4 AI-specific language landscape | AI-/agent-native languages, contract-first, proof-bearing languages, agent control and capability harnesses. Search names and direct project sources after generic discovery. |
| C5 Specification quality | Vacuity, underspecification, consistency, mutation, adversarial/spec gaming, requirement traceability and independent approval. |
| C6 AI verification evaluation | Fixed-spec synthesis, proof search, code/spec/proof triangle, automated repair, verified repository tasks, metrics and counterexamples. |
| C7 Evolution and authority | Semantic policy diff, relational/regression verification, contract refinement, revision-bound approval, stale evidence, migration and changes in effects. |

**Search routes:** ranked web search, arXiv full-text literature search, indexed institutional/publisher pages, domain-restricted queries (including ACM, IEEE, USENIX and DBLP), the agent-language catalogue and direct GitHub repository inspection. Broad keyword searches were followed by named-system searches and targeted primary-document reading. The exact queries and captured result records are archived in [SEARCH-LOG.md](SEARCH-LOG.md), [QUERY-RESULTS.tsv](QUERY-RESULTS.tsv), [SOURCE-INDEX.tsv](SOURCE-INDEX.tsv) and [CATALOGUE-SCREEN.md](CATALOGUE-SCREEN.md). These retain discovery noise and unresolved leads rather than laundering them into evidence.

### Screening rules

1. Include primary technical records directly describing verification, observable policies, evidence/authority, specification quality, AI-written programs, or mechanisms against which the proposed contribution must be compared.
2. Escalate named close competitors and foundational mechanism matches to targeted primary reading; examine relevant claims, assumptions and limitations rather than comparing language slogans. Link snapshots when accessible.
3. Treat survey/secondary sources, forks, mirrors, duplicate versions and generic listings as leads, not additional independent studies. Off-topic results (e.g. unrelated commercial certificates/contracts) are search noise. No fabricated exclusion counts: many retrieved results were not individually adjudicated.
4. Distinguish **P** = targeted paper/manuscript text or selected sections examined; **A** = abstract/metadata/search excerpt examined; **R** = primary project documentation read, not built; **F** = foundational record from the initial review. These levels are not rankings of quality. A paper or technical README is not independent proof a system works. Conflicting versions/claims: prefer pinned primary documentation and retain limitations.
5. Compare against the strongest relevant configurations. Absence from a source excerpt is “not established here,” not an assertion of absence from the system. For close candidates, inspect specification/design, threat model and tests/proofs before asserting exclusivity or choosing a matched baseline. Do not use unpublished/closed inaccessible records as affirmative evidence.

**Retrieval accounting:** 158 recorded queries (8 arXiv literature searches and 150 ranked web queries), 825 parsed result appearances, 644 distinct normalized source URLs. URLs are not deduplicated studies: publisher/preprint versions, mirrors and aliases can remain duplicated. Result counts reflect the captured ranked outputs, not database match totals. A separate catalogue extraction captured 74 headings (71 unique names; repeated featured entries removed). This is not a PRISMA-compliant exhaustive systematic literature review; a second reviewer, full database exports, complete deduplication, formal quality appraisal, and full forward/backward citation closure have **not** been completed. A finite search cannot assure that unpublished or newly released work is absent. This is already sufficient for a negative provisional development decision, not for a positive novelty claim.

## 3. Synthesis by research area

### Formal program verification and provenance of proofs

Dafny, WhyML/Why3, Verus, F*, Viper, Lean and proof-carrying code establish contracts, proof generation/checking, framed/permissioned effects and separation of untrusted producer from verifier. Curlew's straight-line/branching state transformer is representable in existing languages with ghost state and traces; each read/write/emission can be modeled as an event, and a theorem can bound the resulting sequence. Proof certificates and cache invalidation are separate established techniques. Independent proof replay in Curlew would be a valuable engineering requirement, not alone a research innovation. [Initial foundation sources](../PRIOR-ART.md).

### Positive and negative observable obligations

[Trace effects](https://www.ccs.neu.edu/home/dvanhorn/pubs/skalka-smith-vanhorn-jfp08.pdf) conservatively characterize event sequences; [history effects](https://pl.cs.jhu.edu/projects/security/papers/history-effects-and-verification.pdf) integrate history-dependent policies; [modal transition systems](https://vbn.aau.dk/ws/portalfiles/portal/16110003/CONCUR2007withappendix.pdf) distinguish possible and required behavior; [coverage types for resource-based policies](https://arxiv.org/abs/2502.14465) address coverage/required outcomes alongside resource policies; [trace properties from separation logic](https://arxiv.org/abs/1702.02972) relate program proofs and traces. The lower-count constraint in Core 0.1 is a specific instance of required trace behavior, not a new notion of effect. LOOM's explicit mandatory effects and ETAS's residual obligations make this overlap particularly concrete. Payload predicates, multiplicities, order and intermediate-state invariants are expressible in established relational/trace verification frameworks. Differences in expressibility, inference or decidability must be shown, not inferred from syntax.

### Approval, admission, trust and execution

Proof-carrying authorization, object capabilities, policy-enforcing monitoring, and in-toto/SLSA attestations supply long-established ingredients. Newer work is much closer: [Proof-Carrying Contracts](https://arxiv.org/abs/2610.28484), [CapProof](https://arxiv.org/abs/2612.28569), [No Certificate, No Execution](https://arxiv.org/abs/2605.24462), [FAVA](https://arxiv.org/abs/2607.27267), [Proof-Carrying Agent Actions](https://arxiv.org/abs/2606.04104), [AgentCap](https://arxiv.org/abs/2611.00729) and [ETAS](https://arxiv.org/abs/2607.17780) collectively treat evidence, policy context, current resource/authority state and action admission. Runtime action certification does not necessarily prove whole-program functional correctness, and a proof of code correctness does not establish effect authority. That distinction is not unoccupied territory. Distinguish abstract staged commits, authorization at-most-once and exactly-once real effects (the latter is not implied).

### Specification adequacy and AI verification

[IronSpec](https://www.usenix.org/conference/osdi24/presentation/goldweber), [VERINA](https://arxiv.org/abs/2505.23135), [VeriSpecGen](https://arxiv.org/abs/2604.10392), [Djinnlang](https://arxiv.org/abs/2609.23954), [Quodlang](https://github.com/quod-lang/quodlang/blob/2c19921bf98eba7270bd1ebcf1ed7ebd227218f3/README.md) and [SpecMut](https://arxiv.org/abs/2612.16085) make specification integrity, meaningful contracts and specification assessment central. Determinacy, satisfiability, tested coverage and proof validity each address different failure modes; none establishes human intent by itself. [Proof-Carrying Code Completions](https://www.cs.ucdavis.edu/~cdstanford/doc/2024/ASEW24b.pdf), [vericoding](https://arxiv.org/abs/2509.22908), [AxDafny](https://arxiv.org/abs/2606.32007), [SWE-Proof](https://arxiv.org/abs/2609.21190) and [AlphaProof Code](https://google-deepmind.github.io/code-verification/) demonstrate research on proposal/proof loops and verification at different levels. It is not sufficient to compare with unverified code or claim that machine-generated proofs alone are a breakthrough.

### Evolution and possible alternative

The idea of checking what an approved revision newly permits or ceases to require is attractive, but adjacent research is substantial: [Regression Verification (2005)](https://dblp.org/rec/conf/vstte/StrichmanG05.html), [relational verification survey](https://formal.kastel.kit.edu/biblio/researcher/ulbrich/pdf/BeckertUlbrich2018.pdf), [Conditional Equivalence](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/paper-69.pdf), [Difference Verification with Conditions](https://link.springer.com/chapter/10.1007/978-3-030-58768-0_8), [change contracts](https://ieeexplore.ieee.org/document/6976116/), [ACSLDiff contract comparison](https://uu.diva-portal.org/smash/get/diva2%3A2010654/FULLTEXT01.pdf), [PolicyLab](https://builder.aws.com/content/3Jarm21NXl0AsHVg7PpHDLVTsM8/policylab-prove-authorization-changes-before-production) (author-described AWS community project, not an independent validation) and [Partial Contracts Suffice](https://dblp.org/rec/journals/corr/abs-2607-10291.html) (metadata lead). Jacquard and SEMAPRAX already bind review/change to semantic identities and exact revisions. A general “semantic authorization diff” claim is therefore not established either. This is a possible experiment to falsify, not an approved pivot.

## 4. Consequence for Curlew

See the [competitor matrix](COMPETITOR-MATRIX.md) and [novelty gate](NOVELTY-GATE.md). The core and assurance drafts remain as a record of the original proposal; they are neither frozen nor endorsed as novel. Do not target feature parity with multiple active languages simply to retain a project name. A practical product might still be useful, but must be explicitly distinguished from a novel programming language research contribution and evaluated against existing tooling.

## 5. Assurance before any positive claim

- Close the exact primary-source investigation of LOOM, ETAS, Jacquard, Quodlang, CapProof, PC², Truss, Thermite and any closer newly surfaced project. Check supported syntax/semantics, actual trust assumptions, theorem statements, kernel/solver boundary, enforcement coverage, claimed vs unimplemented features and dates. Pin versions.
- For an altered, precisely formulated RQ, complete targeted backward citations (related work and referenced mechanisms), forward-citation/index checks, and venue/database coverage including ACM DL, IEEE Xplore, DBLP, arXiv, OpenAlex/Semantic Scholar and relevant proceedings: POPL, PLDI, OOPSLA, ICFP, CAV, TACAS, FM, S&P, USENIX Security, ICSE, FSE, ASE, OSDI; include recent workshops and dissertations. Record inaccessible items, query filters, exported counts, dedup decisions and exclusion reasons. Seek an independent programming-languages/formal-methods reviewer for blind red-team assessment.
- Re-search before writing artifacts or publishing; the December 17 CapProof preprint illustrates the velocity of this field.
- Demonstrate the minimum counterexample to existing approaches using existing systems and original fixtures; evaluate at matched property strength, TCB, authorization assumptions and budgets. No new parser/compiler until the gate is reopened.
- Legal freedom to operate/trademark/patent clearance is a distinct question, not inferred from this mapping. Respect each work's license, do not copy their implementations; citations are not relicensing. Curlew's custom LICENSE is unchanged.
