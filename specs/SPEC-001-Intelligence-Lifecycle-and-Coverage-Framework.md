# SPEC-001 — Intelligence Lifecycle and Coverage Framework

## A Reference Specification for Structural Coverage, Functional Closure, Growth Closure, and Recursive Intelligence Evolution

**Series:** Evolutionary Freedom of Intelligence (EFI)  
**Version:** v0.1.0  
**Date:** 2026-12-12  
**Status:** Proposed reference specification; implementation and empirical qualification pending

![Intelligence functional and growth closures](../figures/Fig-004-Intelligence-Functional-and-Growth-Closures.png)

## 1. Purpose and scope

EFI proposes that intelligence engineering can progress from designing task-solving structures toward engineering the mechanisms by which intelligence is discovered, inherited, generated, qualified, and evolved. This specification defines a common lifecycle and coverage accounting framework for that proposition. It is intended for small implementations, comparative experiments, and independent research relays, rather than as a mandatory universal architecture.

The framework distinguishes the availability of a representational primitive from the availability of a working operation, and both from demonstrated intelligence growth. It makes architectural gaps explicit and gives subsequent specifications a common vocabulary for tracking evidence and dependencies.

The keywords MUST, SHOULD, and MAY express requirements, recommendations, and permitted alternatives for implementations claiming conformance to this proposed specification. They do not assert that existing SI repositories already conform.

## 2. Foundational principles

- Information and Links provide a candidate common representational abstraction. CCC, SOS, and UTN retain their meanings in their respective SI source specifications.
- Transformations and Methods may themselves become represented intelligence assets, subject to representational and execution limits.
- A representation is not evidence of operational capability.
- Weak evidence can justify candidate generation or bounded probing, but cannot by itself authorize unrestricted execution or publication.
- Growth MUST be qualified relative to context, cost, evidence, and applicable constraints.
- Closure of the growth mechanism does not imply closure of the evolutionary space.
- Recursive learning MUST NOT grant a learner authority to waive its own independent qualification requirements.

## 3. Four distinct coverage dimensions

| Dimension | Question | Required evidence for a positive operational assessment |
|---|---|---|
| Structural | Can relevant intelligence objects and distinctions be represented? | Versioned schema, examples, known representation limits |
| Functional | Can the required transformation or operation be performed? | Executable interface and operation tests |
| Lifecycle | Can assets pass through the necessary discovery, use, qualification and evolution stages? | Traceable end-to-end transitions, including failure paths |
| Implementation | Does a concrete system realize these capabilities under declared conditions? | Reproducible execution, resource accounting and evaluation results |

Coverage is always relative to a declared task family, granularity, perspective, and version. A broad conceptual inventory is not a completeness theorem. Coverage of one dimension MUST NOT be silently promoted to coverage of another.

## 4. Reference intelligence objects

| Object | Lifecycle role |
|---|---|
| CCC | Context-qualified attribute or comparison information |
| Link | Typed, conditional relation between represented objects |
| SOS | Organized structural intelligence according to the applicable SI specification |
| Perspective | Declared viewpoint, comparison context and applicability boundary |
| Event | Observation, action, outcome and evidence record |
| Method | Executable or interpretable transformation with conditions |
| FIU | Composable flow intelligence unit with declared interfaces |
| Donor fragment | Candidate source of partial, complete or conditional inheritance |
| Generative seed | Candidate input to intelligence production, not necessarily qualified |
| Residual | Localized discrepancy, unresolved distinction or capability gap |
| Evolutionary mechanism asset | Versioned mechanism for producing or improving methods |

These are reference roles, not a new authoritative CCC/SOS taxonomy. Adapters SHOULD preserve original identifiers, types, units, constraints and provenance. A single asset MAY play several roles without losing its identity.

## 5. Lifecycle capability inventory

![Historical structural coverage](../figures/Fig-003-Historical-SI-Structural-Coverage.png)

| ID | Capability | Candidate SI mechanism | Observable output |
|---|---|---|---|
| LC01 | Observe and express | Event Language, CCC, UTN | Evidence-linked record |
| LC02 | Encode and compare | CCC-Encoding, CEVI, metric spaces | Comparison with context and uncertainty |
| LC03 | Organize | SOS, differential trees | Versioned structural organization |
| LC04 | Localize | Localization, MES-SI | Ranked candidates and search trace |
| LC05 | Select and route | Per-Node Intelligence, TCI | Qualified route or abstention |
| LC06 | Compose and execute | Calling Graph, FIU | Execution trace and outcomes |
| LC07 | Evaluate | Two-Ways CCC, MTE | Evidence and qualification decision |
| LC08 | Localize residuals | RDI, differential analysis | Residual record and scope |
| LC09 | Inherit | NCII, IBMT | Donor fragments and applicability conditions |
| LC10 | Generate | Generative Method Seeds, GRMI | Candidate deltas |
| LC11 | Learn methods | MET, DGML-IFL, FIU | Candidate method and learning trace |
| LC12 | Integrate and evolve | CDE Publication Gate, versioned assets | Qualified revision or branch |
| LC13 | Learn growth mechanisms | Recursive method learning | Candidate mechanism revision |
| LC14 | Relay and inherit across systems | LMSI, NCII, collective learning | Transfer package and recipient evaluation |

The mapping is an architectural crosswalk, not an audit or a claim that every listed mechanism is implemented. Alternative mechanisms are welcome if they satisfy the same observable contract.

## 6. Functional closure

A minimal functional loop comprises four operations:

1. Represent and localize the problem under a declared perspective.
2. Select and compose a method under applicable constraints.
3. Execute or simulate the method and record observations.
4. Evaluate the outcome against independent acceptance criteria.

The result is a qualified outcome, a rejected outcome, an inconclusive result, or an abstention. Each is a legitimate terminal result of a bounded execution. A failed task SHOULD produce a residual when sufficient evidence exists. The functional loop is operationally closed only if its interfaces, transitions and failure handling are demonstrated for the declared scope.

## 7. Growth closure

The growth loop consumes residuals and produces candidate intelligence deltas:

1. Localize the residual and identify missing evidence.
2. Retrieve donor fragments and generate candidate alternatives.
3. Conduct bounded probes and independently qualify candidates.
4. Integrate, branch, retain as candidate, or reject.
5. Re-evaluate the affected functional loop and record remaining residuals.

A qualified delta may become a donor for subsequent growth. Negative results SHOULD remain available as counterexample evidence. The loop need not generate a successful delta on every iteration. Exhausted budgets, unresolved contradictions, and unavailable evidence MUST permit termination without promotion.

## 8. Recursive mechanism learning

Let A_t denote the versioned asset set, G_t a growth mechanism, E_t observed evidence, R_t localized residuals, and P_t an independently controlled qualification policy.

```text
D_t = propose(G_t, A_t, E_t, R_t, budget_t)
Q_t = qualify(D_t, E_test, P_t)
A_(t+1) = integrate(A_t, Q_t.accepted)
M_t = propose_mechanism_delta(G_t, growth_traces, meta_residuals)
G_(t+1) = promote_or_retain(G_t, independent_test(M_t, P_t))
```

This is an abstract interface, not an executable algorithm or a convergence proof. Mechanism-level qualification MUST compare against the incumbent mechanism using held-out tasks, cumulative costs, and regression checks. The mechanism being evaluated MUST NOT control its own test selection or final acceptance decision.

## 9. Three-plane reference organization

| Plane | Responsibilities | Boundary |
|---|---|---|
| Execution | Task localization, selection, composition, action and observation | Only authorized methods and resources |
| Growth | Residual analysis, inheritance, candidate generation and method learning | Candidate production does not confer deployment authority |
| Control | Budget, qualification, permissions, lineage, publication and rollback | Independent of candidate self-assessment |

Planes are logical responsibility boundaries, not necessarily separate processes or models. A small MVP may implement them in one program with separate interfaces and access checks.

## 10. Coverage Registry

Each record MUST identify the capability, dimension, scope, mechanism, evidence status and unresolved limitations. The following JSON is illustrative and intentionally contains no fabricated validation result.

```json
{
  "registry_version": "0.1.0",
  "record_id": "coverage-adaptive-search-LC09-001",
  "capability_id": "LC09",
  "dimension": "functional",
  "scope": {
    "task_family": "bounded adaptive search",
    "perspective_id": "objective-cost-noise-v1",
    "granularity": "method_fragment"
  },
  "mechanism_refs": ["NCII", "SPEC-002"],
  "implementation_ref": null,
  "evidence_status": "proposed",
  "evidence_refs": [],
  "dependencies": ["LC04", "LC07"],
  "limitations": ["Donor applicability not yet tested"],
  "next_test": "Compare conditional fragment inheritance with no inheritance",
  "review_required": true
}
```

Registry entries SHOULD be immutable revisions or maintain an auditable revision history. Evidence references MUST resolve to actual records before an empirical claim is published.

## 11. Evidence states and transition rules

| State | Meaning |
|---|---|
| unassessed | No assessment has been recorded |
| proposed | Concept or interface has been specified |
| prototyped | A concrete implementation exists; performance not established |
| tested | A documented experiment has been run; result may be negative |
| qualified | Declared acceptance criteria passed within a stated scope |
| rejected | Candidate or claim failed declared criteria |
| inconclusive | Evidence insufficient for a decision |
| superseded | A later revision replaces this record for a declared use |

These states are not a single monotonic ladder. A qualified asset can be suspended or rejected when new counterevidence arrives. A tested asset is not necessarily qualified. Qualification MUST be scoped, dated and linked to the policy and evidence used. Missing evidence MUST NOT be represented as zero risk or successful validation.

## 12. Lifecycle interface contract

| Operation | Required inputs | Required outputs |
|---|---|---|
| observe | Source, context, permissions | Event or explicit observation failure |
| represent | Event, schema version | Asset candidates, translation residuals |
| localize | Query, perspective, budget | Candidates, ranking basis, trace |
| execute | Authorized method, inputs, limits | Outcome, trace, resource usage |
| assess | Outcome, criteria, independent evidence | Decision, rationale, uncertainty |
| propose_growth | Residual, donors, budget | Candidate deltas, provenance |
| qualify_delta | Candidate, policy, test set | Scoped qualification decision |
| integrate | Qualified delta, base revision | New revision or conflict record |
| relay | Asset, recipient context, rights | Transfer package or refusal |

All operations MUST support explicit failure and abstention. Identifiers, schema versions, provenance, resource consumption and applicable constraints MUST remain traceable across interfaces. Concurrent integration SHOULD use base-revision checks to prevent silent overwrites.

## 13. Growth transaction and lifecycle trace

A growth transaction links the triggering residual to a bounded generation attempt, donor lineage, candidate deltas, evaluation and publication decision. It SHOULD use the interface proposed in EXT-006 and the qualification rules refined in SPEC-003 and SPEC-005.

A minimal trace contains transaction ID, parent asset revision, event references, residual ID, donor IDs, candidate IDs, policy version, resource budget and actual consumption, decision, and resulting revision if any. The transaction MUST distinguish proposal from execution and qualification from integration. Failed integration MUST leave the previous qualified revision recoverable.

## 14. Coverage measurement without false completeness

For a declared required set K of capability-dimension-scope tuples, define a scoped qualification fraction:

```text
coverage_qualified(K) = count(qualified tuples in K) / count(K)
```

The fraction is undefined for an empty K. The denominator MUST be published and versioned. Untested or inconclusive required tuples remain in the denominator. Report counts by evidence state and dimension alongside the fraction; do not hide critical gaps behind an average. Weighted coverage MAY be reported if weights are fixed before evaluation and justified.

A coverage fraction measures a declared inventory, not the fraction of all possible intelligence. Operational readiness additionally requires all mandatory dependency paths and safety gates to pass. A single missing critical interface can prevent closure even with high aggregate coverage.

## 15. Bottom-Up illustrative example

Consider a bounded numerical search task in which an incumbent coarse-to-fine method performs poorly on narrow peaks under noisy observations. This is a hypothetical fixture, not a reported experiment.

The execution plane records the objective, sampling budget, noise conditions, selected method and outcome. The evaluator identifies a missed-peak residual. The growth plane retrieves a restart fragment from a donor and a noise-aware stopping fragment from another donor. NCII supplies conditional inheritance proposals; FIU composes them with the incumbent search method. The control plane rejects candidates exceeding the sampling budget and tests remaining candidates on held-out objective functions.

If a candidate meets predeclared success, cost and regression criteria, it may be integrated as a new method revision. Otherwise the original method remains available and the failed candidate contributes counterexample evidence. A later mechanism-learning experiment can compare alternative donor-selection or probe-allocation policies.

| Capability | Example evidence to collect |
|---|---|
| LC01–LC04 | Event records, schema, comparison and localization trace |
| LC05–LC07 | Method selection, execution and independent evaluation |
| LC08–LC10 | Residual, donor conditions and candidate lineage |
| LC11–LC12 | Method learning trace and publication decision |
| LC13–LC14 | Held-out mechanism comparison and recipient transfer test |

No row is marked qualified merely because the scenario is described.

## 16. MVP conformance and validation

A minimal implementation SHOULD demonstrate one functional loop and one bounded growth loop before attempting recursive mechanism learning. The initial test suite MUST include successful execution, failed execution, missing evidence, invalid donor conditions, budget exhaustion, rejected delta, integration conflict and rollback. A recursive implementation additionally tests mechanism regression and attempted self-qualification.

Compare G0 mutation-only, G1 whole-method transfer, G2 conditional partial inheritance, G3 inheritance plus seeds and FIU composition, and G4 recursive learning with residual feedback. Match initial assets, task distributions, access, qualification criteria and cumulative resource budgets. Report held-out task success, qualified delta yield, negative transfer, evaluation cost, reuse, and multi-round net competence. Report uncertainty and negative results. No comparison group is presumed superior.

The two prospective application carriers, MI-SESI and RDI, MAY use different domain-specific qualification policies while sharing lifecycle contracts. A market-domain MVP should use historical or simulated evaluation with temporal leakage controls; an RDI MVP should use independently verified observation or synthetic ground truth. Neither domain is required for initial conformance.

## 17. Dependencies, open residuals and relay

- [EFI-003 — Historical Structural Coverage](../papers/EFI-003-Historical-Structural-Coverage-of-SI.md) and [EFI-004 — Functional and Growth Closures](../papers/EFI-004-Intelligence-Functional-and-Growth-Closures.md) provide the conceptual basis.
- [SPEC-002](SPEC-002-Intelligence-Seed-and-Inheritance-Interfaces.md) refines donor and seed contracts.
- [SPEC-003](SPEC-003-Recursive-Method-Evolution-and-Qualification.md) refines recursive learning and independent qualification.
- [SPEC-004](SPEC-004-Dual-Encoding-and-Event-Translation-Interfaces.md) refines event and encoding adapters.
- [SPEC-005](SPEC-005-Controlled-Growth-and-Evolutionary-Governance.md) refines governance, budgets and rollback.
- [Coverage matrix](../research/SI-STRUCTURAL-COVERAGE-MATRIX.md) and [validation roadmap](../research/MVP-VALIDATION-ROADMAP.md) are intended companion records.

Open residuals include inventory completeness relative to specific domains, interoperability with source SI specifications, granularity-dependent coverage, cost-aware qualification, cross-plane evidence propagation, and the conditions under which recursive learning yields net benefits. These are research tasks, not established results. Relative links target the planned repository structure and require release-time verification.

## 18. Closing principle

A coverage framework should reveal where intelligence can operate, where it can grow, and where its mechanisms of growth remain inadequate. It should not turn an architectural inventory into a claim of universal intelligence.

> Close the interfaces of the lifecycle, not the space of evolutionary possibilities.

EFI invites independent implementations, counterexamples, alternative mechanisms, and qualified relays. The purpose of this specification is to make intelligence growth a more inspectable engineering object while preserving the openness of its research horizon.
