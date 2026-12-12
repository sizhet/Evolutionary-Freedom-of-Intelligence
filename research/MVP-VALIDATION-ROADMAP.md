# MVP Validation Roadmap

## Evolutionary Freedom of Intelligence (EFI)
### From Minimal Structural Intelligence to Recursively Evolving Dual-Encoding Systems

**Version:** v0.1.0  
**Date:** 2026-12-12  
**Status:** Proposed engineering roadmap; experiments not yet executed  
**Research type:** Open Research Relay / Bottom-Up MVP Validation

![Three-stage recursive intelligence MVP](../figures/Fig-015-Three-Stage-Recursive-Intelligence-MVP.png)

## 1. Purpose and research boundary

EFI proposes that structural coverage, selective inheritance, intelligence proliferation, and recursive method learning may support increasingly open-ended intelligence evolution. This roadmap converts that proposition into bounded, independently evaluable engineering work.

The objective is not to demonstrate unlimited intelligence growth, establish mathematical completeness, prove consciousness, or predict a successor to the Transformer. It is to determine which mechanisms improve qualified competence, under which conditions, at what cumulative cost, and whether the mechanisms responsible for improvement can themselves be learned and inherited.

A successful small experiment establishes a local capability, not the entire EFI thesis. A negative experiment is a valuable residual, not a reason to suppress evidence.

## 2. Two coupled engineering tracks

| Track | Initial implementation | Subsequent learning target |
|---|---|---|
| A — Intelligence Growth Engineering | Explicit NCII donor retrieval, seed construction, FIU execution | Method production and learning mechanisms |
| B — Dual-Encoding Intelligence Engineering | Fixed Word-Encoding LLM, Event Language, explicit CCC engine | CCC encoding, translation, structural languages and their evolution |

Both tracks share evidence storage, qualification, versioning, resource accounting and residual localization. Track A can begin without an LLM; Track B can begin without training a new model. Their integration is a later experiment, not a prerequisite for initial progress.

The three dual-encoding stages remain consistent with EX-005: external structural intelligence, learned dual encoding, and recursive intelligence evolution. The validation waves below are finer-grained engineering work packages, not replacement stage definitions.

## 3. Minimum experimental substrate

Use Python, JSON or JSONL, SQLite, deterministic synthetic task generators, a versioned asset registry and an independent evaluator. Add a fixed LLM adapter only when language translation is required. A learned encoder may initially be a small metric-learning model rather than a language model.

Suggested implementation layout (not yet implemented):

```text
implementation/
  mvp/
    tasks/          # generators, public development fixtures
    assets/         # CCC, Link, SOS, Method, FIU and EMA records
    events/         # event schemas and translation adapters
    growth/         # donor retrieval, seeds and candidate composition
    encoding/       # fixed and learned encoders
    control/        # budgets, qualification and publication
    relay/          # export/import and receiver qualification
    experiments/   # G, C, B, I and CL configurations
    tests/          # contracts, failures and rollback
    reports/        # manifests, measurements and negative results
```

The evaluator must not be writable by a candidate. Test seeds and final evaluation data are held outside the growth process. Execution is sandboxed, with no live trading, uncontrolled external actions or automatic expansion of permissions.

## 4. Shared task families and experimental protocol

Begin with the four synthetic search families in EX-001: smooth single basin, multiple basins, narrow optimum and noisy observation. Use a finite grid with known latent objective values for the evaluator. Randomize centers, widths, amplitudes, noise and initial positions across task instances. Do not reveal latent objectives to the tested systems.

Add held-out combinations and a shifted task distribution for transfer evaluation. For Event Language, create paired observations, narratives, structured reference records and deliberately ambiguous or contradictory descriptions. For collective learning, partition experience across independent workers and successive generations.

A suggested pilot uses 20 paired task seeds per family and five independent experimental runs. These are debugging and variance-estimation parameters, not a powered confirmatory sample size. Use pilot variance and a predefined smallest meaningful effect to determine confirmatory sample sizes. Freeze the final evaluation protocol before testing.

Match initial assets, available information, tool permissions, task instances and cumulative resource ceilings across groups. Charge donor search, failed proposals, training, annotation, translation, inference, evaluation and communication. Report shared setup costs and amortized costs separately. Avoid selecting favorable seeds or retrospectively changing primary metrics.

## 5. Wave 0 — Contracts, evidence and governance

**Objective:** Establish a trustworthy minimum substrate before claiming intelligence growth.

Implement the lifecycle registry from SPEC-001, the asset and inheritance records from SPEC-002, and the governance controls from SPEC-005. Test missing evidence, incompatible schema versions, exhausted budgets, dependency revocation, unauthorized publication and rollback. Record both positive and negative test cases.

**Deliverables:** versioned schemas, immutable source references, budget ledger, candidate state machine, independent evaluator, test fixtures and reproducible run manifest.

**Gate V0:** all predefined critical authorization and evidence-preservation tests pass; budget exhaustion stops new work; a deliberately invalid candidate cannot publish; rollback restores the previous active version and records affected dependencies. A pass is limited to the tested failure model.

**Research mapping:** EFI-C03/C04; H16/H18; R01/R02/R15.

## 6. Wave 1 — From mutation to intelligence proliferation

Implement EX-001 and EX-002 using a fixed donor library containing restart, coarse probing, refinement, repeated measurement, uncertainty comparison and scheduling fragments. Store applicability conditions and counterexamples with each fragment.

| Group | Enabled mechanism |
|---|---|
| G0 | Local mutation |
| G1 | Whole-method imitation and transfer |
| G2 | NCII partial and conditional inheritance |
| G3 | Generative seeds and FIU composition |
| G4 | Recursive method learning and residual feedback |

Initially run G0–G3; defer full G4 until Wave 3. Compare equal-budget qualified solution yield, simple regret, transfer success, false exclusion and proposal redundancy. Include a strong tuned mutation baseline, not an artificially weak comparator.

For the cantilever experiment, compare incremental construction with whole-path generation and fixed retrieval with active support discovery. Every local extension must pass both local checks and end-to-end integration checks. Retain failed extensions and discovered support as distinct evidence objects.

**Gate V1:** reproducible execution of all enabled groups; at least one independently qualified inheritance and composition trace; complete cost accounting; no invalid promotion in the predefined tests. A superiority claim requires confirmatory comparative evidence, not merely passing this implementation gate.

**Mapping:** H01–H03/H15/H17; R03–R05/R16.

## 7. Wave 2 — Stage I: external structural intelligence

Implement EX-004 and the first stage of EX-005. Connect a fixed Word-Encoding LLM to a structured event adapter and an explicit CCC engine. Store raw observations separately from extracted claims and proposed methods.

The minimum Event Record carries observation, context, action, outcome, evidence, provenance and residual references. Unknown fields remain unknown. Do not infer causal relationships or universal applicability from a single successful trial.

Compare B0 (fixed LLM), B1 (LLM plus text memory/RAG) and B2 (LLM plus explicit CCC intelligence). Give B1 and B2 equivalent source experience and retrieval budgets. Use two-stage localization: approximate encoding-assisted retrieval followed by exact structural and evidence checks.

**Gate V2:** forward and reverse translation can be traced to source evidence; unsupported assertions are flagged; missing attributes are not silently invented; qualified assets can be retrieved and reused on a held-out task. Report field-level accuracy, evidence coverage, contradiction retention, retrieval recall and end-task performance.

**Mapping:** H07/H09; R08. This is Stage I of the dual-encoding roadmap.

## 8. Wave 3 — Recursive method-learning pipeline

Implement EX-003 and complete G4. Separate task residuals, method-production residuals and evolutionary residuals. A mother FIU orchestrates child FIUs for localization, donor selection, generation, probing and evaluation. Store intermediate results with context and version dependencies.

| Group | Learning capability |
|---|---|
| C0 | Fixed method production |
| C1 | Growing method assets |
| C2 | Learning method-production mechanisms |
| C3 | Learning how learning mechanisms evolve |

Start with a small finite menu of producer policies and update policies. For example, a producer may choose between restart-first and refinement-first strategies; an updater may learn when to allocate exploratory trials. A candidate updater is an Evolutionary Mechanism Asset (EMA), not an authority to change its own evaluation criteria.

Use repeated development rounds followed by held-out task-family evaluation. Compare C2 against C1 and C3 against C2 under the same cumulative budget. Separate one-time learning costs from subsequent reuse savings. Measure time to competence, qualified method yield and regression frequency.

**Gate V3:** demonstrate a reproducible mechanism-delta proposal, independent evaluation, versioned promotion or rejection, and rollback. C3 is not required to outperform C2 to complete the experiment; if it fails, retain the simpler mechanism and register the residual.

**Mapping:** H04–H06; R06/R07/R15.

## 9. Wave 4 — Stage II: learned dual encoding

Train a small CCC encoder using qualified structural examples and explicit positive/negative relevance labels. Partition training and evaluation by task family, lineage and time where applicable to avoid near-duplicate leakage. Compare learned encoding with fixed metric features, exact search and text retrieval.

B3 adds learned CCC encoding to B2. Keep the original CCC records, evidence and perspective metadata available. Approximate neighbors are candidates, not inheritance qualifications. Measure retrieval recall at fixed candidate budget, distortion, latency, downstream reuse and total training/inference cost.

Investigate active structural discovery through a controlled language delta: replace an ambiguous flat-region flag with explicit observation span, resolution and uncertainty fields. Test whether the new schema improves held-out translation and task decisions without breaking prior records. Preserve versioned adapters and reject incompatible migrations.

**Gate V4:** reproducible training and evaluation; source drill-down preserved; schema migration and rollback tested. Advance the learned encoder only if predefined benefit and non-regression criteria are met. A fixed encoder remains a legitimate outcome.

**Mapping:** H08/H10; R09/R10. This is Stage II, not a claim that a full CCC-Encoding LLM has been built.

## 10. Wave 5 — Stage III: integrated recursive intelligence evolution

![From natural irrigation to recursive intelligence engineering](../figures/Fig-017-From-Natural-Irrigation-to-Recursive-Intelligence-Engineering.png)

Integrate qualified components from both tracks. B4 adds active structural and method learning to B3. Candidate changes may target CCC encoding, Event translation, donor selection, FIU composition or mechanism-update policies. Change one component at a time before testing interactions.

Run B0–B4 comparisons and nested C0–C3 ablations where technically meaningful. Use a fixed base Word-Encoding model for the main comparison. A separate scaling study may vary model size, data and compute factorially; it must not confuse asset growth with parameter scaling.

**Gate V5:** complete an end-to-end growth transaction in which an observed residual triggers a candidate mechanism change, independent evaluation, authorized integration and subsequent held-out execution. Verify resource limits, rollback and protected governance. Report whether net competence improves, remains unchanged or declines.

**Mapping:** H05/H10/H19; R11/R12/R15/R17. Stage III is an experimental architecture, not evidence of autonomous unbounded evolution.

## 11. Wave 6 — Intergenerational and collective intelligence

Implement EX-006 with isolated receiver instances and versioned relay packages. Transfer only permitted assets and evidence; reset private state between generations. The receiver must requalify inherited assets for its own environment.

| Group | Inheritance condition |
|---|---|
| I0 | Independent learning |
| I1 | Knowledge and experience |
| I2 | Qualified task methods |
| I3 | Method-production and learning mechanisms |
| I4 | Mechanisms for improving evolutionary mechanisms |

| Group | Collective organization |
|---|---|
| CL0 | Independent workers |
| CL1 | Shared text and results |
| CL2 | Shared structural assets and whole methods |
| CL3 | Selective inheritance, seeds and FIU composition |
| CL4 | Shared and evolving production/learning mechanisms |

Use at least four simulated generations for a pilot, with changed task distributions and independent receiver evaluation. Match aggregate worker compute, not merely per-worker compute. Charge communication, reconciliation, package validation and failed imports. Include a deliberately incompatible donor and a revoked dependency.

**Gate V6:** a receiver imports, evaluates, selectively inherits and exports a traceable package; incompatible assets are quarantined; no execution authority is inherited implicitly. Compare receiver adaptation cost and competence across I and CL groups before making collective-growth claims.

**Mapping:** H11–H14; R13/R14/R18.

## 12. Wave 7 — Cross-domain capstone relay

After local mechanisms are reproducible, investigate transfer to two larger SI application directions:

- **MI-SESI — Market Informetrics and Structural Intelligence:** historical market replay, event and trajectory organization, curve normalization, method qualification and adaptation. Use chronological splits, point-in-time data, transaction-cost assumptions and leakage checks. No live trading is required or authorized by this roadmap.
- **RDI — Residual and Directional Intelligence:** synthetic or authorized geospatial observations, residual localization, directional search, active observation and method transfer. Preserve measurement uncertainty, spatial holdouts and provenance. Do not claim mineral discovery from synthetic results.

Transfer the interfaces and qualified methods where appropriate, not the assumption that every mechanism generalizes. Domain experts must define domain-specific evaluation and operational constraints. Capstone work is optional for initial EFI MVP conformance.

## 13. Metrics and qualification rules

| Metric | Operational definition |
|---|---|
| Qualified solution rate | Accepted held-out solutions / attempted tasks |
| Simple regret | Latent objective at returned point minus latent optimum (minimization) |
| Qualified yield | Distinct qualified candidate deltas per cumulative resource unit |
| Transfer gain | Paired receiver performance difference at matched budget |
| False exclusion | Fraction of independently viable candidates rejected by screening, estimated on an audited sample |
| Evidence fidelity | Correctly preserved required facts and provenance, with unsupported claims counted separately |
| Recovery | Time and cost to restore a qualified version after injected failure |
| Net competence | Performance at matched total cost, plus resource-performance frontier; no arbitrary universal scalar |

Report paired effect sizes and confidence intervals, per-family results, failure rates and resource-performance curves. Predefine primary endpoints and multiplicity handling. A suggested pilot target is a five-percentage-point improvement in qualified success at matched budget, but this is not a universal admission threshold. Confirmatory thresholds must be justified by task costs and pilot variability before final evaluation.

A hypothesis is supported only within its registered scope when the prespecified effect and non-regression criteria are met. An interval that excludes the minimum meaningful benefit can reject that scoped benefit claim; insufficient precision is inconclusive. Critical governance violations block publication regardless of performance. Keep implementation conformance distinct from comparative superiority.

## 14. Resource accounting and reproducibility

Record objective calls, tokens, wall time, accelerator/CPU time, storage, human annotation and evaluation effort, communication and external service cost. Use separate ceilings for non-interchangeable resources or publish an explicit cost conversion. Include failed trials and all meta-learning overhead. Report cold-start and amortized performance separately.

Every run must preserve a manifest such as:

```json
{
  "run_id": "pilot-C3-001",
  "protocol_version": "0.1.0",
  "group": "C3",
  "task_split_ref": "heldout-manifest-v1",
  "seed": 42,
  "base_model_ref": null,
  "asset_snapshot_ref": "assets-v0",
  "policy_ref": "protected-policy-v1",
  "budget": {"objective_calls": 10000},
  "status": "planned",
  "result_ref": null,
  "counterexample_refs": []
}
```

This is an illustrative record, not an executed run. The objective-call ceiling is a pilot placeholder; actual budgets must cover every applicable resource. Publish code revisions, environment locks, model identifiers, dataset hashes where permitted, evaluator versions and aggregate results. Never publish private data or hidden test material that would invalidate subsequent evaluation.

## 15. Hypothesis and residual coverage matrix

| Wave | Primary hypotheses | Primary residuals | Example |
|---|---|---|---|
| 0 | H16, H18 | R01, R02, R15 | All |
| 1 | H01–H03, H15, H17 | R03–R05, R16 | EX-001/002 |
| 2 | H07, H09 | R08 | EX-004/005 |
| 3 | H04–H06 | R06, R07 | EX-003 |
| 4 | H08, H10 | R09, R10 | EX-004/005 |
| 5 | H05, H10, H19 | R11, R12, R17 | EX-003/005 |
| 6 | H11–H14 | R13, R14, R18 | EX-006 |
| 7 | Transfer replications | Domain-specific residuals | Capstone relay |

All identifiers refer to the EFI research registries. H19 tests a complementary scaling dimension, not a proof of existing LLM scaling laws. R17 remains open even if all finite experiments succeed.

## 16. Execution, branching and evidence promotion

```text
for wave in dependency_order:
    freeze_protocol_and_protected_policy()
    implement_minimum_contracts()
    run_failure_tests()
    if critical_contract_failure:
        register_residual_and_block_promotion()
        continue_independent_work_only()
    run_pilot_and_estimate_variance()
    preregister_confirmatory_protocol()
    evaluate_on_heldout_instances()
    publish_results_including_negative_results()
    if independently_authorized_and_qualified:
        integrate_versioned_delta()
    else:
        retain_baseline_and_candidate_evidence()
    export_relay_package()
```

Wave 0 precedes publication in all tracks. Waves 1 and 2 can proceed in parallel after shared contracts; Wave 3 depends on growth primitives; Wave 4 depends on sufficient qualified structural data; Wave 5 integrates qualified components. Wave 6 may start with simple packages before Wave 5, but full I4/CL4 evaluation requires appropriate mechanism assets.

Use E0 (articulated), E1 (designed), E2 (demonstrated), E3 (compared), E4 (replicated) from CLAIMS-AND-EVIDENCE as claim-level evidence labels. These do not replace asset-level publication states. A negative comparison can be E3-quality evidence without supporting the hypothesis. Record scope, direction and uncertainty separately.

## 17. Minimum viable relay and completion criteria

A useful first relay can implement only Wave 0 plus one G0–G2 comparison, or Wave 0 plus one Word-to-Event-to-CCC round trip. It need not adopt the entire EFI framework. A complete first research release should include executable fixtures, reproducible manifests, failure cases, resource logs and a clear distinction between implemented and proposed mechanisms.

Suggested priority: P0 shared contracts, inheritance and event fidelity; P1 recursive learning and learned encoding; P2 integrated evolution, cross-generational scaling and capstones. These priorities are engineering sequencing proposals, not estimates of scientific importance or calendar commitments.

A relay package includes the question, baseline, implementation revision, evidence, negative results, scope, costs, dependencies, license and remaining residuals. The receiver may challenge or replace any mechanism while preserving the evidence trail. Independent replication is encouraged before broader claims are promoted.

## 18. Conclusion and related documents

The roadmap begins with explicit, bounded mechanisms and asks whether each can become a qualified resource for the next stage. It deliberately allows a simpler architecture to remain superior, a proposed mechanism to fail, and a research branch to be redirected.

> Build the smallest qualified intelligence-growth loop. Learn from its residuals. Preserve the mechanisms that genuinely improve it. Then investigate whether those mechanisms can themselves become objects of learning and inheritance.

The engineering objective is not maximum recursion. It is sustainable, qualified growth with open alternatives and independently governed integration.

### Related EFI documents

- [Claims and Evidence](CLAIMS-AND-EVIDENCE.md)
- [Testable Hypotheses](TESTABLE-HYPOTHESES.md)
- [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md)
- [Lifecycle and Coverage Framework](../specs/SPEC-001-Intelligence-Lifecycle-and-Coverage-Framework.md)
- [Seed and Inheritance Interfaces](../specs/SPEC-002-Intelligence-Seed-and-Inheritance-Interfaces.md)
- [Recursive Method Evolution](../specs/SPEC-003-Recursive-Method-Evolution-and-Qualification.md)
- [Dual Encoding and Event Translation](../specs/SPEC-004-Dual-Encoding-and-Event-Translation-Interfaces.md)
- [Controlled Growth and Governance](../specs/SPEC-005-Controlled-Growth-and-Evolutionary-Governance.md)
- [Three-Stage Dual-Encoding MVP](../examples/EX-005-Three-Stage-Dual-Encoding-MVP.md)
- [Intergenerational Intelligence](../examples/EX-006-Intergenerational-Intelligence-and-Collective-Learning.md)

**Release note:** All experiments, numerical pilot parameters, gates and implementation layouts in this document are proposals. No experimental results are asserted. Relative links follow the planned repository structure and require release-time verification. Compatibility with earlier SI repositories requires explicit interface review.
