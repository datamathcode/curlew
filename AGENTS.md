# Working on Curlew

Curlew is a verification-native programming language **research project**, not a verified product. Follow the repository license. Keep the canonical sources and evidence in this repository.

## Canonical research documents

- [Research charter](docs/RESEARCH_CHARTER.md): purpose, hypotheses and gates.
- [Prior-art map](docs/PRIOR-ART.md): initial scoping work.
- [Expanded prior-art review](docs/prior-art/SYSTEMATIC-REVIEW.md), [competitor matrix](docs/prior-art/COMPETITOR-MATRIX.md), [search log](docs/prior-art/SEARCH-LOG.md) and [novelty gate](docs/prior-art/NOVELTY-GATE.md): current research decision.
- [Core specification](docs/CORE-SPEC.md): candidate semantics and theorem.
- [Assurance protocol](docs/ASSURANCE-PROTOCOL.md): evidence and admission.
- [Evaluation protocol](docs/EVALUATION.md): baseline comparisons and conformance fixtures.

## Working rules

1. Separate approved specification, candidate implementation, verification evidence, and runtime authorization. Do not silently weaken an existing contract to pass verification; record proposed spec revisions for separate review.
2. Do not convert test results, solver-only UNSAT, assertions, assumptions, model output, timeouts or unverified certificates into Proven findings. Mandatory unresolved obligations block certified execution.
3. Keep changes within the currently reviewed language fragment. When changing syntax, types, semantics, policy, or trust boundaries, update the relevant spec, version/dependency rationale and conformance fixtures first.
4. Distinguish proposed, implemented, tested, proved, and independently reproduced claims. Never manufacture citations, benchmark runs or proof results. Cite primary sources and record limitations.
5. Initially prioritize reproducible local execution, a small reference interpreter, complete obligations and exact mathematical integers. No external IO, unsafe host FFI, or production deployment in Core 0.1.
6. Preserve the custom LICENSE; do not replace it with standard MIT or include external code/datasets without a license compatibility check.
7. Make small reviewable changes; run relevant tests and report actual commands/results. Do not claim a test passed without executing it. Update docs when implementation semantics change.
8. Do not assume a proposed architecture, solver or name collision check establishes legal clearance or research novelty.

**G1 is BLOCKED (2026-12-19).** Do not freeze semantics, implement a compiler/interpreter or automatically pivot to a different research direction. The original combination is not established as novel. Only after the owner explicitly approves a new falsifiable research question and the evidence requirements in the novelty gate are met may G1 be reopened. Existing drafts are historical proposals, not frozen specifications.
