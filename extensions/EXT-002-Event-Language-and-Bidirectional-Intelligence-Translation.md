# EXT-002 — Event Language and Bidirectional Intelligence Translation

**Bridging Word-Encoding, CCC-Encoding, Practical Experience, and Growing Structural Intelligence**

- Project: Evolutionary Freedom of Intelligence (EFI)
- Version: v0.1.0
- Date: 2026-12-12
- Status: Research extension and proposed engineering architecture; not an experimentally validated system

![Event language and active structural discovery](../figures/Fig-014-Event-Language-and-Active-Structural-Discovery.png)

## Abstract

A language model can describe an experience without necessarily converting that experience into a reusable, qualified intelligence asset. Conversely, a structural intelligence system can calculate a result without necessarily expressing its assumptions, evidence, limitations, and implications in a form accessible to a language model or a human collaborator. This extension proposes Event Language as a bidirectional interface between Word-Encoding intelligence, CCC-Encoding intelligence, and practical experience. Its purpose is not merely serialization or translation. It is to support the controlled accumulation, localization, inheritance, composition, qualification, and recursive evolution of intelligence. Event representations may themselves become learning objects, allowing the system to improve how it observes, expresses, and transfers intelligence. The proposal complements the dual-encoding architecture in EXT-001 and provides a research bridge toward active structural-language discovery in EXT-003. Its comparative advantages remain hypotheses requiring controlled experiments.

## 1. Motivation: From Describing Experience to Learning from Experience

A language model may recognize that a method worked under one condition and failed under another. It may explain the difference fluently. Yet the explanation may remain confined to a conversation, a textual memory, or an implicit model representation. A subsequent task may require the same distinction to be reconstructed.

EFI asks whether such distinctions can be actively accumulated as structural intelligence: comparable CCC attributes, typed Links, SOS organizations, Perspectives, Methods, and qualified relationships among them. The objective is not to replace linguistic intelligence with a rigid schema, but to establish a productive exchange between the two.

The central transition is from retrospective explanation to an operational learning loop. An experience becomes an Event; an Event provides evidence for candidate structural assets; qualified assets guide future action; future action produces further Events. The mechanism that performs these conversions can itself be evaluated and improved.

## 2. Event Language as an Interface, Not a Universal Ontology

Event Language denotes a family of versioned representations of observations, actions, conditions, transitions, outcomes, and their evidential relationships. It is an interface between intelligence substrates, not a claim that all intelligence must be represented as events.

An Event may represent an observed occurrence, an experimental intervention, a proposed action, a predicted outcome, or a qualification decision. These categories must remain distinguishable. A predicted occurrence is not an observed occurrence; a linguistic explanation is not independent evidence of causality.

A minimal Event may be a timestamped observation. A richer Event may contain nested sub-events, a Calling Path, references to CCC and SOS assets, competing interpretations, and a residual. Static knowledge can remain in its native representation and be referenced rather than repeatedly copied into events.

The interface should accommodate domain-specific vocabularies and Perspectives under shared identity and provenance conventions. UTN alignment is a proposed means of coordinating names and types, not a guarantee that independently defined concepts are semantically equivalent.

## 3. Three Intelligence Substrates

| Substrate | Primary contribution | Typical limitation |
|---|---|---|
| Word-Encoding LLM | Linguistic interpretation, implicit associations, candidate explanations and methods | Fluent output may lack grounded evidence or durable structural identity |
| CCC-Encoding intelligence | Comparable attributes, typed relations, localization, explicit computation and asset organization | Representation may omit context or impose inappropriate discretization |
| Practice and environment | Observations, interventions, execution outcomes and counterexamples | Observations may be noisy, incomplete, expensive or confounded |

Event Language connects these substrates without erasing their differences. Word-Encoding is used here as the EFI architectural label for language-model representations, which in practice commonly operate on tokens rather than literal words. CCC-Encoding may initially be implemented using structured storage, metric encoders, indexes, and symbolic computation; a separate learned model is an optional later development.

## 4. Bidirectional Translation Is More Than Round-Trip Text Generation

Let W denote a linguistic representation, S a structural representation, E an Event representation, and P a declared Perspective. Candidate transformations may be expressed as:

- `Extract(W, P) -> E_candidates`
- `Organize(E, S, P) -> DeltaS_candidates`
- `Express(S, E, P) -> W_grounded`
- `Plan(S, W, P) -> E_proposed`
- `Observe(Execute(E_proposed)) -> E_observed`

These are conceptual interfaces rather than established algorithms. Translation from words to structure identifies candidate referents, conditions, quantities, relationships, and methods. Translation from structure to words explains the represented evidence, limitations, alternatives, and possible actions. Neither direction is necessarily invertible.

A useful round trip preserves task-relevant meaning, identity, units, uncertainty, and qualification status. Exact textual reproduction is neither necessary nor sufficient. A structurally faithful paraphrase may be preferable to a verbatim reconstruction that obscures missing evidence.

## 5. Proposed Minimum Event Record

The following illustrative record is a starting point for SPEC-004, not a replacement for existing SI specifications.

```json
{
  "event_id": "evt-search-042",
  "schema_version": "0.1",
  "event_kind": "observation",
  "subject_ref": "search-run-042",
  "perspective_ref": "search-performance-v1",
  "observed_at": "2026-12-12T12:00:00Z",
  "context": {"domain": "synthetic-search", "dataset_ref": "fixture-A"},
  "ccc_refs": ["ccc-noise-v1", "ccc-evaluation-count-v1"],
  "link_refs": [],
  "sos_refs": [],
  "method_ref": "method-fixed-step-v1",
  "measurements": [{"name": "evaluations", "value": 48, "unit": "count"}],
  "evidence_refs": ["trace-042"],
  "interpretations": [],
  "qualification_status": "unreviewed",
  "parent_event_refs": [],
  "provenance": {"source": "illustrative-fixture", "extractor_version": "demo-v1"}
}
```

The values above are synthetic, not measured results. Missing attributes must remain missing rather than being filled by plausible language-model guesses. Observed values, derived values, and inferred interpretations should carry separate provenance. Time of observation, time of recording, and time of interpretation should be distinguished when relevant.

A production interface should additionally define access permissions, retention rules, schema compatibility, uncertainty semantics, and references to raw evidence. Confidence scores require calibration against a defined task; an arbitrary model score must not be treated as a probability of truth.

## 6. Event-to-CCC Conversion and Active Attribute Discovery

An event stream may contain distinctions that are not yet represented by the current CCC vocabulary. For example, a search method may behave differently under intermittent noise than under stationary noise. If the existing representation contains only average noise magnitude, the difference may remain a residual.

A proposed discovery procedure is:

1. Localize events with unexpectedly different outcomes under the current Perspective.
2. Retrieve comparable observations and alternative Perspectives using existing indexes and differential trees.
3. Propose candidate CCC attributes or refinements, with units and extraction procedures.
4. Evaluate whether the candidate reduces held-out residuals or improves method selection.
5. Qualify the attribute for a declared scope, or retain it as a candidate with negative evidence.
6. Version the representation and preserve mappings to earlier records.

This is a form of Language Scaling: the expressive and computational repertoire may grow through practice. It is not sufficient to generate more names. A new attribute should justify its cost through improved discrimination, computation, transfer, or explanation.

## 7. Event-to-Link and Event-to-SOS Conversion

Events can provide evidence for relationships between subjects, conditions, actions, and outcomes. Candidate Links should specify direction, relation type, applicability conditions, evidence references, and uncertainty. Temporal succession, correlation, functional dependency, and causal influence must not be conflated.

Repeated or complementary Events may motivate an SOS organization that groups related intelligence assets under a useful Perspective. Alternative organizations may coexist. Differential trees can support localization and refinement where their assumptions are appropriate; general graphs may be necessary for cross-cutting relations and multiple inheritance.

The proposed conversion process should retain counterexamples and contradictory observations. A relationship inferred from one source must not become more credible merely because several derived Events repeat that source.

## 8. Structural-to-Word Translation: Grounded Explanation and Action

The reverse direction is equally important. A CCC-based result should be expressible in language with its context, method version, relevant evidence, residual, and qualification scope. The language model can help make the result understandable, generate alternatives, and propose further experiments.

A grounded explanation should distinguish:

- What was directly observed.
- What was calculated using a declared method.
- What was inferred or hypothesized.
- What remains unknown or disputed.
- What action is proposed, subject to authorization and validation.

For example, a structural record indicating that an adaptive method reduced evaluation count on a synthetic fixture does not justify a statement that it is universally superior. The reverse translator must preserve that limitation.

This direction also supports human collaboration: researchers can inspect the structured evidence without needing to accept a model's explanation as authoritative.

## 9. Event Language and NCII

Node CCC Intelligence Inheritance (NCII) provides a framework for investigating whether parts of existing intelligence assets can be inherited across contexts. Events can record donor evidence, recipient conditions, candidate inherited fragments, adaptations, and qualification outcomes.

A weak similarity between two Events may justify proposing a donor. It does not establish the validity of the inherited method. Partial, full, and conditional inheritance should be recorded with explicit scope. Multiple donors may contribute different fragments, with provenance retained for each contribution.

A qualified inherited fragment can become a generative seed. A seed may contribute to a new Method or FIU. A successful new asset may subsequently become a donor. Event Language provides an auditable record of this lineage, including rejected candidates and failed transfers.

## 10. FIU and Event-Producing Pipelines

A Flow Intelligence Unit (FIU) may consume Events, execute a method, produce intermediate intelligence assets, and emit further Events. A pipeline can therefore be represented as a network of transformations with typed inputs, outputs, conditions, and qualification boundaries.

Two layers are particularly relevant:

- Task-level FIUs use Events and structural assets to solve a problem.
- Method-production FIUs use execution and qualification Events to discover, compose, and improve task-level FIUs.

Mother-child FIU relationships and differential lineages can record how a pipeline was adapted. Intermediate results should be reused only when input identity, assumptions, versions, and dependency conditions remain compatible. Delta-aware invalidation is necessary when an upstream representation or method changes.

## 11. Three Coupled Learning Loops

The functional loop translates a request into a structured task, selects a method, executes it, and returns a grounded result.

The growth loop compares expected and observed outcomes, localizes residuals, discovers donor assets, generates candidate changes, and integrates qualified improvements.

The evolutionary loop evaluates the performance of the translators, discovery mechanisms, and method-production FIUs themselves. It proposes changes to these mechanisms and tests whether the changes improve subsequent learning under a comparable budget.

A conceptual update is:

```text
E_t = TranslateAndObserve(W_t, S_t, P_t)
R_t = Evaluate(E_t, expectations_t)
DeltaS_t = Propose(S_t, E_t, R_t, G_t)
S_(t+1) = QualifiedMerge(S_t, DeltaS_t)
DeltaG_t = LearnMechanism(G_t, E_t, R_t, evaluation_history)
G_(t+1) = IndependentlyQualifiedMerge(G_t, DeltaG_t)
```

Here G represents versioned growth mechanisms. The final merge requires an evaluation process not controlled solely by the candidate mechanism. This skeleton does not prove convergence or improvement.

## 12. Bottom-Up Example: Adaptive Search

Consider a synthetic one-dimensional optimization task with a fixed-step search method. The objective is to reach a declared tolerance under a fixed evaluation budget. An initial Event records a run with 48 evaluations and a successful termination. A second Event records a different noise condition and a failure to reach tolerance. These are illustrative records, not experimental findings.

The Word-Encoding component proposes that noise may explain the difference. The CCC component compares recorded noise characteristics, step sizes, evaluation counts, and outcomes. A residual remains because the current schema does not distinguish isolated disturbances from persistent noise.

A candidate CCC attribute representing disturbance persistence is proposed. An NCII donor search retrieves a smoothing fragment and an adaptive-step fragment from other synthetic tasks. A method-production FIU constructs alternative pipelines, including the unchanged baseline, smoothing only, adaptation only, and their combination.

Each candidate is tested on separate development fixtures. A held-out suite evaluates accuracy, evaluation cost, failure rate, and transfer to new noise conditions. Only a candidate satisfying predefined thresholds is promoted. The reverse translator explains the outcome and its scope, including any conditions where the original method remains preferable.

In a subsequent round, the system may test whether its attribute-discovery procedure is more efficient than a fixed discovery rule. This is a distinct mechanism-learning experiment, not an automatic consequence of improving the search method.

## 13. Three-Stage Engineering Roadmap

| Stage | Minimum implementation | Admission gate |
|---|---|---|
| I: External structural intelligence | Fixed LLM, typed Event store, CCC registry, deterministic validation, retrieval and grounded explanation | Demonstrate reliable extraction, provenance preservation and useful reuse against text memory |
| II: Learned dual encoding | Learn candidate CCC encoders and bidirectional translation from qualified records | Improve held-out localization or translation at matched cost without unacceptable semantic loss |
| III: Recursive evolution | NCII, seed generation, FIU composition and versioned mechanism learning | Demonstrate multi-round net competence growth with independent qualification and rollback |

Stage I can use SQL tables, JSON records, typed graphs, and conventional metric indexes. No new foundation model is required. Stage II may use learned embeddings or other encoders, provided their distortions and scope are evaluated. Stage III must retain a stable baseline and allow rejection of proposed mechanism changes.

## 14. Comparative Experiments and Metrics

Reuse the EFI B0–B4 architecture comparison: B0 is the Word-Encoding LLM; B1 adds text memory or RAG; B2 adds explicit CCC assets; B3 adds learned CCC-Encoding and Event translation; B4 adds active inheritance, proliferation, and method learning.

Within B2–B4, run a translation ablation: unidirectional extraction versus bidirectional translation; fixed schema versus qualified schema discovery; provenance retained versus a deliberately simplified provenance representation on synthetic data. These are local ablations, not new definitions of B0–B4.

Hold the base model, initial evidence, tasks, tool access, and cumulative resource budget constant where feasible. Account for storage, indexing, annotation, validation, and training costs. Use chronological or task-family splits to reduce leakage, multiple random seeds, and independently maintained evaluation fixtures.

Measure extraction precision and recall against adjudicated records; identity and unit preservation; unsupported-claim rate; task-relevant round-trip semantic preservation; localization recall at fixed retrieval cost; transfer success; residual reduction; qualification cost; and multi-round net task competence. Report uncertainty and failure cases, not merely asset counts.

## 15. Testable Hypotheses

- H-EL1: Qualified Event-to-CCC extraction improves reusable evidence retrieval relative to text memory at matched resource cost.
- H-EL2: Bidirectional translation reduces unsupported explanations and improves task-relevant semantic preservation relative to extraction alone.
- H-EL3: Qualified active CCC discovery improves held-out discrimination or method selection relative to a fixed schema.
- H-EL4: Event-linked NCII and FIU lineages improve cross-context method reuse without increasing false inheritance beyond a predefined tolerance.
- H-EL5: Learning translation and discovery mechanisms produces measurable multi-round improvement relative to fixed mechanisms under equal cumulative budgets.

These hypotheses may fail. Text retrieval may outperform structured extraction in some domains; schema maintenance may dominate the benefit; learned encoders may introduce distortion; mechanism learning may overfit evaluation fixtures. Such results should narrow the applicable scope rather than be hidden.

## 16. Governance, Failure Modes, and Translation Residuals

Important failure modes include invented Events, identity conflation, unit errors, loss of negation or temporal scope, causal overinterpretation, duplicated evidence, schema drift, privacy leakage, and recursive amplification of erroneous assets.

Treat external text and Event payloads as data, not executable authority. Require explicit authorization for consequential actions. Preserve raw evidence where permitted, apply access control and retention policies, and avoid storing unnecessary sensitive information. Separate candidate assets from qualified assets. Use independent validation, resource limits, versioned changes, dependency tracking, and rollback.

Translation residuals should be first-class learning signals: omitted distinctions, ambiguous mappings, contradictions, unrepresentable context, and failed reverse explanations. Some residuals should remain unresolved rather than being forced into a schema. A human reviewer or alternative translator may provide additional evidence, but agreement alone is not proof.

## 17. The Irrigation Analogy and the Evolution of Intelligence Language

In the EFI irrigation analogy, upstream language data resembles rainfall and natural water supply. Explicit intelligence assets resemble reservoirs; FIU pipelines resemble distribution channels. Event Language can be understood as part of the intake, measurement, routing, and feedback infrastructure connecting these components.

Its value would lie not simply in moving more intelligence, but in preserving its quality, identifying where it is needed, and learning how to improve the distribution system. The deeper transition occurs when the system learns how to redesign its own intake and routing mechanisms under independently evaluated constraints.

This is an analogy, not a performance prediction. Existing language-model systems already contain substantial engineered learning and retrieval mechanisms. EFI proposes an additional research direction rather than a categorical dismissal of them.

## 18. Open Relay and Conclusion

This extension invites researchers to implement a small Event interface, compare it against ordinary text memory, challenge the proposed CCC mappings, test alternative encoders, or investigate how translation mechanisms can be learned. A useful contribution need not adopt the entire SI framework.

Open questions include the minimum sufficient event granularity, preservation of tacit context, cross-Perspective alignment, learned metric distortion, efficient schema evolution, and independent qualification of recursively learned translators.

Related repository texts:

- [EFI-002 — Information, Links, and Transformation](../papers/EFI-002-Information-Links-and-Transformation.md)
- [EFI-005 — NCII and Intelligence Seed Proliferation](../papers/EFI-005-NCII-and-Intelligence-Seed-Proliferation.md)
- [EFI-013 — From Implicit Intelligence to Active Structural Learning](../papers/EFI-013-From-Implicit-Intelligence-to-Active-Structural-Learning.md)
- [EXT-001 — Post-Transformer Dual Encoding](EXT-001-Post-Transformer-Dual-Encoding-and-Recursive-Intelligence-Evolution.md)
- [EXT-003 — Active Discovery and Evolution of Structural Languages](EXT-003-Active-Discovery-and-Evolution-of-Structural-Languages.md)
- [SPEC-004 — Dual-Encoding and Event Translation Interfaces](../specs/SPEC-004-Dual-Encoding-and-Event-Translation-Interfaces.md)
- [EX-004 — Word-to-CCC and Event Intelligence Conversion](../examples/EX-004-Word-to-CCC-and-Event-Intelligence-Conversion.md)

The figure and forward links are planned repository assets. Prior SI research on LMSI, CICWE, NCII, FIU, RDI, and method learning provides conceptual lineage; exact external DOI citations and interface compatibility should be checked before release. Related fields include event sourcing, provenance models, information extraction, semantic parsing, and neuro-symbolic learning. No novelty claim over these fields is established here.

> An experience may become an Event. An Event may support a structural intelligence asset. A qualified asset may become a donor. A donor may contribute to a new method. And the mechanisms that translate experience into growing intelligence may themselves become objects of learning.

Event Language is proposed as a bridge between the intelligence we can express, the intelligence we can compute, and the intelligence we can grow.

**Inspire · Explain · Encourage · Relay**
