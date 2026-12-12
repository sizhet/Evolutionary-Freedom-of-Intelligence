# EX-005 — Three-Stage Dual-Encoding MVP

## A Bottom-Up Engineering Roadmap from External Structural Intelligence to Recursively Evolving Dual-Encoding Intelligence

**Series:** Evolutionary Freedom of Intelligence (EFI)  
**Version:** v0.1.0  
**Date:** 2026-12-12  
**Status:** Proposed experimental design; not an implemented or validated system.

![Three-stage recursive intelligence MVP](../figures/Fig-015-Three-Stage-Recursive-Intelligence-MVP.png)

*Figure 1. Proposed progression from external structural intelligence to learned dual encoding and recursive intelligence evolution. The stages are research milestones, not demonstrated capabilities.*

## 1. Purpose

This example translates the dual-encoding research hypothesis of EFI into a sequence of small, independently testable engineering projects. It asks whether a Word-Encoding LLM can progressively acquire a complementary structural intelligence substrate through practice, Event Language translation, CCC encoding, selective inheritance, and recursive method learning.

The objective is not to replace Transformer architecture by declaration. It is to investigate whether an additional intelligence organization and learning architecture can improve the accumulation, localization, transfer, and production of useful intelligence. A future integrated model is one possible outcome; a hybrid model-and-engine architecture is another.

The experiment inherits the search tasks of EX-001, the incremental construction strategy of EX-002, the recursive FIU pipeline of EX-003, and the translation contracts of EX-004. It should begin with a small reproducible task rather than a general-purpose autonomous agent.

## 2. The irrigation analogy

![From natural irrigation to recursive intelligence engineering](../figures/Fig-017-From-Natural-Irrigation-to-Recursive-Intelligence-Engineering.png)

The original EFI discussion compared language-based intelligence accumulation with a naturally supplied irrigation system. A complementary structural substrate resembles engineered reservoirs, channels, routing, and quality control. A recursively evolving system would additionally learn how to improve that infrastructure.

| Analogy | Computational counterpart |
|---|---|
| Rainfall and upstream supply | Language data and authorized observations |
| Reservoirs | Versioned CCC, Link, SOS, Method and FIU assets |
| Channels | Event translation and Calling Paths |
| Routing | Localization, differential trees and Per-Node Intelligence |
| Cross-basin transfer | NCII selective inheritance |
| Water quality control | Independent qualification and provenance |
| Drought and distribution failures | Task, translation and evolutionary residuals |
| Infrastructure improvement | Learning encoding, production and learning mechanisms |
| Crop yield | Independently measured task competence |

Existing LLM systems already involve extensive engineering, retrieval and feedback. The analogy distinguishes proposed modes of intelligence organization, not a literal contrast between unengineered and engineered AI. Greater yield and resilience remain hypotheses.

## 3. Common task environment

Use bounded one-dimensional minimization on x in [0,100]. The oracle returns a noisy observation y = f(x) + epsilon. Only the independent evaluator has access to the noise-free objective and reference optimum.

Four synthetic families are sufficient for the first experiment:

| Family | Example objective | Diagnostic challenge |
|---|---|---|
| F1 | ((x-a)/100)^2 | Smooth single basin |
| F2 | min(0.04+((x-a)/30)^2, ((x-b)/30)^2) | Competing basins |
| F3 | 0.2-0.2 exp(-(x-a)^2/8) | Narrow optimum |
| F4 | F1 or F3 with Gaussian observation noise | Uncertain comparison |

Sample a and b from [10,90], with separation at least 25 for F2. For F4, vary noise standard deviation over 0.005, 0.02 and 0.05. These are proposed synthetic settings. The search agent receives only observations, budget and task constraints, not family labels or hidden parameters. Use independent random streams for task generation, oracle noise and agent choices.

Begin with a fixed local search, a coarse-grid search, a multi-start fragment, a local refinement fragment and a repeated-measurement fragment. All groups receive equivalent initial method information in an appropriate representation. The objective is to learn when and how to reuse these resources, not to demonstrate that a hand-coded search library alone constitutes intelligence evolution.

## 4. Common intelligence objects and interfaces

Use SPEC-001 through SPEC-005 as reference contracts. The minimum registry contains Event Records, CCC records, typed Links, SOS organization references, Method/FIU records, encoding records, residuals, inheritance proposals, qualification records and Growth Transactions.

Every record carries a stable identifier, version, provenance and evidence status. A method additionally carries its input/output contract, applicability conditions, resource cost, counterexamples and dependency references. CCC is retained as the existing SI concept; this lab proposes a task-specific representation, not a replacement universal definition.

The shared interfaces include `word_to_event`, `observe_to_event`, `event_to_structure`, `encode_ccc`, `localize_encoded`, `structure_to_event`, `event_to_word`, `assess_translation`, `localize_donors`, `propose_inheritance`, `qualify_candidate` and `publish_delta`.

All generated claims remain candidates until independently qualified. A faithful extraction of an unverified statement is not evidence that the statement is true.

## 5. Stage I — External Structural Intelligence

**Architecture:** fixed Word-Encoding LLM + explicit structural engine + Event Language adapters.

Implement the structural engine using Python, SQLite and JSON. The LLM proposes Event Records and candidate structural interpretations from natural language and execution traces. Deterministic validators check units, types, source references and required fields. A fixed feature mapping provides an initial CCC index. Exact filtering and source evidence drill-down follow approximate retrieval.

A minimum cycle is:

1. Execute a search method and record its observations and cost.
2. Translate the trace into an Event Record, preserving missing values and uncertainty.
3. Propose CCC, Link, SOS and method updates.
4. Independently check factual claims against the trace and test method claims on separate tasks.
5. Publish qualified records with scope and lineage.
6. Retrieve relevant records for a subsequent task and translate them back into grounded language.
7. Record task and translation residuals.

No model training is required. The LLM version and prompting policy remain fixed during the primary comparison. Human-authored schemas and deterministic encoding are permitted and their costs are recorded.

**Deliverable:** a reproducible trace-to-structure-to-reuse loop with source-grounded reverse translation and a versioned asset registry.

## 6. A worked Stage I transaction

Suppose a synthetic trace records observations at x=45 and x=50, both rounded to 0.200. The current local method stops because its improvement threshold is not exceeded. The trace supports a statement about these observations, not a universal claim that the region is flat.

```json
{
  "event_id": "E-005-001",
  "schema_version": "0.1.0",
  "context": {"domain": [0, 100], "task_ref": "T-017"},
  "observations": [
    {"x": 45, "y_reported": 0.200, "resolution": 0.001},
    {"x": 50, "y_reported": 0.200, "resolution": 0.001}
  ],
  "action": {"method_ref": "M-local@1", "decision": "stop"},
  "outcome": {"best_observed": 0.200, "global_optimality": "unknown"},
  "evidence_refs": ["trace:T-017:1-2"],
  "residuals": ["insufficient_coverage", "uncertain_flatness"],
  "status": "illustrative_candidate"
}
```

The candidate CCC expresses observed local variation, measurement resolution and coverage. A typed Link connects the stopping decision to the observation evidence. A method seed proposes coarse exploration followed by local refinement, conditionally inheriting two donor fragments. A subsequent independent trial determines whether this combination improves performance under the remaining budget.

A grounded reverse translation is: “Two reported observations were equal at the stated resolution. The local method stopped. Global optimality remains unknown; additional exploration is a candidate action.”

This is an illustrative record, not an observed execution or a qualified method result.

## 7. Stage I admission gate

Before proceeding to Stage II, require the following on held-out translation fixtures and task episodes:

- All mandatory provenance and schema checks pass; no unsupported claim is published in the critical test suite.
- Missing and contradictory evidence remains explicit after round-trip translation.
- At least one qualified method fragment is retrieved and reused on a separate task, with reproducible lineage.
- Failed publication, incompatible schema and revoked dependency tests pass.
- Report task regret, cost, translation fidelity and retrieval quality against B0 and B1.

The gate establishes engineering feasibility, not superiority. If structured reuse is more expensive or less effective than text retrieval, preserve that result and investigate the residual before expanding the system.

## 8. Stage II — Learned Dual Encoding

**Architecture:** fixed Word-Encoding LLM + learned CCC encoder + explicit structural engine + bidirectional Event translation.

Replace or augment the fixed feature index with a small trainable encoder. Inputs may include typed CCC attributes, missingness masks, local Link context and perspective identifiers. Outputs are vectors for candidate localization, not substitutes for original structural records.

Train using qualified historical pairs and explicit negative examples. A positive pair is defined by independently established relevance for a specified retrieval purpose; semantic similarity alone is insufficient. Hard negatives include similar observations with incompatible noise, resource or applicability conditions. Train and test splits must be separated by task instance and donor lineage where possible.

A first implementation may use a small metric-learning network rather than a second large language model. Compare it with a fixed normalized feature index and a text embedding index. Preserve encoding versions, distance metric, training provenance and distortion diagnostics. Rebuild indexes in a shadow environment before promotion.

The term CCC-Encoding LLM denotes a longer-term research direction. A learned encoder does not by itself establish that a new LLM architecture has been realized.

## 9. Two-stage localization and active translation learning

```text
query = build_ccc_query(event, perspective, constraints)
candidates = approximate_retrieve(encoder(query), k, index_version)
verified = []
for asset in candidates:
    evidence = load_original_records(asset)
    if compatible(asset, query) and check_evidence(evidence):
        verified.append(asset)
return rank_for_purpose(verified, query)
```

Track missed relevant donors, false matches, incompatible perspectives and encoding distortion. A retrieval miss may motivate a candidate feature or metric change. A translation residual may motivate a new attribute, Link type or Event field. Neither change is automatically accepted.

For example, repeated failures to distinguish equal rounded observations from genuinely low variation may motivate a Language Delta introducing observation resolution and uncertainty fields. Test migration of old records, backward compatibility, factual fidelity and downstream retrieval utility before publication. Preserve old schema versions and explicit unknown values.

## 10. Stage II admission gate

Require a reproducible training pipeline and held-out comparison against the fixed CCC index. Report Recall@k, precision after evidence filtering, false compatibility rate, retrieval latency and end-to-end cost. Test robustness to missing attributes, distribution shift and encoder version mismatch.

A learned encoder is promoted only when it meets a preregistered practical improvement margin on the intended retrieval purpose without violating critical evidence constraints. If it fails, retain the fixed encoder. Negative findings are legitimate relay contributions.

A candidate Language Delta must pass round-trip fidelity, migration and rollback tests. The independent evaluator must not be updated by the candidate translator or encoder.

## 11. Stage III — Recursive Intelligence Evolution

**Architecture:** qualified dual-encoding substrate + NCII + Generative Method Seeds + FIU pipelines + recursive mechanism learning.

Add three learning levels from SPEC-003:

| Level | Learning object | Example residual |
|---|---|---|
| A | Task method M | Search misses a narrow optimum |
| B | Method-production mechanism P | Donor composition repeatedly wastes probes |
| C | Learning/update mechanism U | Updating P too frequently reduces net utility |

The mother FIU coordinates child FIUs for residual localization, donor discovery, seed generation, composition, probing and publication. Qualified outputs and production traces become possible new donors. Mechanism updates are represented as candidate Evolutionary Mechanism Assets (EMA), with version, scope, dependencies and evidence.

A Level B update might learn to prioritize coarse exploration when observed coverage is low. A Level C update might learn when to trigger retraining of that production policy rather than updating after every failure. These are examples of learning targets, not demonstrated autonomous discoveries.

## 12. Recursive growth transaction

```text
for round in authorized_rounds:
    events = execute_tasks(qualified_assets, execution_budget)
    residuals = localize_residuals(events, translation_history)
    proposals = produce_candidates(residuals, qualified_assets, P, growth_budget)
    for delta in bounded_screen(proposals):
        trial = run_isolated_trial(delta, reserved_probe_budget)
        decision = independent_qualify(delta, trial, frozen_policy)
        if decision.authorized:
            versioned_publish(delta, decision)
        else:
            preserve_failure(delta, decision)
    mechanism_delta = U.propose_update(P, production_history)
    evaluate_and_publish_if_authorized(mechanism_delta)
    update_delta = propose_update_to_U(evolution_history)
    evaluate_and_publish_if_authorized(update_delta)
```

The final two operations require separate evaluation of their downstream effects. A proposed update to U must not modify the protected evaluator, budget ceiling or authorization policy. Limit recursion depth and child FIU budgets; stop when the authorized budget is exhausted. Retain a known-good version and dependency-aware rollback path.

## 13. Stage III admission and stopping criteria

Stage III is not established merely because the system calls itself recursively. Demonstrate that a qualified change to P alters subsequent method production, and that a separately qualified change to U alters subsequent learning behavior. Compare against frozen P and U on future task batches.

Require non-regression on critical constraints, reproducible version lineage, no unauthorized publication, bounded resource use and successful rollback. Report whether improvements persist across rounds after all learning costs are included. Stop or revert when qualification fails, drift exceeds the registered limit, or resources are exhausted.

## 14. B0–B4 comparative architecture experiment

| Group | Architecture |
|---|---|
| B0 | Fixed Word-Encoding LLM; no persistent learned memory |
| B1 | Same LLM + text memory/RAG |
| B2 | Same LLM + explicit CCC intelligence and fixed encoding |
| B3 | B2 + learned CCC encoding |
| B4 | B3 + active structural and method learning |

B2 corresponds to Stage I, B3 to the minimum Stage II, and B4 to Stage III. B0 and B1 are controls. Additional ablations should separate learned encoding, schema learning, NCII, FIU composition and recursive mechanism learning. Use C0–C3 from EX-003 within B4 to isolate the contribution of recursive learning levels.

Give groups equivalent initial knowledge, task streams, tool access, base LLM version and independent evaluation. Memory-enabled groups may retain only information allowed by their experimental condition. Count the cost of representation conversion, training, retrieval, storage, annotation, qualification and failed experiments. Report both equal-budget comparisons and resource-performance frontiers.

## 15. Proposed experimental protocol and metrics

Start with 20 development tasks per family, 20 validation tasks per family and 40 final held-out tasks per family. Use five independent experimental seeds for a pilot. For sequential learning, provide ten rounds of eight new development episodes per group, followed by frozen-policy evaluation on separate round-specific probes. Keep the final test set inaccessible until the protocol is frozen. These sizes are illustrative; use pilot variance to plan a confirmatory study.

A starting task budget is 40 oracle calls per episode, with a separate preregistered cumulative learning budget. Record model tokens, training compute, wall time and human labor separately rather than inventing a universal conversion rate. Report uncertainty across independent runs and paired task instances; do not treat correlated episodes as independent replicates.

Primary task metric: simple regret, f(x_returned) minus the known minimum. Secondary metrics include success at regret <= 0.01, oracle calls, qualified reusable assets per unit cost, retrieval Recall@k, unsupported claim rate, false exclusion rate, cross-family transfer and recovery after distribution shift. Measure growth by net held-out competence, not the number of records or recursive calls.

## 16. Falsifiable hypotheses and failure tests

| ID | Hypothesis | Evidence against it |
|---|---|---|
| EX005-H1 | Explicit structural accumulation improves reuse over text memory under matched resources. | B2 shows no practical improvement over B1. |
| EX005-H2 | Learned CCC encoding improves purpose-specific localization over fixed encoding. | B3 retrieval or downstream utility fails to improve after training costs. |
| EX005-H3 | Active structural language learning reduces recurring translation residuals. | Residuals persist or unsupported claims increase on held-out fixtures. |
| EX005-H4 | Recursive method learning improves cumulative net competence. | B4 or C3 fails to outperform its relevant simpler control after learning costs. |
| EX005-H5 | Qualified structural assets improve recovery under distribution shift. | Recovery is no faster or is less reliable than matched controls. |

Failure-path fixtures must include fabricated evidence references, contradictory events, lossy reverse translation, incompatible donor conditions, stale indexes, revoked assets, schema migration failure, budget exhaustion and attempted self-authorization. Critical violations block publication; aggregate performance cannot compensate for them.

## 17. Implementation and relay plan

A proposed lab layout is:

```text
implementation/dual_encoding_mvp/
  tasks.py
  event_adapter.py
  registry.py
  fixed_encoder.py
  learned_encoder.py
  retrieval.py
  fiu_pipeline.py
  evaluator.py
  governance.py
  experiment_config.json
  tests/
  results/
```

First implement deterministic fixtures and Stage I without training. Then add a fixed LLM adapter, run B0–B2, and publish the protocol and failures. Stage II adds learned encoding only after the data contracts are stable. Stage III adds mechanism learning incrementally, with C0–C3 ablations. Record code versions, model identifiers, random seeds, configuration, raw observations and evaluation outputs. Keep evaluator access separate from candidate generators.

The same architecture may later be tested in MI-SESI through historical market replay without live trading, and in RDI through synthetic or authorized observation data. Cross-domain transfer is a research question, not an assumed capability.

Relay participants may implement one adapter, replace an encoder, challenge a qualification criterion, contribute counterexamples, or develop an alternative growth mechanism. A successful relay does not require acceptance of the entire EFI framework.

## 18. Conclusion and related documents

The three-stage MVP separates the feasibility of structural accumulation, the utility of learned structural encoding, and the value of recursive intelligence evolution. Each stage may succeed or fail independently. A fixed hybrid architecture can remain the preferred solution when additional learning is not justified by evidence.

> First build the channels through which intelligence can be collected and reused. Then learn how to improve those channels. Finally, investigate whether the mechanisms that improve the channels can themselves become qualified, reusable intelligence.

The proposed transition is from intelligence infrastructure to the learning and evolution of intelligence infrastructure. It is a testable engineering interpretation of evolutionary freedom, not a claim of unlimited intelligence, consciousness or autonomous authority.

**Related EFI documents:**

- [EFI-012 — LLM Scaling and Intelligence Proliferation](../papers/EFI-012-LLM-Scaling-and-Intelligence-Proliferation.md)
- [EFI-013 — Active Structural Learning](../papers/EFI-013-From-Implicit-Intelligence-to-Active-Structural-Learning.md)
- [EXT-001 — Post-Transformer Dual Encoding](../extensions/EXT-001-Post-Transformer-Dual-Encoding-and-Recursive-Intelligence-Evolution.md)
- [SPEC-003 — Recursive Method Evolution](../specs/SPEC-003-Recursive-Method-Evolution-and-Qualification.md)
- [SPEC-004 — Dual Encoding and Event Translation](../specs/SPEC-004-Dual-Encoding-and-Event-Translation-Interfaces.md)
- [SPEC-005 — Evolutionary Governance](../specs/SPEC-005-Controlled-Growth-and-Evolutionary-Governance.md)
- [EX-003 — Recursive Method Learning Pipeline](EX-003-Recursive-Method-Learning-Pipeline.md)
- [EX-004 — Word-to-CCC and Event Intelligence Conversion](EX-004-Word-to-CCC-and-Event-Intelligence-Conversion.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

All interfaces, thresholds, task distributions and directory names in this example are proposed lab design choices. No comparative experiments have been executed for this document. Verify relative paths, figure availability and compatibility with the preceding SI specifications before release.
