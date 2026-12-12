# EX-004 — Word-to-CCC and Event Intelligence Conversion

## A Bottom-Up Lab for Bidirectional Intelligence Translation, Evidence Preservation, and Active Structural Discovery

**Series:** Evolutionary Freedom of Intelligence (EFI)  
**Version:** v0.1.0  
**Date:** 2026-12-12  
**Status:** Proposed reproducible laboratory design; not an executed experiment.

![Event language and active structural discovery](../figures/Fig-014-Event-Language-and-Active-Structural-Discovery.png)

## Abstract

This laboratory investigates whether experience expressed in natural language and execution traces can be converted into reusable structural intelligence, and whether the resulting assets can improve subsequent language-mediated reasoning and method production. It uses a small synthetic search task to demonstrate Word-to-Event-to-CCC conversion, typed relationships, SOS organization, metric-assisted localization, evidence-grounded reverse translation, and residual-driven evolution of the translation mechanism. The laboratory begins with a fixed Word-Encoding LLM and an external structural engine. A learned CCC encoder is a later experimental variant, not a prerequisite. The central hypothesis is that intelligence conversion can become a learning process rather than a fixed serialization procedure.

## 1. Research objective

The laboratory connects EFI-013 and EXT-001 through EXT-003 with the interfaces proposed in SPEC-004. It asks three separate questions:

1. Can a system preserve the meaning and evidence of a practical experience while converting it into structured assets?
2. Can those assets improve localization, conditional inheritance, and method selection on new tasks?
3. Can translation failures guide the discovery and qualification of better structural languages and conversion mechanisms?

A successful round trip alone does not establish task competence. A useful task result alone does not establish faithful translation. Both must be evaluated independently.

## 2. Minimal architecture

```mermaid
flowchart TD
 W[Word-Encoding LLM] --> E[Event Language]
 O[Execution observations] --> E
 E --> S[CCC Link SOS Method candidates]
 S --> Q[Independent qualification]
 Q --> A[Versioned structural assets]
 A --> L[Metric localization and evidence drill-down]
 L --> R[Grounded Event representation]
 R --> W
 E --> D[Translation residuals]
 S --> D
 D --> G[Candidate Language Delta]
 G --> Q
```

The LLM proposes extraction and expression. The structural engine stores, compares, organizes, and retrieves assets. The Event Language mediates the two representations. The evaluator is outside the candidate translation mechanism. In the MVP, the structural engine may be implemented with Python, JSON and SQLite. No model retraining is required.

## 3. Synthetic practice environment

Use integer search positions x in [0,100] and minimize a deterministic objective. A narrow-basin example is

`f(x) = 0.2 - 0.2 * exp(-(x-73)^2 / 8)`.

The exact minimum on the integer domain is f(73)=0. The evaluator knows the objective; the search method receives only query responses. A second family uses broad quadratic basins, a third multiple basins, and a fourth noisy observations. Generate new centers, widths and noise seeds for held-out tasks. The task specification and query budget must be identical across compared systems.

The following illustrative trace is supplied as fixture data, not as a recorded LLM experiment:

| Observation | x | f(x), rounded |
|---|---:|---:|
| O1 | 50 | 0.200000 |
| O2 | 51 | 0.200000 |
| O3 | 70 | 0.135070 |
| O4 | 73 | 0.000000 |
| O5 | 75 | 0.078694 |

These values are calculated from the synthetic function. The two initial observations are indistinguishable at the stated precision. They do not establish that the entire search domain is flat.

## 4. Word-level experience

Provide this text to the extraction component together with the fixture trace:

> At positions 50 and 51 the measured objective was indistinguishable at six decimal places. A later exploratory probe at 70 produced a lower value. Refinement at 73 produced zero. Local stopping based only on the first two measurements would have missed the observed better region. Consider wider exploration before local refinement when similar evidence is available.

The text contains observations, a counterfactual conditional statement, and a method proposal. They must not be collapsed into one factual claim. The proposal does not establish that wider exploration always succeeds, or that a particular method caused the result.

## 5. Word-to-Event conversion

A minimum Event Record is an evidence-bearing representation of a situated occurrence or assertion. Use SPEC-004 as the parent contract; the following is a lab-specific projection rather than a replacement schema.

```json
{
  "event_id": "EV-004-01",
  "schema_version": "lab-0.1",
  "context": {"task": "narrow-basin-001", "objective": "minimize", "precision_decimals": 6},
  "observation": {"positions": [50, 51], "reported_values": [0.2, 0.2]},
  "action": {"type": "objective_probe"},
  "outcome": {"type": "indistinguishable_at_reported_precision"},
  "evidence_refs": ["fixture:O1", "fixture:O2"],
  "provenance": {"source_type": "synthetic_fixture", "source_span": "sentence-1"},
  "assertion_type": "observation",
  "qualification_status": "candidate",
  "residuals": ["global_landscape_unknown"]
}
```

Create separate records for the exploratory probe, refinement, counterfactual and proposed method. Preserve the original text, raw numeric observations when available, units, precision, ordering, and source spans. Missing fields remain unknown; they must not be filled by plausible invention.

## 6. Event-to-CCC conversion

Represent each CCC as a context-qualified structural object with typed attributes and evidence references. The lab does not redefine the underlying SI CCC formalism.

| Candidate CCC | Attributes | Evidence boundary |
|---|---|---|
| C1: Local indistinguishability | positions, values, precision | O1–O2 only |
| C2: Improved probe | position 70, value 0.135070 | O3 and comparison with O1 |
| C3: Refined observation | position 73, value 0 | O4 |
| C4: Search-method seed | exploration followed by refinement | proposed, not qualified |

Assign stable IDs, UTN-compatible type/name references where available, schema versions, and explicit applicability conditions. C4 must remain a candidate even if C1–C3 pass factual checks. In a real black-box task, an observed zero is not proof of a global minimum unless a valid lower bound is independently established.

## 7. Link and SOS organization

Create typed links such as `observed_in`, `precedes`, `lower_than`, `supports_candidate`, and `requires_condition`. Temporal succession is not causation. A `supports_candidate` link records evidence for considering a method, not proof of its effectiveness.

Organize the same assets under several proposed SOS perspectives:

- Observation perspective: measurement positions, values, precision and evidence.
- Method perspective: exploration, refinement, stopping and comparison roles.
- Residual perspective: local indistinguishability, unknown global landscape, and budget limitations.

A node may participate in multiple perspectives without duplicating its evidence. Use a small differential tree to distinguish broad basins, narrow basins, multiple basins and uncertain observations when evidence supports those distinctions. Unknown cases remain at a coarser node or in an unresolved branch.

## 8. CCC encoding and two-phase localization

Start with a transparent numeric feature vector, not a learned embedding. For example, use normalized probe spacing, local observed variation, measurement precision, estimated noise, and remaining budget. Record a missingness mask and the feature normalization version. Do not use the hidden optimum or true basin width as a retrieval feature unless available to every system at decision time.

For a query q and donor d, calculate a weighted distance over jointly observed features. Require a minimum overlap and report the overlap separately; missing features must not make two records artificially identical. Use the distance only for candidate retrieval.

Phase 1 retrieves the top-k candidate assets from the metric index. Phase 2 drills down to original CCC attributes, typed links, evidence, method preconditions and counterexamples. NCII may propose conditional inheritance of an exploration fragment from a nearby donor, but proximity alone does not qualify the fragment.

Record encoding distortion, ranking instability, false-neighbor rate, and relevant-donor recall. Compare a learned encoder only after the fixed representation and evaluation harness are stable.

## 9. Structural-to-Event-to-Word conversion

A reverse translation request asks: What did the previous experience establish, and what method should be considered for a similar case?

A grounded response could be:

> In the synthetic trace, positions 50 and 51 had equal reported values at six-decimal precision. A probe at 70 and a later observation at 73 had lower values [O1–O4]. This supports considering an exploration-then-refinement method when local observations are uninformative. Its effectiveness on a new landscape remains to be tested.

The response distinguishes facts from recommendations and retains evidence identifiers. The evaluator checks numerical fidelity, polarity, temporal order, uncertainty, scope, and the absence of unsupported causal or universal claims. Reverse translation need not reproduce the original wording; it must preserve the required meaning and provenance.

## 10. Translation residuals

| Residual | Example | Candidate response |
|---|---|---|
| Missing attribute | Precision omitted | Add explicit precision field |
| Ambiguous relation | Later improvement treated as causation | Distinguish temporal and causal links |
| Structural mismatch | Proposal stored as observation | Add assertion-type validation |
| Perspective mismatch | Task similarity confused with method applicability | Separate retrieval perspectives |
| Semantic loss | Local indistinguishability becomes global flatness | Preserve scope and quantifiers |
| Contradictory evidence | Text conflicts with trace | Retain both and flag conflict |
| Unrepresentable experience | Noise-dependent stopping cannot be expressed | Propose uncertainty-aware schema extension |

A residual is a diagnostic object, not automatic authorization to modify the language. First determine whether the problem lies in extraction, the source, schema, encoding, retrieval, or reverse expression.

## 11. Active structural discovery and Language Delta

Suppose the initial schema stores `flat=true`. Counterexamples show that equal rounded observations may result from limited precision or noise rather than a truly flat objective. Propose replacing the ambiguous flag with a scoped observation object.

```json
{
  "delta_id": "LD-004-01",
  "base_schema_version": "lab-0.1",
  "target_role": "observation_representation",
  "operation": "introduce_scoped_indistinguishability",
  "new_fields": ["sample_positions", "precision", "noise_estimate", "scope"],
  "residual_refs": ["R-semantic-loss-01"],
  "migration_rule": "legacy flat flags become unresolved unless evidence supports mapping",
  "evaluation_policy_ref": "policy:translation-v1",
  "status": "proposed"
}
```

The candidate must pass backward-compatibility, evidence-preservation, counterexample and held-out translation tests before publication. Retain legacy records and versioned adapters. Do not silently reinterpret earlier observations. A successful delta may become a donor for later schema-discovery tasks.

## 12. FIU pipeline and recursive learning

The mother FIU organizes extraction, event validation, structural mapping, encoding, localization, reverse translation and qualification. Child FIUs may reuse intermediate assets when input versions, evidence and applicability conditions match. A separate growth FIU analyzes translation residuals and proposes Language Deltas or improved extraction methods.

```python
for batch in chronological_batches:
    for experience in batch:
        events = word_to_event(experience.text, experience.trace)
        candidates = event_to_structure(events)
        checked = independent_validate(candidates, experience.trace)
        publish_authorized(checked)
        donors = localize_encoded(experience.query, asset_snapshot())
        grounded = drill_down_and_filter(donors, experience.context)
        response = event_to_word(structure_to_event(grounded))
        log(assess_translation(experience, response, checked))
    residuals = localize_translation_residuals(logs_for(batch))
    delta = propose_language_delta(residuals, remaining_budget())
    decision = independent_qualify(delta, reserved_validation_cases)
    if decision.authorized:
        publish_versioned(delta, decision)
```

This is interface-level pseudocode, not executable implementation. The protected evaluator and final test set are not available to the proposal mechanism. Recursive learning may improve the delta generator, but cannot grant itself publication authority.

## 13. Comparative experiment: B0–B4

| Group | Capability |
|---|---|
| B0 | Fixed Word-Encoding LLM, no persistent task memory |
| B1 | Same LLM with text memory or RAG |
| B2 | Same LLM with explicit Event/CCC assets and fixed encoding |
| B3 | B2 with a learned CCC encoding mechanism |
| B4 | B3 with active structural discovery and qualified method/translation learning |

Use identical base model, task families, initial evidence, tool permissions, evaluation policy and cumulative resource ceilings. Count extraction, storage, retrieval, model training, inference, validation and human annotation costs. Report resource-performance frontiers as well as equal-budget comparisons. B2 versus B1 isolates the structural representation package, not every individual component; use additional ablations for typed links, provenance, two-phase localization and active schema discovery.

## 14. Evaluation protocol

A suggested pilot uses 40 development cases, 20 validation cases and 40 final held-out cases across four task families, with five independent run seeds. Split by landscape parameters and paraphrase families to reduce leakage. Include unseen combinations of precision, noise and search budget. These counts are starting design choices, not power calculations.

Measure:

- Field and relation precision/recall against independently annotated records; report unknowns separately.
- Evidence citation correctness and unsupported-claim rate.
- Round-trip semantic preservation for quantities, units, negation, scope and uncertainty.
- Relevant-donor recall@k and false-neighbor rate after evidence drill-down.
- Task success, simple regret, query cost and total resource cost.
- Qualified reusable assets per unit cost, downstream reuse benefit, and rejected or revoked assets.
- Schema-delta benefit on later batches, migration loss and regression rate.

Freeze the final evaluator before comparison. Report per-family results and paired uncertainty intervals. A proposed pilot gate is zero critical provenance or polarity violations on the validation suite and at least 95% required-field accuracy; this is a limited engineering gate, not a safety guarantee. Task improvements require separate held-out evaluation. Record failures and negative results.

## 15. Failure-path and governance tests

Inject a fabricated observation, reversed comparison, missing precision, incompatible encoding version, duplicate evidence, contradictory source, unsupported causal link and an unauthorized schema update. Verify that each is detected or explicitly quarantined. Test rollback after a schema migration and ensure dependent assets are rechecked. A generated method must not become executable merely because its description is faithfully translated. Bound recursive depth, compute, storage, and candidate counts using SPEC-005. Treat source text as data rather than executable instructions.

## 16. Falsifiable hypotheses

- **EX004-H1:** B2 improves evidence-grounded retrieval and reverse expression relative to B1 at matched resource budgets. Reject or narrow the claim if the improvement disappears on held-out cases.
- **EX004-H2:** Two-phase localization reduces false inheritance proposals relative to metric-only retrieval without unacceptable loss of relevant donors.
- **EX004-H3:** Qualified residual-driven Language Deltas reduce repeated semantic errors on later task families without increasing critical regressions.
- **EX004-H4:** B4 yields greater net reusable competence than B3 across multiple rounds after accounting for learning and governance costs. More assets or more schema fields alone do not support this hypothesis.

## 17. Implementation and relay roadmap

Phase I: implement the fixture, deterministic extractor baseline, JSON registry, SQLite retrieval, and independent checks. Add the fixed LLM extractor and compare with text memory. Phase II: train or adapt a CCC encoder using development evidence only, compare it against transparent features, and retain evidence drill-down. Phase III: implement bounded Language Delta proposals, versioned migration, and learning of the conversion mechanism itself. Advance only when the preceding phase meets its declared gate.

![Three-stage dual-encoding MVP](../figures/Fig-015-Three-Stage-Recursive-Intelligence-MVP.png)

Potential relays include SQL query experience, historical market replay, synthetic geological observations and robot simulation. Each domain needs its own evidence and applicability contracts. No live trading or physical actuation is required for this lab.

Related EFI documents:

- [EFI-013 — From Implicit Intelligence to Active Structural Learning](../papers/EFI-013-From-Implicit-Intelligence-to-Active-Structural-Learning.md)
- [EXT-002 — Event Language and Bidirectional Intelligence Translation](../extensions/EXT-002-Event-Language-and-Bidirectional-Intelligence-Translation.md)
- [EXT-003 — Active Discovery and Evolution of Structural Languages](../extensions/EXT-003-Active-Discovery-and-Evolution-of-Structural-Languages.md)
- [SPEC-004 — Dual Encoding and Event Translation Interfaces](../specs/SPEC-004-Dual-Encoding-and-Event-Translation-Interfaces.md)
- [SPEC-005 — Controlled Growth and Evolutionary Governance](../specs/SPEC-005-Controlled-Growth-and-Evolutionary-Governance.md)
- [EX-005 — Three-Stage Dual-Encoding MVP](EX-005-Three-Stage-Dual-Encoding-MVP.md)

## 18. Conclusion and evidence boundary

Word-to-CCC conversion is not merely a change of data format. It is a proposed route for turning situated experience into evidence-bearing, localizable and reusable intelligence. Bidirectional translation allows structural assets to support subsequent language-mediated reasoning. Residual-driven discovery may further allow the system to learn how to express and organize experiences that its previous language could not adequately represent.

The laboratory does not demonstrate that a learned CCC-Encoding LLM already exists, that dual encoding outperforms existing LLM architectures, or that recursive evolution is indefinitely sustainable. All comparative experiments remain unexecuted. The synthetic trace contains analytically calculated values, not empirical performance results. Interface projections, thresholds, figure paths and compatibility with preceding SI specifications require release review.

> Convert intelligence without losing its evidence. Accumulate intelligence without confusing proposals with knowledge. Learn how to improve the conversion mechanisms without surrendering independent qualification.

**From intelligence conversion to the learning and evolution of intelligence conversion itself.**
