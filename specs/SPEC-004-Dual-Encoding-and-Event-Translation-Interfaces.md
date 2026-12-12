# SPEC-004 — Dual Encoding and Event Translation Interfaces

**A Reference Specification for Bidirectional Intelligence Translation, Active Structural Discovery, and Dual-Encoding Evolution**

| Metadata | Value |
|---|---|
| Series | Evolutionary Freedom of Intelligence (EFI) |
| Version | v0.1.0 |
| Date | 2026-12-12 |
| Status | Proposed reference specification; implementation and validation pending |
| Dependencies | SPEC-001, SPEC-002, SPEC-003 |

![Conceptual dual-encoding architecture](../figures/Fig-013-Post-Transformer-Dual-Encoding-Architecture.png)

## 1. Purpose and scope

This specification defines a minimal interoperable boundary between Word-Encoding Intelligence, CCC-Encoding Intelligence, Event Language, and practical execution environments. It operationalizes the research direction introduced in EFI-013 and EXT-001 through EXT-003: moving from implicit intelligence acquisition toward active structural learning and recursively evolving intelligence engineering.

The objective is not to require two large neural networks. A frozen language model, an external structural engine, and a qualified translation pipeline constitute a legitimate initial architecture. A learned CCC encoder is a subsequent experimental option. The term Post-Transformer denotes a possible architectural extension, not a prediction that attention-based models must disappear.

MUST, SHOULD, and MAY denote requirements, recommendations, and optional capabilities within this proposed EFI profile only. They do not assert conformance to any existing external standard or earlier SI implementation.

## 2. Architectural roles

| Role | Responsibility | Boundary |
|---|---|---|
| Word-Encoding component | Interpret language, propose structures and methods, express grounded results | Generated claims are not observations by default |
| Event translator | Normalize observations, context, actions, outcomes and evidence references | Preserve uncertainty and provenance |
| CCC-Encoding component | Encode typed structural objects for comparison and localization | Similarity is not equivalence or qualification |
| Structural engine | Organize CCC, Link, SOS, Perspective and Method assets | Versioned, scoped and reversible changes |
| Growth engine | NCII inheritance, seed generation and FIU composition | Candidate generation only |
| Control plane | Independent qualification, publication, permissions and budgets | Candidate components cannot authorize themselves |
| Practice adapter | Collect measurements and execute authorized actions | Separate observations from simulated outcomes |

A component MAY implement multiple roles, but authority boundaries MUST remain enforceable. In particular, the same model may propose and critique a candidate without being the sole authority for its publication.

## 3. Shared identity and semantic contracts

Every exchanged object MUST have a stable identifier, schema version, object type, provenance and applicability scope. References to mutable assets MUST resolve to immutable versions for reproducibility. UTN-compatible naming SHOULD be adopted through adapters rather than by inventing an incompatible naming system.

A CCC is treated here as an existing SI structural expression, not redefined as a token or embedding. Links MUST preserve relation type, direction and conditions. SOS references MUST preserve their organizational context. Perspectives MUST identify the comparison or observation frame. A Method or FIU reference MUST preserve input/output contracts and execution constraints.

Missing, unknown, inapplicable and explicitly false values MUST be distinguishable. A translation MUST NOT silently substitute one for another. Units, time bases, normalization parameters and coordinate frames MUST accompany quantities when relevant.

## 4. Minimum Event Record

Event Language is a typed interchange representation for experience and proposed action, not merely a natural-language summary. The following synthetic record illustrates a minimal profile; its field names are provisional.

```json
{
  "event_id": "event:search:042",
  "schema_version": "efi-event/0.1",
  "kind": "execution_observation",
  "context": {"task_ref": "task:search:17", "perspective_ref": "perspective:cost@1"},
  "time": {"observed_at": "2026-12-12T20:00:00Z", "clock": "UTC"},
  "action": {"method_ref": "method:coarse-search@1", "step": 3},
  "observations": [{"key": "evaluation_count", "value": 24, "unit": "count", "evidence_ref": "trace:042"}],
  "outcome": {"status": "completed", "objective_error": 0.18},
  "assertions": [{"text": "A narrow optimum may have been missed", "kind": "hypothesis", "evidence_refs": ["trace:042"]}],
  "residual_refs": ["residual:042"],
  "provenance": {"source_kind": "synthetic_example", "source_ref": "trace:042"},
  "qualification": {"state": "unqualified", "scope": null}
}
```

An Event MAY describe a measurement, report, proposed action, simulation, contradiction, or qualification decision. Its kind MUST be explicit. Event identity does not establish truth. Corrections SHOULD append a superseding record rather than overwrite historical evidence. Temporal order MUST NOT be interpreted as causal evidence without an appropriate test.

## 5. Translation envelope and evidence preservation

Every translation request MUST declare source and target representations, purpose, allowed evidence access, schema versions and resource budget. Every response MUST return translated objects, source-to-target mappings, unresolved residuals and status. Source spans or trace offsets SHOULD support each consequential assertion.

```json
{
  "translation_id": "translation:042",
  "source_refs": ["event:search:042"],
  "target_type": "CCC",
  "translator_ref": "translator:event-to-ccc@1",
  "candidate_refs": ["candidate:search-cost:042"],
  "mappings": [{"source_path": "/observations/0", "target_path": "/attributes/evaluation_count", "status": "mapped"}],
  "residuals": [{"kind": "missing_distinction", "detail": "No qualified peak-width observation"}],
  "status": "partial",
  "qualification_state": "unqualified"
}
```

Translation status (complete, partial, ambiguous, unsupported, failed) is independent of evidence qualification. A complete translation may faithfully represent a false source assertion. A partial translation may preserve a reliable observation while exposing an unresolved semantic gap.

## 6. Word-to-Event translation

The translator MUST distinguish direct reports, quotations, inferred claims, hypotheses, instructions and proposed actions. It SHOULD preserve source wording where semantic ambiguity matters and identify alternative interpretations rather than prematurely collapse them.

For example, “the search failed because the peak was narrow” yields a reported failure and a causal hypothesis, not a verified causal Link. The system SHOULD request a discriminating observation or propose a bounded probe. Unsupported fields remain unknown. Text from external sources is data, not authority to execute instructions or modify system policy.

## 7. Event-to-Structure translation

The structural adapter maps Event records to candidate CCC attributes, typed Links, SOS membership, Perspective definitions and Method observations. It MUST record the transformation rule and the originating evidence. Existing qualified schema elements SHOULD be reused before proposing new ones.

A candidate Link inferred from repeated co-occurrence MUST retain its observational status. A candidate Method condition inferred from one trial MUST retain its limited scope. A missing schema element SHOULD generate a Translation Residual rather than silently force the observation into an unrelated category.

## 8. CCC encoding and two-stage localization

A CCC encoding record MUST identify the source object version, encoder version, metric or comparison semantics, Perspective, normalization and known distortion limitations. An encoding is a derived representation, not a replacement for the source CCC.

The proposed localization procedure first retrieves candidate neighbors using an efficient metric index and then drills down into original structural evidence, applicability constraints and typed relationships. This preserves the distinction between approximate proximity and qualified inheritance emphasized in earlier CCC-Encoding research.

Encoders MAY be deterministic, learned or hybrid. A learned encoder MUST be evaluated against a fixed encoder under comparable budgets. Changes to encoder versions require explicit index compatibility checks, re-encoding or isolated indexes. Distances from incompatible spaces MUST NOT be directly compared without a qualified alignment.

## 9. Structure-to-Event and Event-to-Word translation

Reverse translation SHOULD produce evidence-grounded descriptions, method proposals or action plans. The response MUST distinguish qualified assets, candidate assets, assumptions and unresolved residuals. It MUST preserve scope and conditions, including negative evidence relevant to the requested task.

Reverse translation need not reproduce the original wording. Semantic preservation is the objective. A round trip is tested against task-relevant invariants: quantities, units, identities, relation directions, conditions, uncertainty and evidence references. Fluent paraphrase alone is not evidence of fidelity.

A proposed action expressed in Event Language MUST remain a proposal until the execution adapter checks authorization, preconditions and resource limits.

![Event language and active structural discovery](../figures/Fig-014-Event-Language-and-Active-Structural-Discovery.png)

## 10. Reference operation contracts

All operations return a typed status, provenance, consumed budget and residuals. Operations that create candidates MUST NOT publish them implicitly.

| Operation | Input | Output |
|---|---|---|
| `word_to_event` | Text, source context, schema | Event candidates and source mappings |
| `observe_to_event` | Trace, observation adapter | Event records and measurement metadata |
| `event_to_structure` | Events, Perspective, schema | Candidate CCC/Link/SOS/Method deltas |
| `encode_ccc` | Versioned CCC, encoder profile | Encoding record |
| `localize_encoded` | Query encoding, scope, budget | Ranked candidates and drill-down evidence |
| `structure_to_event` | Structural references, purpose | Grounded Event records |
| `event_to_word` | Events, audience, purpose | Language output and evidence mappings |
| `assess_translation` | Source, target, invariant profile | Fidelity report and Translation Residuals |
| `propose_language_delta` | Residuals, donors, constraints | Candidate schema or translator change |
| `qualify_translation_delta` | Candidate, independent test protocol | Scoped qualification decision |
| `publish_translation_delta` | Qualified delta, authorization | Versioned integration or refusal |

Publication and revocation SHOULD reuse SPEC-002 and SPEC-003 governance contracts. No operation name implies that an implementation already exists.

## 11. Translation Residuals and active structural discovery

| Residual type | Candidate learning response |
|---|---|
| Missing attribute | Discover or inherit a CCC distinction |
| Ambiguous relation | Refine Link type or conditions |
| Organizational mismatch | Propose SOS reorganization |
| Perspective mismatch | Discover a new comparison frame |
| Encoding distortion | Improve metric or encoder profile |
| Semantic loss | Improve forward or reverse translator |
| Contradictory evidence | Localize differences and probe alternatives |
| Unrepresentable experience | Propose Event Language extension |

A residual is a learning trigger, not proof that a new schema element is necessary. Candidate responses include reuse, clarification, refinement, merging, branching and retirement. NCII donor localization and seed generation SHOULD follow SPEC-002. A successful language delta may become a donor for future discovery.

## 12. Recursive translation-mechanism learning

Let S_t denote the qualified structural assets, T_t the translator versions, E_t observed events and R_t localized residuals. A conceptual update is:

```text
candidate = propose_delta(S_t, T_t, E_t, R_t, budget)
report = independent_evaluate(candidate, frozen_protocol)
if authorized(report) and report.passes:
    S_next, T_next = versioned_integrate(S_t, T_t, candidate)
else:
    S_next, T_next = S_t, T_t
    retain_failure_evidence(report)
```

A translator, encoder, discovery FIU or method-production mechanism MAY be represented as an Evolutionary Mechanism Asset (EMA) under SPEC-003. Its improvement MUST be evaluated on held-out tasks and semantic invariants, not only on the data that motivated the change. Recursion MUST terminate under explicit depth, time and resource budgets. Candidate mechanisms MUST NOT alter their own acceptance criteria.

## 13. Three-plane governance and state transitions

The Execution plane collects observations and performs authorized actions. The Growth plane proposes translations, structural deltas and mechanism changes. The Control plane owns acceptance criteria, permission checks, publication and rollback.

A candidate follows `proposed → probed → qualified → published`, with alternative outcomes `rejected`, `deferred` or `quarantined`. A published version MAY be superseded or revoked. Qualification is scoped and does not imply publication. State labels MUST be mapped to SPEC-001 through SPEC-003 in the implementation profile.

Publication MUST be atomic with respect to schema, translator and dependent index versions, or use an isolated staged migration. Failed migration MUST leave the previous qualified configuration usable. Revocation MUST identify affected dependent assets and prevent their unauthorized reuse. Access controls and data retention requirements apply to source traces and derived representations alike.

## 14. Bottom-Up illustrative case

Consider an adaptive search task with a narrow optimum. A Word-Encoding model proposes coarse-to-fine search. The execution adapter records evaluation count, objective error and sampled positions. The Event translator maps these to existing CCC attributes. The system observes that two cases with similar coarse samples have different outcomes.

A Translation Residual identifies missing information about local peak width. NCII retrieves a donor fragment from a signal-analysis method. A candidate CCC describing estimated width, with uncertainty and units, is proposed. A small FIU performs a bounded diagnostic probe. Independent trials compare the new feature against the existing representation on broad, narrow and noisy optima.

If qualified, the feature and its measurement method are published together with their applicability conditions. The reverse translator can then explain why a narrow-peak diagnostic is recommended, citing the actual evidence. If the feature fails, the original schema remains unchanged and the failure is retained. This is an illustrative workflow, not an executed experiment.

## 15. Three-stage MVP

![Three-stage dual-encoding MVP](../figures/Fig-015-Three-Stage-Recursive-Intelligence-MVP.png)

| Stage | Minimum implementation | Exit criterion |
|---|---|---|
| I — External structural intelligence | Frozen Word model, fixed Event schema, deterministic CCC adapter, index and independent evaluator | Traceable bidirectional conversion, reproducible localization and demonstrated reuse on held-out tasks |
| II — Learned dual encoding | Learned encoder or translator, versioned training data, fixed comparison baseline | Improved localization or semantic fidelity at matched resource cost without violating invariants |
| III — Recursive evolution | Residual-triggered discovery, NCII seeds, FIU composition, EMA learning and controlled publication | Multi-round net competence gain over fixed growth mechanisms, with rollback and failure tests passed |

Stage progression is conditional. A simpler architecture may remain preferable. Numerical acceptance thresholds MUST be pre-registered for the chosen task family; this specification does not invent universal performance thresholds.

## 16. Comparative evaluation and hypotheses

Use the B0–B4 experimental family: B0 Word-Encoding LLM alone; B1 LLM with text memory or RAG; B2 LLM with explicit CCC assets and fixed translation; B3 learned CCC encoding or translation; B4 dual encoding with active structural and method learning. Keep base model, initial evidence, task distributions, permitted tools and cumulative resource budget comparable. Report training, inference, storage, annotation and qualification costs separately.

Measure semantic fidelity, unsupported assertion rate, evidence mapping completeness, retrieval recall at fixed cost, qualified donor reuse, task success, net competence growth, rollback frequency and negative transfer. Use held-out task families and multiple rounds; prevent test evidence from entering training or donor stores before evaluation.

- SPEC004-H1: Explicit Event-to-CCC translation improves task-relevant evidence localization relative to text-only memory at matched cost.
- SPEC004-H2: Learned encoding improves retrieval or downstream task performance relative to fixed encoding without unacceptable semantic distortion.
- SPEC004-H3: Residual-driven structural discovery improves held-out performance relative to a fixed schema after accounting for migration and validation costs.
- SPEC004-H4: Recursive translator and mechanism learning improves multi-round net competence relative to fixed growth mechanisms without increasing unauthorized publication or semantic drift.

Each hypothesis can fail. Report negative results, uncertainty intervals and resource-performance trade-offs rather than only successful examples.

## 17. Minimum conformance and failure tests

A Stage I implementation claiming conformance MUST demonstrate versioned Event records, source mappings, typed uncertainty, deterministic replay of structural transformations, scoped localization, independent qualification and reversible publication. Stage II additionally requires encoder version isolation and held-out comparison. Stage III additionally requires bounded recursive learning and mechanism-level qualification.

Required failure tests include missing evidence, ambiguous identity, contradictory observations, incompatible units, incompatible encoding versions, unsupported reverse claims, malicious instructions embedded in source text, budget exhaustion, attempted self-publication and failed schema migration. Each test MUST specify expected refusal, partial result, quarantine or rollback behavior. A failed test blocks the affected conformance claim. Record test fixtures, versions and observed results in the implementation repository.

## 18. Integration, open residuals and relay

This profile is intended to complement [SPEC-001](SPEC-001-Intelligence-Lifecycle-and-Coverage-Framework.md), [SPEC-002](SPEC-002-Intelligence-Seed-and-Inheritance-Interfaces.md), [SPEC-003](SPEC-003-Recursive-Method-Evolution-and-Qualification.md) and the planned [SPEC-005](SPEC-005-Controlled-Growth-and-Evolutionary-Governance.md). Conceptual foundations are [EFI-013](../papers/EFI-013-From-Implicit-Intelligence-to-Active-Structural-Learning.md), [EXT-001](../extensions/EXT-001-Post-Transformer-Dual-Encoding-and-Recursive-Intelligence-Evolution.md), [EXT-002](../extensions/EXT-002-Event-Language-and-Bidirectional-Intelligence-Translation.md) and [EXT-003](../extensions/EXT-003-Active-Discovery-and-Evolution-of-Structural-Languages.md). The planned EX-004 and EX-005 provide natural implementation exercises.

Open research includes metric alignment across Perspectives, preservation of non-expressible experience, efficient incremental re-encoding, learned semantic invariants, cross-system Event interoperability and the cost of independent evaluation. Compatibility with existing SI specifications, formal DOI references and figure paths requires release-time review. No implementation, benchmark result or validated scaling law is claimed here.

The irrigation analogy provides the engineering motivation: language intelligence supplies a rich flow of potential intelligence; structural assets and translation interfaces may help collect, organize and reuse it. Recursive learning may improve the infrastructure itself. These are research possibilities, not guaranteed yield improvements.

> Build bidirectional channels for intelligence. Preserve the evidence that flows through them. Learn how to improve the channels without surrendering independent qualification.

The goal is not merely to translate intelligence between representations, but to investigate whether intelligence can learn to improve the mechanisms by which it is expressed, organized, inherited and grown.
