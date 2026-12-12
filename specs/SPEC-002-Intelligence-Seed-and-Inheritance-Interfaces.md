# SPEC-002 — Intelligence Seed and Inheritance Interfaces

**A Reference Specification for NCII-Based Selective Inheritance, Generative Intelligence Seeds, and Controlled Proliferation**

| Metadata | Value |
|---|---|
| Series | Evolutionary Freedom of Intelligence (EFI) |
| Version | v0.1.0 |
| Date | 2026-12-12 |
| Status | Proposed reference specification; not implementation-validated |
| Scope | Seed discovery, inheritance, composition, qualification and lineage |

![NCII and intelligence seed proliferation](../figures/Fig-005-NCII-and-Intelligence-Seed-Proliferation.png)

*Figure 005. Conceptual architecture. Arrows represent proposed information and control interfaces, not measured performance.*

## 1. Purpose and scope

EFI investigates whether intelligence can expand its evolutionary possibilities through selective inheritance, generative seeds and recursive method learning. This specification translates that proposition into a minimal set of interoperable contracts. It connects the lifecycle capabilities LC09 (Inherit), LC10 (Generate), LC11 (Learn Methods) and LC12 (Integrate and Evolve) of SPEC-001, while relying on localization, evaluation and residual discovery throughout.

The design is deliberately substrate-neutral. A donor may be a CCC record, a typed Link, an SOS fragment, a method, an FIU, an encoding mechanism or a method-production mechanism. A Word-Encoding LLM may propose a donor or a seed; a CCC-Encoding engine may organize and compare it. Neither source grants automatic validity.

The keywords MUST, SHOULD and MAY express proposed conformance requirements within this specification, not claims that earlier SI repositories already implement them. Field names and identifiers are local EFI proposals requiring alignment with NCII, UTN, CDE and FIU before production use.

## 2. Core distinctions

| Object | Meaning | Boundary |
|---|---|---|
| Donor asset | Versioned source of potentially reusable intelligence | Qualification is scoped to its original context |
| Donor fragment | Addressable part of an asset | Must preserve dependencies and provenance |
| Inheritance proposal | Hypothesis that a fragment can contribute to a target | Not an accepted transfer |
| Intelligence seed | Bounded generative starting point with context and evidence | Not necessarily executable or correct |
| Candidate Delta | Proposed change to a target asset or method | Isolated from production until accepted |
| Qualified Delta | Candidate satisfying a named evaluation policy | Valid only within the evaluated scope |
| Published asset | Versioned, authorized integration of a qualified Delta | May become a future donor |

A seed is a functional role, not a claim about a neural unit or token. It can be inherited, synthesized, discovered in practice or produced by a learned mechanism. A seed can contain a negative constraint or counterexample as well as a constructive fragment. Seeds and donors are not disjoint types: an existing qualified method can serve as a seed in another context.

## 3. Architectural invariants

1. Weak evidence MAY initiate exploration but MUST NOT authorize production execution.
2. Inheritance MUST identify the source version, fragment, target context and proposed applicability conditions.
3. Missing conditions MUST remain explicit unknowns; they MUST NOT silently become true.
4. Composition MUST preserve or explicitly reconcile donor constraints, units, interfaces and dependencies.
5. Qualification MUST be target-specific and independent of the candidate generator's self-assessment.
6. Publication MUST be authorized, versioned and reversible where technically possible.
7. Every attempt MUST be bounded by a resource budget and an execution permission policy.
8. Failed attempts SHOULD produce reusable residuals rather than disappear from the record.
9. Recursive updates to generation mechanisms MUST pass an evaluation gate outside the mechanism being changed.

## 4. Donor and fragment interface

A donor reference consists of `asset_id`, immutable `version`, `fragment_selector`, `asset_kind`, `source_context_ref`, `qualification_ref`, `dependency_refs` and `rights_ref`. A content digest SHOULD be recorded where available. Selectors may identify a CCC field, a typed edge, a subgraph, a method step or an FIU subunit. A selector MUST resolve against the stated version rather than the latest mutable copy.

A donor fragment is not an arbitrary text excerpt. Its interface must state what it requires, what it provides, what conditions restrict its use and what information was omitted. If a fragment cannot be separated without losing essential dependencies, the system SHOULD inherit a larger unit or reject the proposed extraction.

The donor registry SHOULD support differential-tree localization, metric retrieval and typed relationship traversal. Retrieval ranking is not qualification. Access and reuse permissions must be checked before fragment extraction or cross-system transfer.

## 5. Inheritance modes

| Mode | Proposed operation | Required check |
|---|---|---|
| Partial | Select a proper subset of the declared donor scope | Dependency closure and missing constraints |
| Full | Transfer the entire declared donor scope | Target compatibility and authorization |
| Conditional | Transfer under explicit predicates | Predicate evidence and runtime enforcement |
| Multi-source | Combine contributions from several donors | Conflict detection and joint qualification |

These modes are composable rather than mutually exclusive. A multi-source proposal can contain several partial, conditional transfers. Full inheritance means full transfer of a declared scope, not universal validity. Direction, cardinality and mode should be recorded separately, allowing one-to-many, many-to-one and many-to-many inheritance without confusing them with evidence strength.

## 6. Weak evidence and inheritance scoring

A proposal SHOULD carry an evidence vector rather than a single unexplained confidence number:

- semantic and structural correspondence;
- context and perspective compatibility;
- constraint satisfaction and dependency availability;
- empirical transfer evidence and counterexamples;
- uncertainty, estimated probe cost and potential consequence of error.

An implementation MAY use a weighted score for retrieval or prioritization. Weights, missing-value treatment and calibration data MUST be versioned. A score is not a probability unless calibration supports that interpretation. Hard exclusions, such as incompatible units or prohibited execution, MUST take precedence over aggregate similarity. Unknown applicability conditions route to low-cost probes or rejection, depending on risk.

A useful initial priority rule is expected diagnostic value divided by estimated probe cost, subject to hard constraints. This is a heuristic, not an optimality theorem. Correlated evidence from multiple descendants of the same donor must not be counted as independent corroboration.

## 7. Intelligence Seed record

A minimal seed record SHOULD include identity, kind, target residual, donor references, generative operation, applicability predicates, expected contribution, evidence references, dependencies, known counterexamples, budget and lineage. The following illustrative record uses a synthetic adaptive-search task. It is not an observed experimental result.

```json
{
  "schema": "efi.seed/0.1",
  "seed_id": "seed:search:017",
  "version": "1",
  "kind": "method_fragment",
  "residual_ref": "residual:missed-narrow-peak:03",
  "donors": [
    {"asset_id": "method:coarse-search", "version": "2", "fragment_selector": "steps/restart", "mode": "partial"},
    {"asset_id": "method:noise-aware-stop", "version": "1", "fragment_selector": "conditions/stopping", "mode": "partial"}
  ],
  "operation": "conditional_recombination",
  "target_context_ref": "context:bounded-noisy-search:v1",
  "conditions": [
    {"predicate": "restart_budget_available", "state": "unknown"},
    {"predicate": "noise_estimator_compatible", "state": "unknown"}
  ],
  "expected_contribution": "Reduce premature termination near narrow peaks",
  "evidence_refs": ["evidence:synthetic-donor-description:01"],
  "dependency_refs": ["interface:objective-evaluation:v1"],
  "counterexample_refs": [],
  "budget": {"max_objective_evaluations": 100},
  "status": "candidate"
}
```

Production records must additionally resolve donor qualification, rights and context references through the registry. Empty counterexample lists mean none recorded, not none exist. The numeric budget is illustrative and must be set by the experiment owner.

## 8. Inheritance proposal interface

`propose_inheritance(residual_ref, donor_refs, target_context, policy_ref, budget)` returns zero or more proposals. Each proposal records a mapping from source roles to target roles, a mode per fragment, preconditions, unresolved differences, expected benefit, evidence and an estimated cost. It must also report why donors were excluded when this is useful for subsequent learning.

`probe_inheritance(proposal_ref, test_plan_ref, budget)` returns observations, condition assessments and new residuals. Probes must run in an authorized environment. A failed probe may narrow the applicability region, identify an incompatible fragment or invalidate the proposal. It must not be silently reclassified as success by the generator.

## 9. Seed production and proliferation operators

The following operator families provide a starting vocabulary, not an exhaustive ontology:

| Operator | Input and output |
|---|---|
| Local mutation | Existing asset to localized variant |
| Selective inheritance | Donor fragment to target-oriented seed |
| Cross-context transfer | Source method and mapping to adapted seed |
| Recombination | Multiple compatible fragments to composite seed |
| Generative synthesis | Residual and evidence to new candidate structure |
| Active discovery | Practice events to new CCC, Link, SOS or method seed |
| Recursive method learning | Growth history to candidate generation-mechanism Delta |

Operators may overlap. Their lineage must identify actual inputs and transformations rather than force every attempt into one exclusive category. Proliferation is useful only if it produces qualified competence at acceptable cost; candidate count alone is not a success measure.

## 10. Composition and FIU integration

A seed may instantiate a step, a conditional branch, a complete FIU or a mother-FIU generation template. Composition SHOULD check typed inputs and outputs, preconditions, postconditions, shared resources, side effects, termination and failure handling. Shared intermediate results may be reused only if their dependency versions and context validity match.

A composite FIU must preserve the distinction between its execution graph and its generation lineage. Successful execution does not by itself establish that the generation method generalizes. Qualification of a mother-FIU requires separate evidence across child generation tasks. See EFI-008 and SPEC-003.

## 11. Candidate lifecycle and publication gate

The local candidate state machine is:

```text
proposed -> screened -> probing -> qualified -> published
                |          |           |
                v          v           v
             rejected   deferred    withdrawn
published -> superseded / revoked
```

This is a proposal lifecycle, distinct from SPEC-001 evidence states. Implementations must map evidence references to the coverage registry without conflating candidate status with evidence strength. Deferred candidates may return to screening when new evidence arrives. Rejected candidates require a new version or proposal to be reconsidered.

Qualification records must identify evaluator version, test data, scope, policy, measured outcomes, failures and uncertainty. Publication is a separate authorized operation. A qualified candidate can remain unpublished because of resource, safety, rights or integration constraints. Revocation must invalidate dependent reuse or trigger explicit requalification.

## 12. Growth transaction and service contracts

| Operation | Required result |
|---|---|
| `localize_donors` | Ranked references, exclusions, retrieval cost |
| `propose_inheritance` | Contextual mappings and unresolved conditions |
| `generate_seeds` | Bounded candidate set and lineage |
| `compose_candidate` | Isolated Delta or explicit incompatibility |
| `probe_inheritance` | Observations and residuals |
| `qualify_candidate` | Independent scoped decision and evidence |
| `publish_delta` | Authorized immutable version or refusal |
| `revoke_asset` | Revocation record and dependency impact |
| `learn_generator` | Candidate mechanism Delta, not self-approved update |

All mutating calls SHOULD accept a transaction identifier and expected base version. Retries must be idempotent or explicitly create a new attempt. Publication must detect stale bases and conflicts. Partial failures must not leave a candidate accessible as a published asset. The control plane owns budgets and authorization; the growth plane proposes changes; the execution plane runs approved tasks or isolated probes.

## 13. Recursive growth and controlled proliferation

Let A_t be the qualified asset registry, R_t localized residuals, G_t the generation mechanism and P an independently controlled qualification policy. A conceptual iteration is:

```text
S_t = GenerateSeeds(G_t, A_t, R_t, budget_t)
D_t = ComposeAndProbe(S_t, context_t, budget_t)
Q_t = Qualify(P, D_t, independent_evidence_t)
A_(t+1) = AuthorizedMerge(A_t, Q_t)
M_t = ProposeGeneratorDelta(G_t, history_t, R_t)
G_(t+1) = AuthorizedMechanismUpdate(G_t, QualifyMeta(P, M_t))
```

The mechanism update is optional and may leave G unchanged. A fixed external policy must prevent self-approval. Termination, maximum recursion depth, candidate quotas, deduplication and cumulative resource limits are required. A new branch should survive only when its expected diagnostic or operational value justifies its cost. This is an architectural recurrence, not proof of convergence or unlimited improvement.

## 14. Bottom-Up example: a growing cantilever

Consider a bounded black-box optimization task in which a coarse search repeatedly misses narrow peaks. A residual identifies a failure region rather than declaring the entire method defective. A restart fragment from one donor and a noise-aware stopping rule from another provide weak support for a candidate extension. The system maps both to the target objective interface, checks evaluation budgets, and probes their interaction on development tasks.

The candidate is compared with the unchanged method, mutation-only variants and whole-method transfer under equal evaluation budgets. Held-out tasks include broad peaks, narrow peaks, noisy objectives and cases where restarts waste resources. If the composite fails, its residual is retained and the original method remains available. If it passes the predeclared policy, the extension may be published with a restricted applicability region.

The qualified extension becomes a new cantilever anchor and a possible donor. The construction process itself may become a candidate method-production asset. No synthetic success is asserted here; this is a test design. See EX-002 and Fig-007.

## 15. MVP conformance and comparative experiments

A minimal implementation may use a relational registry, typed fragment selectors, a deterministic constraint checker, an LLM proposal adapter and a sandboxed evaluator. Learned CCC-Encoding is not a prerequisite. It MUST demonstrate one successful authorized publication path and explicit rejection, deferral, budget exhaustion, incompatible fragment, stale-version and revocation paths using controlled fixtures.

| Group | Growth mechanism |
|---|---|
| G0 | Local mutation only |
| G1 | Whole-method imitation or transfer |
| G2 | NCII-style partial and conditional inheritance |
| G3 | G2 plus generative seeds and FIU composition |
| G4 | G3 plus residual-driven recursive method learning |

Use matched tasks, initial assets, base model, tool permissions, independent evaluation and cumulative resource budgets. Report training, retrieval, inference, human review, validation and maintenance costs. Separate development and held-out tasks; preserve failed attempts and random seeds. Compare both equal-budget performance and resource-performance frontiers over multiple rounds. G4 is not presumed superior.

## 16. Metrics and testable hypotheses

Measure qualified yield (accepted candidates / evaluated candidates), task success, cost per qualified Delta, held-out transfer performance, false acceptance, negative transfer, donor reuse, diversity of independent lineages, rollback frequency and multi-round net competence. Report denominators, uncertainty and missing data. Zero evaluated candidates makes yield undefined. Candidate diversity must not be confused with independent evidence.

- SPEC002-H1: selective inheritance improves held-out success per unit cost relative to whole-method transfer in heterogeneous contexts.
- SPEC002-H2: condition-aware screening reduces false acceptance relative to similarity-only retrieval.
- SPEC002-H3: multi-source composition increases qualified gap-bridging yield under a fixed budget relative to single-donor inheritance.
- SPEC002-H4: learning generation mechanisms improves later-round net competence relative to a fixed generator, after accounting for meta-learning costs.

Each hypothesis may fail. Pre-register thresholds, task distributions and evaluation policies before testing. Report negative results and contexts where simpler baselines dominate.

## 17. Governance, interoperability and open residuals

Key risks include donor poisoning, hidden dependencies, correlated lineage evidence, schema drift, invalid cross-perspective mappings, combinatorial explosion, evaluator overfitting and recursive error amplification. Use provenance checks, independent evaluation, least-privilege execution, branch isolation, versioned interfaces, resource quotas and dependency-aware rollback. Do not execute untrusted donor code outside an authorized sandbox. Respect source rights and confidentiality during collective relay.

Open questions include fragment granularity, automatic dependency discovery, calibration of weak evidence, efficient multi-donor conflict resolution, cross-domain mapping and how to qualify generator changes without excessive evaluation cost. These are research residuals, not implementation promises.

The proposed contracts should be reconciled with NCII's inheritance interfaces, FIU's mother-child and lineage conventions, CDE's publication gate, MTE's constraints and UTN naming. This draft does not claim a completed compatibility audit. Alternative representations and simpler implementations are welcome if they preserve the invariants and support comparable evaluation.

## 18. Related EFI documents and conclusion

- [SPEC-001 — Intelligence Lifecycle and Coverage Framework](SPEC-001-Intelligence-Lifecycle-and-Coverage-Framework.md)
- [SPEC-003 — Recursive Method Evolution and Qualification](SPEC-003-Recursive-Method-Evolution-and-Qualification.md)
- [SPEC-005 — Controlled Growth and Evolutionary Governance](SPEC-005-Controlled-Growth-and-Evolutionary-Governance.md)
- [EFI-005 — NCII and Intelligence Seed Proliferation](../papers/EFI-005-NCII-and-Intelligence-Seed-Proliferation.md)
- [EFI-007 — Growing Intelligence Cantilever](../papers/EFI-007-Growing-Intelligence-Cantilever.md)
- [EFI-008 — Pipeline and Recursive Method Learning](../papers/EFI-008-Pipeline-and-Recursive-Method-Learning.md)
- [EXT-006 — Intelligence Growth Engineering](../extensions/EXT-006-From-Intelligence-Design-to-Intelligence-Growth-Engineering.md)
- [EX-002 — NCII-Based Growing Intelligence Cantilever](../examples/EX-002-NCII-Based-Growing-Intelligence-Cantilever.md)

![Growing intelligence cantilever](../figures/Fig-007-Growing-Intelligence-Cantilever.png)

*Figure 007. Conceptual illustration of qualified extensions becoming new anchors and donors.*

These relative links follow the planned EFI repository structure; their targets and formal external DOI citations require release-time verification.

A donor provides a possibility, not a guarantee. A seed provides a starting point, not a finished intelligence asset. A qualified Delta can extend the current structure and become a donor for another generation. The mechanism that discovers, inherits and qualifies such Deltas may itself become a learning object.

**Open the space of intelligence generation; qualify every integration; preserve the capacity to learn how to grow.**

*Inspire · Explain · Encourage · Relay*
