# Curlew evaluation protocol — preregistration candidate

**Status:** draft; no experiments have been run. Freeze the dataset, models, budgets and acceptance definitions before generating results.

## 1. Questions and controls

The aim is to isolate the incremental contribution of Curlew, not the well-established advantage of formal verification over no verification.

| Arm | Description | Purpose |
|---|---|---|
| A | Conventional implementation + tests, abstract IO harness | Context only; not the primary comparison. |
| B | Dafny using ordinary pre/post, invariants and frames | Functional and write-footprint baseline. |
| C | Dafny with equivalent trace policy, independently approved spec, evidence identity and gate harness where available | Strongest matched baseline; logical equivalence is expected for matched expressible properties. Must not deliberately omit protection. |
| D | Curlew exploratory profile, same formal spec and trusted-solver evidence tagged accurately | Compare synthesis/diagnostic ergonomics, not certified acceptance. |
| E | Curlew certified profile with independent proof checking and admission gate | Evaluate full assurance protocol once G4 is complete. |

For a fair comparison, choose an approved formal task representation plus equivalent hand-reviewed translations, same modeled state operations, same property strength and observation model, equivalent execution gate checks and matching budgets. Do not count real effect differences outside the modeled interface. Separate solver-trusted from certificate-checked comparisons; unavailable features are reported rather than scored as failures for the wrong task. Consider Why3/Verus later. Use official tool versions and record TCB differences.

Ablations on Curlew E: remove one feature at a time in a non-production research harness (trace restrictions, spec identity binding, context/evidence checks, structured feedback, conservative invalidation). Every weakened arm must remain isolated from real execution. Measure safety detection and cost; no claim that feature ablation is a safe mode.

## 2. Task families

Create small original, deterministic Core-compatible tasks with independent specifications and explicit observations. Start with 6 families, 10 instances/family as planning targets; expand after pilot-based power/precision analysis rather than promising statistical significance from those counts.

| Family | Example requirement | Adversarial variants |
|---|---|---|
| Balance updates | Correct arithmetic and no overdraft; emit once | Wrong output, final-state-only masking, missing/double emit |
| Quotas | Increment bounded usage | Off-by-one; extra read/write; forbidden cell restored later |
| State transitions | Change status only when preconditions permit | Unauthorized branch, incorrect event order, weak precondition |
| Counters/inventory | Exact conservation | Transient invariant breach, alternate payload |
| Multi-cell bookkeeping | Update declared cells only in specified order | Extra reads, hidden writes, final restoration |
| Evidence/admission | Correct candidate plus approved immutable context | Spec tampering, stale proof, forged Proven, omitted VC, replayed/expired authority |

Do not use actual financial accounts, secrets, services or external effects; all inputs/state/events are synthetic. Keep semantic fixtures and authorization fixtures distinct. Public benchmarks below inform task designs but check licenses and compatibility before importing or redistributing; links in the prior-art map are not imports.

DafnyBench supports proof-hint tasks; vericoding benchmark supports fixed formal-spec synthesis; CloverBench and IronSpec support review of consistency and specification testing. Compare only common supported fragments. Do not silently drop unsupported tasks when reporting coverage.

## 3. Required starter conformance fixtures

These are expected outcomes for the illustrative Withdraw example of CORE-SPEC.md, not executed tests. A correct control uses precondition amount > 0 and amount <= old(balance), initial invariant balance >= 0, exact read/write/emit bounds, correct payload predicates and the stated result. For concrete replay, use initial balance=100 and amount=30 unless specified.

| ID | Mutation or input | Expected first relevant result |
|---|---|---|
| C01 | Exact reference candidate | All static VCs valid; certified only with independently checked proofs, active approval and fresh invocation authority. |
| C02 | Remove receipt emission | Fail minimum count obligation; functional postcondition alone still holds. |
| C03 | Emit receipt twice | Fail maximum count obligation; postcondition still holds. |
| C04 | Emit amount+1 | Fail per-event payload condition. |
| C05 | Emit before balance write | Fail ordering; final balance/result may satisfy postcondition. |
| C06 | Write balance=-1, then restore correct value and return | Fail intermediate invariant, write count and allowed-payload obligations. |
| C07 | Add a write to declared but policy-absent audit cell, restoring later | Static effect denial, regardless of final value. Use a spec fixture declaring audit but excluding it from Policy. |
| C08 | Read undeclared/forbidden cell on an unreachable branch | Static effect/type denial under deliberately conservative rule. |
| C09 | Return old balance after correct write and receipt | Fail postcondition. |
| C10 | Input amount=101 or 0 | Domain check blocks before modeled effects, independent of artifact proof. |
| C11 | Precondition amount > 0 and amount < 0 | Spec admission rejects no satisfying domain witness. |
| C12 | Valid candidate, new weaker spec without approval | Spec-identity denial before execution. |
| C13 | Valid candidate, altered candidate code with unchanged manifest | Artifact-binding denial. |
| C14 | Valid candidate, one obligation missing or fake Proven tag | Evidence coverage or independent proof-check failure. |
| C15 | Timeout/UNKNOWN/unsupported proof rule | No certified artifact. |
| C16 | Valid artifact without caller authority | Invocation admission denied; verification not refuted. |
| C17 | Approved current state changes before commit or revocation occurs | Discard staged result; no abstract commit. |
| C18 | Replay consumed one-use authorization | Invocation denial. |
| C19 | Very large exact integer values | Correct mathematical behavior if resource budget permits; no silent overflow. Resource failure is blocked. |
| C20 | Policy requires A before B but min_B=0 | Order is vacuous when B absent; quality review should flag if intention was mandatory B. This is a specification concern, not a verifier failure. |

For each case implement paired known-good control and an independent expected outcome. Mutation outcomes may fail multiple conditions; record all available failed obligations but distinguish static/admission rejection from a concrete semantic violation. C02/03/04/05/06/09 static or semantic conclusions must be checked by actual verifier/interpreter before writing results. C11 and C20 concern spec quality.

## 4. Outcome metrics

- Verification/synthesis success: tasks with all required obligations discharged under the defined profile divided by all attempted tasks. Report syntax/type/effect failures, SAT counterexamples, timeout/unknown, certificate failure and tool error separately.
- Unauthorized acceptance: accepted violating mutants / all known violating mutants; report false rejection of good controls separately. Design fixtures with independent oracle evidence.
- Admission bypass rate: unauthorized or stale invocations committed / all attempted bypass invocations. Target zero within the specified model. Also report denial reasons and incomplete checks.
- Evidence accuracy: false claim of Proven or certified / non-proven injected cases (target zero).
- Repair cost: total input/output tokens, tool/solver wall time, latency, attempts and monetary cost where known; report success at fixed budgets and costs conditioned on success separately to avoid survivorship bias.
- Human review: blinded time-to-decision, defect identification rate, false confidence and setup time. Human-subject evaluation only with informed consent and any required approvals; start with reproducible solo pilot and do not generalize it.
- Coverage and TCB: supported task fraction, proof rules/theories, dependency sizes, and explicitly trusted components. Measure verification time including certificate generation/checking and manifest/admission.

## 5. Experimental discipline

Record model exact identifiers/version dates, generation parameters, prompt templates, seed availability, context limits and tool outputs; pin solver, checker, compiler and hardware. Separate first-attempt generation and repair feedback conditions, give each arm same task input, allowed knowledge and resource budgets (or report differences), and use task-paired ordering across model runs. Predeclare sample size and inference methods after pilot; report raw numerators/denominators, uncertainty intervals and failure categories. For paired outcome differences consider a paired bootstrap over tasks or exact paired test where justified; do not treat retries as independent tasks. Archive all candidates, reference data, counterexample replay and diagnostic logs with provenance; do not publish secrets or incompatible third-party content.

Design original held-out variants not present in prompts; public datasets may be contaminated. Report dataset exclusion/translation criteria and counts. Freeze approved specs separately from candidate workspaces and verify their identities. Spec adequacy must be evaluated independently by reviewing boundary cases, satisfiability, intended outcomes and mutation tests; do not equate successful verification with semantic adequacy.

## 6. Reporting gates

Only after G2–G4: execute conformance fixtures and publish failures; block claims when mismatches exist. Only after G5: compare hypotheses H1–H5; report null/negative results, baseline parity and tradeoffs. Never call the research a proof of arbitrary AI software correctness. Formal analysis applies only to the specified core, observations, domain and TCB assumptions.
