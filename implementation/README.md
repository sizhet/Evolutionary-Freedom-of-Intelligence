# EFI Implementation

## From Structural Intelligence to Recursive Intelligence Growth Engineering

**Research series:** Evolutionary Freedom of Intelligence (EFI)  
**Version:** v0.1.0  
**Research inception:** 2026-12-12  
**Status:** Proposed implementation roadmap; no implementation or benchmark result is certified by this document.

![Three-stage recursive intelligence MVP](../figures/Fig-015-Three-Stage-Recursive-Intelligence-MVP.png)

*Figure 15. Conceptual implementation progression. The canonical stage definitions below govern implementation; reconcile any differences in figure labels before release.*

## 1. Purpose

This directory is the engineering entry point for EFI. Its purpose is to turn selected research propositions into small, reproducible experiments, rather than to implement the entire Structural Intelligence (SI) research program at once.

EFI investigates whether intelligence can accumulate qualified structures and methods, selectively inherit useful fragments, generate new methods, and eventually improve the mechanisms by which these methods are produced and learned.

The implementation strategy is Bottom-Up: establish a measurable task loop, expose its residuals, build a controlled growth loop, and only then investigate learning the growth mechanism itself. A failed hypothesis, a cheaper alternative, or a documented counterexample is a valuable engineering result.

Read [START-HERE](../START-HERE.md), [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md), and [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md) before choosing a work package.

## 2. Minimum engineering principles

- Preserve raw observations and provenance; derived encodings are not substitutes for evidence.
- Separate candidate generation, execution, qualification, and publication authority.
- Prefer residual localization and low-cost diagnostic probes before expensive exploration.
- Represent inheritance conditions explicitly; similarity is not sufficient evidence of transferability.
- Retain rejected candidates and counterexamples where useful and permitted.
- Version assets, interfaces, evaluation policies, and learned mechanisms independently.
- Bound compute, tool calls, recursion depth, storage, and external side effects.
- Measure held-out competence and total cost rather than asset count alone.
- Permit independent replacement of encoders, generators, evaluators, and organizational mechanisms.

A closed engineering loop does not imply a closed evolutionary space.

## 3. Three coupled engineering loops

| Loop | Input | Output | Qualification target |
|---|---|---|---|
| Functional | Task, context, existing assets | Action and observed outcome | Task performance and constraints |
| Growth | Residual, donors, budget | Candidate structural or method delta | Scoped improvement and compatibility |
| Meta-growth | Production history and learning residuals | Candidate learning-mechanism delta | Held-out improvement in growth efficiency or competence |

The functional loop must work independently of the growth loop. The growth loop must work with a fixed producer before the producer becomes a learning target. Meta-growth must not authorize its own publication or change its own evaluation policy without separate approval.

A proposed three-plane implementation separates execution, growth, and control responsibilities. This is an engineering view, not a replacement for the organizational taxonomies of earlier SI research.

## 4. Minimum implementation assets

| Asset | Responsibility |
|---|---|
| Event Record | Observation, context, action, outcome, evidence and residual references |
| Structural Asset | CCC, Link, SOS or other typed structural representation with provenance |
| Encoding Record | Versioned representation and link to original structural evidence |
| Donor Fragment | Reusable portion of an asset with applicability and inheritance conditions |
| Intelligence Seed | Candidate generative starting point, not an automatically qualified method |
| FIU | Composable flow with typed inputs, outputs, dependencies and execution conditions |
| Method Asset | Executable or interpretable procedure with qualification scope |
| Evolutionary Mechanism Asset (EMA) | Proposed role for a reusable mechanism that produces or improves methods or learning mechanisms |
| Growth Transaction | Proposed delta, lineage, budget, evidence, decision and rollback references |
| Residual Record | Unresolved mismatch, uncertainty, failure or opportunity |

These are proposed implementation roles. Reuse inherited SI definitions where available; do not introduce duplicate primitives merely to satisfy this table. Consult [GLOSSARY](../GLOSSARY.md) and the specifications for semantic boundaries.

## 5. Proposed implementation layout

The following tree is a target scaffold, not a claim that these modules already exist.

```text
implementation/
├── README.md
└── dual_encoding_mvp/
    ├── tasks.py
    ├── event_adapter.py
    ├── registry.py
    ├── fixed_encoder.py
    ├── learned_encoder.py
    ├── retrieval.py
    ├── fiu_pipeline.py
    ├── evaluator.py
    ├── governance.py
    ├── experiment_config.json
    ├── tests/
    └── results/
```

Start with Python, SQLite and JSON records, a deterministic task simulator, and a fixed feature index. A language-model adapter can be introduced without binding the experiment to a specific model vendor. A learned metric encoder may later use a suitable numerical learning framework. A second large language model is not a prerequisite for demonstrating the dual-encoding concept.

Keep raw traces, versioned derived assets, experiment configurations, and evaluation outputs separate. Avoid storing credentials, private prompts, or restricted datasets in the public repository.

## 6. First Bottom-Up experiment

Use the bounded one-dimensional search task family described in [EX-005](../examples/EX-005-Three-Stage-Dual-Encoding-MVP.md). The task is deliberately small enough to make method differences observable.

An agent chooses queries in x ∈ [0, 100] and attempts to minimize an unknown objective under a fixed oracle-call budget. Include smooth single-basin, multi-basin, narrow-optimum and noisy task families. The agent must not receive hidden objective parameters or the evaluation optimum.

Start with a fixed local-search method. Record failures caused by insufficient coverage, premature stopping, misleading local improvement or noisy observations. Retrieve donor fragments such as coarse probes, restart, refinement and repeated measurement. Construct a candidate FIU and evaluate it against the fixed baseline.

The first success criterion is not universal improvement. It is a reproducible, scoped example of a useful inherited or generated delta, with its cost, applicability conditions and failures preserved. A simple baseline may outperform the proposed mechanism on easy tasks.

Relevant examples: [EX-001](../examples/EX-001-From-Mutation-to-Intelligence-Proliferation.md), [EX-002](../examples/EX-002-NCII-Based-Growing-Intelligence-Cantilever.md), [EX-003](../examples/EX-003-Recursive-Method-Learning-Pipeline.md).

## 7. Three-stage dual-encoding MVP

### Stage I — External Structural Intelligence

Keep the Word-Encoding LLM fixed. Use an external structural engine to accumulate event records, CCC assets, links, methods and residuals. Implement fixed encoding, evidence drilldown, explicit retrieval and independent qualification. Test both directions of event translation, including uncertainty and information loss.

Admission to Stage II requires reproducible task execution, traceable evidence, versioned assets, meaningful baseline comparisons, and functioning rejection and rollback paths. No numerical advantage is presumed.

### Stage II — Learned Dual Encoding

Learn a CCC representation or metric from qualified structural examples and hard negatives. Compare it with fixed structural features and strong text retrieval. Preserve the original structural records and perform exact evidence-based checks after approximate localization.

Introduce shadow evaluation of candidate encoders, explicit translation residuals and versioned Language Deltas. Test on held-out task and donor lineages. Do not use evaluation answers to train retrieval or translation.

Admission to Stage III requires evidence that the learned component is useful within a declared scope and budget, or a documented reason to retain the fixed alternative. A failed encoder experiment must not block independent method-learning research.

### Stage III — Recursive Intelligence Evolution

Integrate NCII selective inheritance, intelligence seeds, composable FIUs and residual-driven method production. Learn candidate changes to the production mechanism from its history. Qualify those changes on independent tasks and monitor subsequent rounds for degradation.

Investigate whether the system can improve not only task methods but also method-production efficiency and the decision of when to invoke higher-order learning. Keep the evaluator and authorization policy protected from self-modification.

Stage III is a research hypothesis, not a demonstrated autonomous self-improving system.

See [EXT-001](../extensions/EXT-001-Post-Transformer-Dual-Encoding-and-Recursive-Intelligence-Evolution.md) and [SPEC-004](../specs/SPEC-004-Dual-Encoding-and-Event-Translation-Interfaces.md).

## 8. A minimum growth transaction

The following pseudocode is illustrative. Interface names must be reconciled with the corresponding specifications before implementation.

```python
observation = execute(task, active_method, task_budget)
residuals = localize_residuals(observation, registry)
donors = retrieve_donors(residuals, registry)
candidates = propose_deltas(residuals, donors, growth_budget)
for candidate in candidates:
    if not screen(candidate, policy):
        record_rejection(candidate)
        continue
    evidence = run_bounded_trials(candidate, development_tasks)
    decision = independent_qualify(candidate, evidence, policy)
    record_transaction(candidate, evidence, decision)
    if decision.authorized:
        publish_versioned_delta(candidate, decision)
```

Meta-growth follows the same transaction pattern, but targets the production mechanism and uses separate evaluation tasks and authorization. Publication is not automatic merely because a candidate was generated or executed successfully.

## 9. Specification-to-module mapping

| Specification | Implementation responsibility |
|---|---|
| [SPEC-001](../specs/SPEC-001-Intelligence-Lifecycle-and-Coverage-Framework.md) | Lifecycle contracts, coverage registry and evidence states |
| [SPEC-002](../specs/SPEC-002-Intelligence-Seed-and-Inheritance-Interfaces.md) | Donor localization, selective inheritance, seed generation and qualification |
| [SPEC-003](../specs/SPEC-003-Recursive-Method-Evolution-and-Qualification.md) | Learning residuals, mechanism deltas and meta-qualification |
| [SPEC-004](../specs/SPEC-004-Dual-Encoding-and-Event-Translation-Interfaces.md) | Event adapters, encoders, bidirectional translation and Language Deltas |
| [SPEC-005](../specs/SPEC-005-Controlled-Growth-and-Evolutionary-Governance.md) | Budgeting, authorization, publication, monitoring and rollback |

## 10. Comparative experiment families

| Family | Proposed comparison |
|---|---|
| G0–G4 | Local mutation; whole-method transfer; NCII partial inheritance; NCII plus seeds and pipeline; recursive learning plus residual feedback |
| B0–B4 | Word LLM; text memory/RAG; explicit CCC assets; learned CCC encoding; dual encoding plus active method learning |
| C0–C3 | Fixed generation; growing method assets; learning method generation; learning the learning mechanism |
| I0–I4 | Independent learning; knowledge inheritance; method inheritance; learning-mechanism inheritance; improvement of evolutionary mechanisms |
| CL0–CL4 | Independent systems; shared knowledge; shared structures and methods; fine-grained inheritance and FIUs; shared evolving production mechanisms |

These families are proposed ablations, not rankings. Match task distributions, starting assets, base models where relevant, external access and cumulative resource budgets. Report training, inference, oracle, retrieval, storage, annotation and validation costs separately. Compare with appropriate external baselines from [BASELINES-AND-RELATED-WORK](../research/BASELINES-AND-RELATED-WORK.md); G0 is not a proxy for all evolutionary computation.

## 11. Measurement and reproducibility

For the initial search benchmark, follow the proposed EX-005 configuration: 20 development, 20 validation and 40 final tasks per family, five seeds, ten learning rounds of eight new episodes each, and 40 oracle calls per episode. Keep learning and diagnostic-probe budgets explicit and separate. These are initial design parameters, not established statistical adequacy requirements; revise through a documented pilot before freezing final evaluation.

Measure simple regret, success at a preregistered tolerance, retrieval recall, unsupported structural claims, false exclusions, qualified candidate yield, transfer success, cost per useful delta, held-out competence across rounds, and recovery after distribution shift. Report uncertainty, failures, negative results and resource-performance trade-offs.

Freeze final test sets and evaluation policy before comparative runs. Store configuration, random seeds, software and model versions, dataset identifiers, raw traces or permitted references, and evaluation scripts. Do not select the best seed and present it as representative.

## 12. Failure fixtures and governance

Before enabling persistent growth, test fabricated evidence, contradictory events, lossy reverse translation, incompatible donor conditions, stale encodings, revoked assets, schema migration, recursive budget exhaustion and attempted self-authorization.

A failed candidate must not silently enter the active registry. A revoked donor must trigger dependency review. Rollback must restore a known compatible version and preserve the failed transaction history. If rollback cannot undo an external action, prohibit that action in the initial MVP.

Keep all early experiments in simulation or authorized offline environments. No live financial transactions, autonomous physical operations or unrestricted external tool use are required.

## 13. Work packages and integration order

| Package | Deliverable |
|---|---|
| W0 | Contracts, evidence registry, governance and test fixtures |
| W1 | Controlled proliferation and inheritance benchmark |
| W2 | External structural intelligence and event translation |
| W3 | Recursive method-learning pipeline |
| W4 | Learned dual encoding and localization comparison |
| W5 | Integrated recursive growth experiment |
| W6 | Intergenerational and collective learning experiments |
| W7 | Cross-domain capstone integration |

W1/W3 and W2/W4 can progress in parallel after shared contracts stabilize. W5 integrates qualified mechanisms from both tracks. W6 and W7 are subsequent research opportunities, not prerequisites for the first MVP. Consult the research roadmap for detailed gates and dependencies.

## 14. Cross-domain capstones

**MI-SESI — Market Informetrics and Structural Intelligence.** Explore historical event conversion, trajectory channels, market curve normalization and controlled method learning. Use historical replay, chronological splits, leakage controls and transaction-cost assumptions. Do not infer live profitability from simulation.

**RDI — Residual and Directional Intelligence.** Explore multi-perspective residual localization, directional guidance, active observation and cross-context inheritance using synthetic or authorized observations. Compare against established domain methods and account for observation cost and uncertainty.

These systems should inherit small qualified EFI mechanisms rather than depend on an unverified complete architecture.

## 15. Implementation relay

Contributors may implement one adapter, one baseline, one failure fixture, one encoder, one FIU, or one independent experiment. A useful contribution should identify the residual addressed, inherited assets, assumptions, implementation version, reproducibility instructions, evidence, limitations and next residual.

Suggested result package:

```text
results/<experiment-id>/
├── README.md
├── config.json
├── environment.txt
├── metrics.json
├── evidence-index.json
└── limitations.md
```

This layout is optional and may be adapted to the experiment. Do not publish restricted evidence or claim qualification beyond the tested scope. See [RELAY-INVITATION](../RELAY-INVITATION.md) and [relay/README.md](../relay/README.md).

## 16. Current status and next step

This README defines a proposed engineering scaffold. It does not certify executable modules, passing tests, benchmark results, a registered DOI, or an implemented recursive intelligence system. Repository paths refer to the planned v0.1.0 structure and should be checked against the final release tree.

The recommended first contribution is a deterministic task simulator, a fixed baseline, an event and residual registry, and a single independently qualified inheritance transaction. Only after that loop is observable should the system learn how to improve it.

![Intelligence irrigation analogy](../figures/Fig-017-From-Natural-Irrigation-to-Recursive-Intelligence-Engineering.png)

*Figure 17. A conceptual analogy for intelligence infrastructure and its possible recursive improvement, not a measured performance comparison.*

Build the smallest useful growth loop. Preserve its evidence. Compare its alternatives. Learn from its residuals. Make the next qualified improvement inheritable.

**Inspire · Explain · Encourage · Relay.**
