# Testable Hypotheses

## Evolutionary Freedom of Intelligence (EFI)
### From Structural Coverage and Intelligence Proliferation to Open-Ended Method Evolution

- Version: v0.1.0
- Date: 2026-12-12
- Document role: Research hypothesis registry and comparative experiment design
- Status: Proposed; experiments not yet executed

![EFI conceptual architecture](../figures/Fig-001-EFI-Overview.png)

## 1. Purpose

EFI proposes that selective inheritance, generative intelligence seeds, recursive method learning, and collective organization may expand the effective evolutionary possibilities of intelligence. This document translates that proposition into bounded experimental questions. It is not a report of demonstrated performance, a proof of open-ended evolution, or an explanation already established for empirical LLM scaling laws.

The central question is whether intelligence can improve not only its task methods but also the mechanisms by which it discovers, qualifies, inherits, and improves those methods. The relevant outcome is qualified net competence under resource constraints, not the number of generated assets or the depth of recursion.

## 2. Relationship to the claims registry

The identifiers EFI-C01 through EFI-C10 refer to [CLAIMS-AND-EVIDENCE](CLAIMS-AND-EVIDENCE.md). The hypotheses below are local operationalizations, not replacements for the claims. C01 and C02 are representational and architectural propositions; experiments can examine their usefulness but cannot establish their universal necessity. C03 and C04 concern coverage and lifecycle organization. C05 and C06 concern proliferation and recursive learning. C07 concerns evolutionary freedom as a conceptual proposition. C08 and C09 concern scaling and dual encoding. C10 concerns intergenerational intelligence.

No finite experiment can establish unlimited evolutionary freedom, mathematical completeness, consciousness, or human free will. Finite experiments can nevertheless reject particular engineering mechanisms or support restricted claims about growth over specified horizons.

## 3. Shared experimental substrate

Begin with the synthetic search families in [EX-001](../examples/EX-001-From-Mutation-to-Intelligence-Proliferation.md): smooth single basin, multiple basins, narrow optimum, and noisy observation. Extend to shifted parameters, changed observation precision, unfamiliar constraints, and combinations of these properties. Use the exact task generators from EX-001 when implemented; freeze their versions before comparisons.

Separate development, qualification, and final held-out task families. Split by generator family or parameter regime rather than randomly splitting nearly identical trajectories. For a first pilot, use 30 paired seeds per family and ten growth rounds as proposed starting values, not statistically justified sample sizes. Estimate variance from development runs and preregister a powered confirmatory design. Keep final tests inaccessible to candidate generators and learning mechanisms.

Each run starts from a declared asset snapshot, model version, evaluator, permissions, and budget. Record observations, failed candidates, donor provenance, all evaluations, and every publication or rollback. For stochastic observations, use matched random streams where feasible and evaluate true objective quality independently of the noisy observations available to the solver.

## 4. Common measurements and decision rules

| Metric | Operational definition |
|---|---|
| Task competence | Held-out success rate and objective regret, reported by task family |
| Qualified yield | Distinct, independently qualified deltas per unit of cumulative resource |
| Transfer benefit | Receiver performance relative to a matched non-inheriting receiver |
| Effective diversity | Number of behaviorally distinct qualified solution families under a fixed equivalence test |
| False admission | Fraction of admitted candidates failing an independent challenge set |
| False exclusion | Fraction of sampled screened-out candidates that pass independent qualification |
| Growth cost | Training, inference, probes, storage, retrieval, annotation, validation and coordination costs |
| Recovery | Time and cost to restore qualified behavior after a controlled fault |
| Learning efficiency | Held-out competence gained per additional growth budget |

Report resource vectors and performance-cost frontiers; do not combine tokens, time and money without a declared conversion rule. Count rejected proposals and failed trials in cost. A useful scalar secondary metric is net utility = task benefit minus a preregistered weighted cost and risk penalty. Report sensitivity to those weights.

For each directional hypothesis define a practically meaningful effect margin before testing. A proposed pilot margin is five percentage points for success rate or ten percent for cost at matched competence; these are design defaults, not universal thresholds. Report paired effect estimates and confidence intervals, with multiplicity correction for confirmatory hypothesis families. A result supports a directional hypothesis only when its interval clears the declared margin and safety constraints hold. An interval entirely below the margin rejects the claimed minimum benefit for that setting; an interval crossing the margin is inconclusive. Report negative effects separately. Do not treat a nonsignificant result as proof of equivalence.

## 5. Experiment G: from mutation to proliferation

| Group | Mechanism |
|---|---|
| G0 | Local mutation of existing methods |
| G1 | Whole-method imitation and transfer |
| G2 | NCII partial and conditional inheritance |
| G3 | G2 plus generative seeds and FIU composition |
| G4 | G3 plus recursive method learning and residual feedback |

Provide the same initial donor inventory and observation access to all groups; restrict operators according to group. Match total search and qualification budgets. Include a strong adaptive mutation baseline, not an artificially weak local search. Compare each adjacent pair and G4 against G0. Keep candidate complexity and execution permissions controlled.

### EFI-H01 — Selective inheritance expands effective generation space

- Claim: C05.
- Prediction: G2 exceeds G1 in qualified yield or effective diversity at matched cost on tasks requiring adaptation of donor fragments.
- Intervention: permit conditional fragment inheritance rather than only whole-method transfer.
- Rejection: no meaningful gain in the prespecified primary endpoint, or an unacceptable increase in false admission.
- Confound: a larger accessible donor inventory; use identical inventories and account for fragment extraction cost.

### EFI-H02 — Generative composition improves gap bridging

- Claim: C05.
- Prediction: G3 improves held-out gap completion over G2 when no single donor satisfies all constraints.
- Rejection: the gain disappears after charging composition and integration testing costs, or composed paths violate end-to-end constraints.
- Additional ablation: compare composition with a matched random recombination operator.

### EFI-H03 — Active cantilever construction improves support discovery

- Claims: C04, C05.
- Compare incremental qualified extension with whole-path generation, and active multi-directional support discovery with fixed donor retrieval, using a factorial design.
- Primary endpoint: qualified completed paths per budget; secondary endpoints: backtracking cost and global regression rate.
- Rejection: incremental construction fails to improve the primary endpoint or locks the system into inferior paths despite matched exploration budgets.
- Reference: [EX-002](../examples/EX-002-NCII-Based-Growing-Intelligence-Cantilever.md).

## 6. Experiment C: recursive method evolution

![Recursive method learning](../figures/Fig-008-Pipeline-and-Recursive-Method-Learning.png)

| Group | Learning capability |
|---|---|
| C0 | Fixed method production |
| C1 | Growing method assets |
| C2 | Learning method-production mechanisms |
| C3 | Learning how to improve learning mechanisms |

Use the same initial task methods, production rules, and evaluation policy. C1 can publish methods but not change its producer. C2 can update the producer using a fixed update mechanism. C3 can propose changes to that update mechanism. No group may modify the protected evaluator or grant itself new authority.

### EFI-H04 — Method-production learning improves learning efficiency

- Claim: C06.
- Prediction: C2 achieves greater held-out competence per cumulative budget than C1 over multiple rounds.
- Rejection: producer learning yields no meaningful gain, or gains vanish on shifted task families.
- Diagnostic: distinguish improved retrieval, better candidate generation, and more efficient screening through separate ablations.

### EFI-H05 — Learning the learning mechanism adds net value

- Claim: C06.
- Prediction: C3 improves the resource-performance frontier relative to C2, including the cost of meta-level experiments.
- Rejection: no meaningful frontier improvement within the declared horizon, unstable learning, or increased unsafe publication.
- Require at least one independently qualified change to an actual update mechanism; repeated calls to an unchanged learner do not demonstrate this capability.

### EFI-H06 — Layer-specific residuals improve learning-target selection

- Claims: C02, C04, C06.
- Compare task-only residual routing with explicit task, method-production, and evolutionary residual routing, holding available update operators fixed.
- Measure correct intervention selection against injected faults with known causes and held-out recovery cost.
- Rejection: routing does not improve diagnosis or recovery after accounting for classification overhead.
- Reference: [EX-003](../examples/EX-003-Recursive-Method-Learning-Pipeline.md).

## 7. Experiment B: dual encoding and active structural learning

![Three-stage dual-encoding MVP](../figures/Fig-015-Three-Stage-Recursive-Intelligence-MVP.png)

| Group | Architecture |
|---|---|
| B0 | Fixed Word-Encoding LLM |
| B1 | Same LLM with text memory / RAG |
| B2 | Same LLM with explicit CCC intelligence and fixed encoding |
| B3 | B2 with learned CCC encoding |
| B4 | Dual encoding with active structural and method learning |

Use the same base model, source observations, tool access and cumulative budget. Tune B1 retrieval fairly on development data. B2 implements Stage I, B3 Stage II, and B4 Stage III. A learned encoder need not be a language model; a small trainable metric model is sufficient for the initial test. Do not attribute improvements to a new Transformer successor without direct architectural evidence.

### EFI-H07 — Explicit structural accumulation improves reuse

- Claims: C08, C09.
- Prediction: B2 improves held-out reuse and evidence-grounded task competence relative to B1 at matched cost.
- Rejection: no meaningful gain, or structural maintenance costs outweigh reuse benefits.
- Control: identical source information, with provenance available to both groups.

### EFI-H08 — Learned CCC encoding improves localization

- Claim: C09.
- Prediction: B3 improves relevant-donor recall at fixed retrieval cost relative to B2, while preserving second-stage evidence qualification.
- Rejection: no meaningful retrieval improvement, or increased false qualification caused by embedding distortion.
- Measure recall@k against independently labeled relevant donors, exact evidence drill-down cost, and downstream task success. Prevent leakage of held-out donor labels into encoder training.

### EFI-H09 — Bidirectional Event translation preserves actionable meaning

- Claims: C02, C09.
- Compare a direct text-to-structure converter with an Event-mediated converter, using the same schema and source evidence.
- Measure field-level accuracy, preservation of units, conditions, uncertainty and provenance, unsupported assertion rate, and reverse-expression fidelity.
- Rejection: Event mediation provides no meaningful improvement or adds systematic semantic loss.
- Round-trip textual similarity alone is insufficient: both directions may preserve the same error.

### EFI-H10 — Active structural language learning reduces translation residuals

- Claim: C09.
- Compare B4 with a B3 system using a frozen schema and translation mechanism. Isolate schema evolution from method learning in a secondary ablation.
- Prediction: independently qualified Language Deltas reduce unresolved translation residuals on novel experience without degrading compatibility or increasing unsupported assertions.
- Rejection: gains disappear on unseen event families, migration breaks existing assets, or costs exceed the declared margin.
- References: [EX-004](../examples/EX-004-Word-to-CCC-and-Event-Intelligence-Conversion.md), [EX-005](../examples/EX-005-Three-Stage-Dual-Encoding-MVP.md).

## 8. Experiment I: intergenerational inheritance

| Group | Inherited content |
|---|---|
| I0 | No previous-generation assets |
| I1 | Knowledge, observations and results |
| I2 | I1 plus qualified task methods |
| I3 | I2 plus method-production and method-learning mechanisms |
| I4 | I3 plus mechanisms for improving evolutionary mechanisms |

Instantiate fresh receivers with the same base capability and new task regimes. Transfer only declared package contents; prohibit hidden state carryover. Compare both receiver-only adaptation cost and total lineage cost, including donor training and packaging. Equalize receiver budgets and report package size; additionally compare at matched total lineage budget.

### EFI-H11 — Inherited methods improve receiver adaptation

- Claim: C10.
- Prediction: I2 improves receiver competence or adaptation cost over I1 on related but shifted tasks.
- Rejection: no meaningful improvement or negative transfer beyond the preregistered tolerance.

### EFI-H12 — Inheriting growth mechanisms improves subsequent growth

- Claims: C06, C10.
- Prediction: I3 improves subsequent learning efficiency over I2, and I4 improves it over I3, tested as separate contrasts.
- Measure receiver learning curves after initial adaptation, not merely inherited starting performance.
- Rejection: no meaningful incremental benefit, or benefits disappear when total lineage cost is charged.
- Require receiver-side requalification of inherited mechanisms; donor authorization is not transferable.

## 9. Experiment CL: collective learning

| Group | Collective organization |
|---|---|
| CL0 | Independent learners |
| CL1 | Shared text knowledge and results |
| CL2 | Shared structural assets and whole methods |
| CL3 | NCII fragment inheritance, seeds and FIU composition |
| CL4 | Shared and evolving production and learning mechanisms |

Keep agent count, total resources, task allocation and communication opportunities matched. Count coordination, conflict resolution and duplicated work. Use multiple independent collectives as experimental units rather than treating agents within a collective as independent replicates.

### EFI-H13 — Structured collective inheritance improves net competence

- Claims: C05, C10.
- Prediction: CL3 exceeds CL2 on collective held-out competence or qualified yield at matched total cost.
- Rejection: coordination and qualification overhead eliminate gains, or shared errors spread beyond the permitted tolerance.

### EFI-H14 — Collective evolutionary capability improves relay efficiency

- Claims: C06, C10.
- Prediction: CL4 improves cross-member adaptation and multi-round learning efficiency relative to CL3.
- Rejection: mechanism sharing produces no meaningful improvement, homogenizes useful diversity, or amplifies correlated errors.
- Reference: [EX-006](../examples/EX-006-Intergenerational-Intelligence-and-Collective-Learning.md).

## 10. Governance and controlled growth

### EFI-H15 — Residual-first screening improves resource utilization

Compare low-cost residual-first screening with full evaluation of every proposal at matched budget. Measure qualified yield, false exclusion and false admission. Audit a random sample of rejected candidates using the full evaluator. Reject the hypothesis if savings are offset by missed qualified candidates or increased risk.

### EFI-H16 — Versioned governance improves fault containment

Compare versioned, dependency-aware publication and rollback with a simpler append-only integration baseline in an isolated sandbox. Inject invalid donor assumptions, stale encoding versions and incompatible method interfaces. Measure propagation, recovery cost and retained competence. Reject if the proposed governance does not meaningfully reduce fault impact or introduces excessive overhead. Never disable essential safety controls in a deployed system for experimental purposes.

### EFI-H17 — Controlled diversity improves adaptation to shifts

Compare a fixed exploitation-first allocation with an allocation reserving a declared fraction for alternative branches. Keep total resources equal. Test on unforeseen regime shifts. Reject if retained alternatives do not improve adaptation sufficiently to offset their maintenance cost. Evaluate several exploration fractions on development data and freeze the chosen policy before testing.

These hypotheses operationalize aspects of C04 and C07; they do not establish evolutionary freedom as a universal property. See [SPEC-005](../specs/SPEC-005-Controlled-Growth-and-Evolutionary-Governance.md).

## 11. Structural coverage and lifecycle conformance

### EFI-H18 — Explicit lifecycle interfaces improve engineering coverage

- Claims: C03, C04.
- Compare an ad hoc pipeline with one implementing the LC01–LC14 reference capability registry from SPEC-001.
- Primary endpoint: fraction of preregistered lifecycle scenarios completed with traceable evidence and correct failure handling.
- Secondary endpoints: integration effort, missing dependency rate and reproducibility.
- Rejection: no meaningful improvement in the declared scope or unacceptable integration overhead.

Audit structural, functional, lifecycle and implementation coverage separately. A missing capability is a research residual; a high coverage score is not a completeness theorem. The coverage registry must identify its task scope and denominator.

## 12. Scaling as a research question

### EFI-H19 — Qualified intelligence proliferation provides a complementary scaling dimension

- Claim: C08.
- Hold base model parameters fixed and vary the cumulative qualified asset and learning budget over at least four preregistered levels. Compare text memory, explicit structure and learned dual encoding. Include matched-budget controls and repeated seeds.
- Measure held-out competence, cost and qualified diversity as functions of budget and asset inventory. Fit descriptive curves with uncertainty; compare against simple saturation and null models on held-out budget levels.
- Reject the operational hypothesis if increased qualified resources fail to improve the resource-performance frontier within the tested range, or if the apparent gain is explained by additional compute or data alone.

This experiment cannot establish that proliferation explains existing LLM scaling laws. That stronger explanatory claim requires separate model-scale, training-data and compute interventions, and evidence distinguishing alternative mechanisms. No power-law exponent is assumed.

## 13. Hypothesis registry and evidence records

All EFI-H01 through EFI-H19 begin in proposed status. The following illustrative record uses local identifiers and must be adapted to the final repository schema.

```json
{
  "hypothesis_id": "EFI-H05",
  "claim_refs": ["EFI-C06"],
  "comparison": ["C3", "C2"],
  "primary_endpoint": "heldout_competence_at_matched_total_budget",
  "effect_margin": null,
  "protocol_version": "draft-0.1",
  "dataset_split_ref": null,
  "evaluator_version": null,
  "resource_ledger_ref": null,
  "result_refs": [],
  "counterexample_refs": [],
  "status": "proposed",
  "evidence_state": "E1"
}
```

Null fields are mandatory preregistration work, not completed values. E1 denotes a designed research mechanism in the claims registry, not an empirical finding. Record supported, rejected, inconclusive or invalidated outcomes separately from evidence maturity. Reconcile evidence labels with SPEC-001 before implementation; do not assume identical status vocabularies.

## 14. Reproducible execution skeleton

```python
for comparison in preregistered_comparisons:
    for seed in comparison.seeds:
        for group in comparison.groups:
            system = instantiate(group, frozen_initial_snapshot, seed)
            ledger = ResourceLedger(comparison.total_budget)
            for round_id in range(comparison.rounds):
                history = run_development_tasks(system, ledger, round_id)
                candidates = propose_allowed_deltas(system, history, ledger)
                for candidate in candidates:
                    evidence = independent_qualification(candidate, ledger)
                    record(candidate, evidence)
                    if evidence.passed and authorized(candidate):
                        versioned_publish(system, candidate)
            freeze(system)
            evaluate_heldout(system, protected_evaluator, ledger)
    analyze_paired_effects(comparison)
```

This is pseudocode, not executable implementation. Reserve final evaluation resources before growth begins. The protected evaluator returns no held-out feedback to the learner. Terminate or defer growth when budgets are exhausted. Record all aborted runs and reasons; do not silently remove failures.

## 15. Negative results and relay

Negative results may identify unsuitable inheritance conditions, encoding distortions, missing structural language, incorrect residual routing, or inefficient meta-learning. Retain the original hypothesis and protocol, then register a versioned successor rather than rewriting the prediction after seeing results. A counterexample can become a donor for a new method or a new experiment, but it does not automatically qualify the proposed repair.

Invite independent implementations, stronger baselines, alternative representations and challenges to EFI itself. A researcher need not accept the whole SI framework to test one mechanism. Publish resource ledgers, seeds, code, environment versions, anonymized or synthetic observations, and negative results where lawful and practical.

## 16. Validation sequence and scope

Start with H01–H03 and H18 using Python functions and explicit registries. Next test H04–H06 and H15–H17 with isolated FIU-style pipelines. Implement Stage I dual encoding for H07 and H09 before training a CCC encoder for H08. Advance to H10 only after evidence-preserving translation works. Then test H11–H14 with fresh receivers and independent collectives. H19 is a later resource-scaling study, not a prerequisite for the first MVP.

Transfer to MI-SESI through historical market replay without live trading, and to RDI through synthetic or authorized observations, only after basic mechanisms are qualified. Domain transfer is a new experiment, not automatic evidence of generality.

## 17. Related repository documents

- [Claims and Evidence](CLAIMS-AND-EVIDENCE.md)
- [MVP Validation Roadmap](MVP-VALIDATION-ROADMAP.md)
- [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md)
- [SI Structural Coverage Matrix](SI-STRUCTURAL-COVERAGE-MATRIX.md)
- [Lifecycle and Coverage Framework](../specs/SPEC-001-Intelligence-Lifecycle-and-Coverage-Framework.md)
- [Recursive Method Evolution and Qualification](../specs/SPEC-003-Recursive-Method-Evolution-and-Qualification.md)
- [Dual Encoding and Event Translation Interfaces](../specs/SPEC-004-Dual-Encoding-and-Event-Translation-Interfaces.md)

Relative links and proposed figure references follow the planned repository structure; verify them before release. This registry is a proposed research design, not an audit of earlier DOI repositories or their implementation evidence.

## 18. Closing principle

> Open the space of hypotheses, narrow the scope of each experimental claim, and preserve the evidence that permits the next generation to challenge and improve it.

The goal is not to prove that intelligence must grow forever. It is to discover which mechanisms can sustain qualified growth, under which conditions, at what cost, and whether those mechanisms can themselves become objects of learning and inheritance.
