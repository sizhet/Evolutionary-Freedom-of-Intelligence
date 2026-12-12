# SI Structural Coverage Matrix

## Historical Structural Coverage, Intelligence Lifecycle Closure, and Open-Ended Growth

**Series:** Evolutionary Freedom of Intelligence (EFI)  
**Version:** v0.1.0  
**Date:** 2026-12-12  
**Status:** Conceptual inventory and proposed engineering audit; not a completed implementation audit.

![Historical SI structural coverage](../figures/Fig-003-Historical-SI-Structural-Coverage.png)

*Figure 3. Historical structural coverage as a research architecture, not a proof of completeness.*

## 1. Purpose and historical motivation

EFI emerged from a retrospective observation following the development of Node CCC Intelligence Inheritance (NCII): a substantial range of intelligence operations can now be discussed within a connected Structural Intelligence (SI) research vocabulary. The significance of this observation is not that every possible intelligence structure has been discovered. It is that representation, organization, localization, computation, qualification, inheritance, generation, and method evolution can increasingly be treated as cooperating parts of a lifecycle.

This document converts that observation into an inspectable inventory. It provides a map for identifying missing interfaces, comparing alternative architectures, choosing MVP experiments, and organizing research relay. It is a companion to [EFI-003](../papers/EFI-003-Historical-Structural-Coverage-of-SI.md), [EFI-004](../papers/EFI-004-Intelligence-Functional-and-Growth-Closures.md), and [SPEC-001](../specs/SPEC-001-Intelligence-Lifecycle-and-Coverage-Framework.md).

The inventory is selective rather than an exhaustive catalog of the historical SI repositories. Repository names and mechanism associations are research-lineage pointers; individual releases, DOI records, implementation maturity, and exact interface compatibility require separate verification.

## 2. Four distinct dimensions of coverage

| Dimension | Question | Required evidence |
|---|---|---|
| Structural coverage (S) | Can relevant objects, relations, contexts and transformations be expressed? | Explicit representations, semantics, counterexamples and conversion tests |
| Functional coverage (F) | Is there a proposed mechanism for a required operation? | Algorithm or interface, input/output contract, failure behavior |
| Lifecycle coverage (L) | Can operations cooperate across execution, learning and relay? | End-to-end traces, dependency checks, failure recovery and integration tests |
| Implementation coverage (I) | Does an executable implementation deliver the specified capability? | Versioned code, reproducible runs, tests and measured resource costs |

A mechanism may have broad structural coverage but narrow functional coverage. A complete-looking lifecycle diagram may conceal incompatible interfaces. An implementation may support a small task family without establishing generality. These dimensions must not be collapsed into one maturity score.

## 3. Foundational abstraction: information, links and transformation

Information and links provide a useful common abstraction across data systems, explicit structural models, language models and method assets. In SI, CCC-related representations organize information; links express relationships, dependencies, transitions and composition. Transformations operate on these structures and can themselves be represented as information and links.

This recursive representability motivates method learning: a transformation may become an object of comparison, inheritance, composition, qualification and improvement. It does not establish that every meaningful phenomenon is adequately represented by a particular CCC schema, nor that representation guarantees efficient computation.

| Role | Representative SI mechanisms | Open boundary |
|---|---|---|
| Information | CCC, Event, UTN | Ambiguity, uncertainty, missing context |
| Links and organization | SOS, Differential Trees, Calling Graph | Relation semantics, cycles, changing perspectives |
| Transformation | Methods, FIU, Calling Paths | Executability, composition and side effects |
| Transformation learning | MET, DGML-IFL, GRMI | Generalization, cost and evaluator independence |
| Transformation inheritance | NCII, IBMT | Conditional transfer and donor incompatibility |

See [EFI-002](../papers/EFI-002-Information-Links-and-Transformation.md).

## 4. Historical mechanism inventory

The following matrix records conceptual roles, not independently verified capabilities. Multiple mechanisms may address the same role; a role may require several mechanisms together.

| Research lineage or mechanism | Principal contribution to EFI | Coverage dimensions addressed | Remaining audit question |
|---|---|---|---|
| CCC / UTN / SOS | Typed information, naming and structural organization | S, F | Are identity, perspective and uncertainty preserved? |
| Differential Trees | Difference-based grouping, granularity and branching | S, F, L | Are branch criteria stable under new evidence? |
| CCC-Encoding / MSCWEA | Metric representation and two-stage localization | S, F | How much semantic distortion does encoding introduce? |
| CICWE | Comparison of word and CCC encoding; per-node roles | S, F | Which conversion semantics survive round trips? |
| Localization / MES-SI | Calling, echoing, grouping and weak-evidence accumulation | F, L | What are recall, cost and false exclusion rates? |
| Per-Node Intelligence | Localized computation and selection at structural nodes | S, F | When do local decisions conflict with global objectives? |
| Two-Ways CCC / CEVI | Bidirectional comparison and qualification | F, L | Are comparison criteria calibrated and context-specific? |
| Calling Graph / Calling Paths | Dependency, procedural and compositional organization | S, F, L | Are execution and failure semantics explicit? |
| CDE | Differential change and controlled publication | F, L | Can dependent assets be safely migrated or rolled back? |
| MTE | Qualification constraints and low-cost exclusion | F, L | Are valid alternatives incorrectly excluded? |
| RDI | Residual localization, direction and active observation | S, F, L | Can residuals distinguish observation from method failure? |
| TCI | Trajectory channels, cross-sections and switching | S, F, L | Are channel boundaries and transitions reliable? |
| MET | Method evolution and transfer as learning objects | S, F, L | Can learned methods generalize beyond training tasks? |
| DGML-IFL | Counterexample-driven growing method learning | F, L | Does feedback improve net competence across rounds? |
| IBMT | Imitation-based method transfer | F, L | Which donor conditions govern transfer? |
| GRMI | Growing rules and methods; confidence-based organization | S, F, L | How are conflicting rules and confidence handled? |
| Generative Method Seeds | Candidate method fragments and generative starting points | S, F, L | Does proliferation yield useful diversity rather than redundancy? |
| FIU | Recursive flow composition, mother-child units and reuse | S, F, L | Are dependencies, resource budgets and lineage preserved? |
| NCII | Partial, full and conditional intelligence inheritance | S, F, L | Can weak inheritance evidence be calibrated? |
| LMSI | Language-mediated intelligence and Language Scaling | S, F, L | Can structural language evolution preserve interoperability? |
| MI-SESI / MCN-MLP | Domain integration and method proliferation | S, F, L | Do historical replay and held-out tasks support transfer? |
| EFI | Coupled lifecycle and growth closure; learning growth mechanisms | S, F, L | Does integrated recursive growth produce net benefits? |

No I designation is assigned on the basis of this conceptual inventory alone. This does not imply that prior implementations do not exist; it means they have not been audited for this document.

## 5. Intelligence lifecycle coverage matrix

The LC identifiers below follow the proposed SPEC-001 lifecycle organization. The coverage column identifies a design-level mapping, not a conformance result.

| ID | Lifecycle function | Candidate mechanisms | Minimum acceptance test | EFI research linkage |
|---|---|---|---|---|
| LC01 | Observe and Express | Event, CCC, UTN | Preserve observation, context, precision and provenance | H09, R08 |
| LC02 | Encode and Compare | CCC-Encoding, CEVI, CICWE | Measure retrieval recall and semantic distortion | H08, R09 |
| LC03 | Organize | SOS, Differential Trees | Insert, branch and revise without losing identity | H18, R01 |
| LC04 | Localize | MES-SI, metric index | Recover relevant candidates under bounded search cost | H08, R09 |
| LC05 | Select and Route | Per-Node Intelligence, TCI | Route under explicit constraints; report abstention | H03, R05 |
| LC06 | Compose and Execute | Calling Graph, FIU | Execute compatible components; handle failed child calls | H02, R02 |
| LC07 | Evaluate | Two-Ways CCC, MTE | Independent evaluation; record false acceptance and rejection | H15, R15 |
| LC08 | Localize Residuals | RDI, DGML-IFL | Distinguish task, production and learning residuals | H06, R07 |
| LC09 | Inherit | NCII, IBMT | Qualify donor fragments under receiver conditions | H01, R03 |
| LC10 | Generate | Generative Method Seeds, GRMI | Measure qualified novel candidates per resource unit | H02, R04 |
| LC11 | Learn Methods | MET, DGML-IFL, FIU | Improve held-out task performance over repeated rounds | H04, R06 |
| LC12 | Integrate and Evolve | CDE Publication Gate, versioned assets | Publish, invalidate dependencies and restore a prior version | H16, R15 |
| LC13 | Learn Growth Mechanisms | Recursive FIU, proposed EMA role | Improve method-learning efficiency under fixed evaluator | H05, R06 |
| LC14 | Relay and Inherit across Systems | LMSI, NCII, Collective Learning | Receiver independently requalifies transferred assets | H12–H14, R13–R14 |

H and R identifiers abbreviate EFI-H and EFI-R. Their definitions are maintained in [TESTABLE-HYPOTHESES.md](TESTABLE-HYPOTHESES.md) and [OPEN-RESIDUALS-AND-RELAY.md](OPEN-RESIDUALS-AND-RELAY.md). The mappings are proposed traceability links, not one-to-one equivalences.

## 6. Functional closure and growth closure

![Functional and growth closures](../figures/Fig-004-Intelligence-Functional-and-Growth-Closures.png)

The functional closure connects representation and localization, selection and composition, execution and observation, and outcome evaluation. It answers whether a system can perform and assess a task within a specified environment.

The growth closure connects residual localization, selective inheritance and generation, probing and qualification, and controlled integration. It answers whether experience can produce reusable changes to the intelligence system.

A further recursive loop makes the mechanisms of growth themselves learning objects. The loop must remain subject to independent evaluation and authorization. A system cannot establish the value of its own changes merely by changing its acceptance criteria.

| Closure | Minimum trace | Failure condition |
|---|---|---|
| Functional | Input → method → execution → observation → evaluation | Missing evidence or unhandled failure |
| Growth | Residual → donor/seed → candidate → qualification → versioned integration | Unqualified publication or loss of provenance |
| Recursive growth | Learning residual → mechanism delta → independent trial → authorized integration | Self-authorization or no measurable improvement |
| Collective relay | Qualified package → receiver localization → adaptation → receiver qualification | Unconditional trust or incompatible transfer |

Closure of the growth mechanism does not imply closure of the evolutionary space.

## 7. NCII and the transition beyond mutation

Earlier gap-bridging approaches emphasized modifying an existing structure to reach a missing target. Mutation remains useful, particularly when a local change is cheap and the search landscape is favorable. NCII expands the candidate supply by allowing selective inheritance from multiple sources, including incomplete and weakly supported donor fragments.

| Growth operator | Source of candidate variation | Qualification focus |
|---|---|---|
| Local mutation | Existing asset | Local validity and side effects |
| Selective inheritance | Donor fragments | Applicability and evidence |
| Cross-context transfer | Other tasks or perspectives | Context mismatch |
| Recombination | Multiple assets | Interface compatibility |
| Generative synthesis | Seeds and generative mechanisms | Novelty, correctness and cost |
| Active discovery | New observations or structural distinctions | Evidence and semantic stability |
| Recursive method learning | Production and learning mechanisms | Held-out net growth and governance |

These operators overlap and are not an exhaustive taxonomy. Weak evidence permits candidate generation, not automatic acceptance. See EX-001 and EX-002 for proposed comparisons.

## 8. Recursive coverage of learning objects

| Level | Object of inheritance and learning | Candidate support | Evidence needed |
|---|---|---|---|
| L0 | Knowledge, observations and results | CCC, Event, SOS | Faithful representation and retrieval |
| L1 | Task methods | Calling Paths, FIU, MET | Reusable task competence |
| L2 | Methods for producing methods | Seeds, NCII, FIU | Qualified method yield |
| L3 | Method-learning mechanisms | DGML-IFL, recursive FIU | Improved learning efficiency |
| L4 | Mechanisms for improving evolution | Proposed evolutionary mechanism assets | Independently measured improvement of learning mechanisms |

L4 is a research target, not an established capability. The levels describe roles rather than necessarily separate models or physical layers. A single implementation may realize several roles. EX-003 and EX-006 provide proposed experimental paths.

## 9. Dual encoding and active structural discovery

![Post-Transformer dual encoding architecture](../figures/Fig-013-Post-Transformer-Dual-Encoding-Architecture.png)

The proposed Word-Encoding LLM plus CCC-Encoding intelligence architecture connects linguistic competence with explicitly organized structural experience. The CCC side may initially be an external engine and later include a learned encoder; it need not be a second large language model.

| Interface | Coverage target | Main unresolved issue |
|---|---|---|
| Word → Event | Extract observations, actions and conditions | Unsupported extraction and ambiguity |
| Event → CCC/Link/SOS | Organize computable experience | Missing schema and perspective |
| CCC → metric representation | Efficient candidate localization | Distortion and stale indices |
| Structural assets → Event → Word | Explain and communicate evidence | Semantic loss and fabricated certainty |
| Residual → Language Delta | Learn improved structural expressions | Compatibility and qualification |
| Experience → Method Delta | Learn reusable transformations | Transfer and generalization |

The irrigation analogy motivates this design: language-derived intelligence is analogous to a water supply, while structural accumulation, routing and reuse are analogous to engineered irrigation. Recursive learning may improve the infrastructure itself. Existing LLMs already involve substantial engineering; the analogy is not a literal distinction between natural and engineered systems or evidence of increased output.

## 10. Evidence status and coverage notation

Use the E0–E4 evidence scale from [CLAIMS-AND-EVIDENCE.md](CLAIMS-AND-EVIDENCE.md): E0 articulated; E1 designed; E2 demonstrated; E3 compared; E4 replicated. Evidence is scoped to a claim, version, environment and test protocol. A successful component test does not promote a general architectural claim.

For this inventory, use a separate coverage audit notation:

- U: unassessed; evidence not inspected.
- P: proposed mapping; candidate mechanism identified.
- T: tested for a declared contract and scope.
- F: failed a declared test; retain the counterexample.
- N/A: outside the declared scope, with rationale.

P is not a numerical maturity level. The lifecycle rows in Section 5 are P at the mapping level; implementation audit status remains U. A design may be E1 while a particular interface remains U. These codes are proposed local audit fields, not replacements for the evidence registry.

## 11. Coverage registry record

The following illustrative JSON records a proposed mapping. It does not report a completed test.

```json
{
  "coverage_id": "EFI-COV-LC09-001",
  "lifecycle_role": "LC09",
  "mechanism": "NCII selective inheritance",
  "scope": "synthetic bounded search tasks",
  "dimensions": {"S": "P", "F": "P", "L": "P", "I": "U"},
  "claim_refs": ["EFI-C05"],
  "hypothesis_refs": ["EFI-H01"],
  "residual_refs": ["EFI-R03"],
  "required_tests": ["conditional_transfer", "incompatible_donor_rejection"],
  "evidence_refs": [],
  "evidence_state": "E1",
  "implementation_version": null,
  "audit_status": "not_run",
  "limitations": ["No measured transfer benefit"],
  "next_relay": "Implement EX-001 comparison"
}
```

An audit record should also retain the contract version, evaluator version, resource budget, test environment, dependency references and counterexample references when available. Unknown fields must not be silently replaced by positive evidence.

## 12. Measuring coverage without claiming completeness

For a declared task family and a fixed set of applicable requirements R, report the tested fraction |T|/|R| and passed fraction |P_pass|/|R| separately. Report unassessed, failed and excluded requirements with their reasons. Freeze the denominator before comparing architectures; new requirements discovered during testing should be recorded as a versioned expansion rather than silently changing the comparison.

These fractions measure a finite checklist, not the fraction of all possible intelligence. Report per-dimension results and critical failures separately. Do not average away a failed evidence-preservation or authorization contract. Report confidence intervals for stochastic performance measures, and preserve the costs of achieving coverage.

## 13. Coverage counterexamples and stress tests

| Fixture | Expected audit behavior |
|---|---|
| Two structurally similar donors with incompatible constraints | Reject or defer transfer; preserve both donor conditions |
| Missing observation precision | Record uncertainty rather than assert equivalence |
| Contradictory evidence across perspectives | Retain conflict and localize its source |
| Learned encoding misses a rare valid donor | Measure false exclusion; permit evidence drilldown or fallback |
| Child FIU exceeds its allocated budget | Stop safely and record partial execution |
| Revoked asset has dependent methods | Invalidate or requalify dependents |
| Proposed learner changes its own acceptance threshold | Require independent authorization; prevent self-certification |
| Receiver lacks a required capability | Reject, adapt or defer relay package |
| New task cannot be expressed in current schema | Register representation residual and propose a language delta |

Passing these fixtures would establish only the declared contract behavior. Novel failures should extend the inventory.

## 14. Traceability to the MVP roadmap

| Wave | Coverage focus | Example / comparison |
|---|---|---|
| W0 | LC01, LC07, LC12; shared contracts and governance | Failure fixtures, independent evaluator |
| W1 | LC08–LC10; inheritance and generation | EX-001, EX-002; G0–G4 |
| W2 | LC01–LC05; external structural intelligence | EX-004, EX-005; B0–B2 |
| W3 | LC06, LC11, LC13; recursive method learning | EX-003; C0–C3 |
| W4 | LC02, LC04; learned encoding and language evolution | EX-005; B2–B3 |
| W5 | Integrated LC01–LC13 | EX-005; B3–B4 and C ablations |
| W6 | LC14; collective and intergenerational relay | EX-006; I0–I4, CL0–CL4 |
| W7 | Cross-domain lifecycle integration | MI-SESI historical replay; RDI observation tasks |

These are focal mappings; each wave also depends on earlier shared contracts. Admission gates and experimental protocols remain governed by [MVP-VALIDATION-ROADMAP.md](MVP-VALIDATION-ROADMAP.md). A failed wave need not prevent unrelated component research.

## 15. External comparative coverage

SI mechanisms should be compared with strong external alternatives, including adaptive evolutionary search, case-based adaptation, library-learning program synthesis, meta-learning, agent skill libraries and strong retrieval architectures. See [BASELINES-AND-RELATED-WORK.md](BASELINES-AND-RELATED-WORK.md).

Use the same functional requirements, task distributions, evaluator and resource accounting. An external architecture need not adopt SI terminology to satisfy a requirement. Record equivalent capabilities and genuinely different mechanisms. Where an external mechanism performs better, investigate its conditions of advantage and whether it can become a qualified donor.

Coverage is a comparative research instrument, not a claim of exclusive ownership or universal superiority.

## 16. Historical closure and open residuals

The historical insight behind EFI is that a growing collection of SI mechanisms now supports a plausible architecture for both performing intelligence and learning how to produce intelligence. The combination of NCII, generative seeds and recursive FIU organization makes the growth space richer than local mutation alone as a design proposition.

The most important remaining residuals include structural expressiveness under novel tasks (R01), lifecycle failure closure (R02), inheritance calibration (R03), useful proliferation (R04), recursive net benefits (R06), event fidelity (R08), and independent governance (R15). None is resolved by adding a row to this matrix.

Finite resources, incompatible objectives, semantic uncertainty and evaluation limits can constrain or terminate particular growth processes. EFI's evolutionary freedom proposition concerns the possibility of discovering and qualifying new mechanisms, not guaranteed unbounded progress or metaphysical free will.

## 17. Research relay and release audit

A contributor may challenge a representation, supply a missing lifecycle interface, implement a component, test an alternative mechanism, reproduce a comparison or identify a counterexample. Each contribution should identify the affected coverage row, its scope, evidence, costs, limitations and dependencies.

Before release, reconcile this matrix with the exact versions of SPEC-001 and the claims, hypothesis and residual registries. Verify historical repository titles, DOI metadata, relative links, and figure labels. Before promoting implementation coverage, inspect executable artifacts and run the declared tests. Preserve disagreements as explicit alternative mappings rather than forcing a premature unified taxonomy.

This document does not certify the historical repositories, and the planned figures are not experimental evidence.

## 18. Conclusion

Structural coverage is not the end of structural research. It is an infrastructure for discovering new structures, new methods and new mechanisms of intelligence growth.

The proposed historical coverage of SI is most valuable when it makes its own limitations visible and actionable. A missing representation can become a language-learning residual. A failed inheritance can become a qualification-learning residual. A costly learning process can become an evolutionary-mechanism residual. Each may become a new research seed.

> Close the interfaces of the intelligence lifecycle, not the space of intelligence evolution.

The purpose of EFI is to investigate whether intelligence can progressively learn how to expand its own qualified evolutionary possibilities, while retaining evidence, resource discipline and openness to alternatives.
