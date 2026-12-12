# SPEC-003 — Recursive Method Evolution and Qualification

## A Reference Specification for Recursive Method Learning, Evolutionary Mechanism Assets, and Controlled Intelligence Growth

**Series:** Evolutionary Freedom of Intelligence (EFI)  
**Version:** v0.1.0  
**Date:** 2026-12-12  
**Status:** Proposed reference specification; implementation and empirical validation pending.

![Pipeline and recursive method learning](../figures/Fig-008-Pipeline-and-Recursive-Method-Learning.png)

## 1. Purpose and scope

This specification defines a reference contract for learning task methods, learning method-production mechanisms, and learning how to improve those mechanisms. It connects the lifecycle framework of SPEC-001 and the seed and inheritance interfaces of SPEC-002 to recursive method evolution.

The central engineering proposition is that a successful process for producing intelligence may itself become a reusable, inheritable and improvable intelligence asset. Recursive learning does not imply unlimited execution, autonomous authority expansion, or guaranteed improvement. Every promoted change remains subject to independently controlled qualification.

The terms MUST, SHOULD and MAY indicate proposed conformance requirements within this specification, not claims about existing implementations. Earlier SI interfaces remain authoritative within their respective repositories until compatibility is established.

## 2. Three levels of method intelligence

| Level | Learning object | Typical residual | Candidate output |
|---|---|---|---|
| A: Task-method intelligence | Method for solving a task | Prediction error, execution failure, excess cost | Revised task method |
| B: Method-production intelligence | Process for finding, inheriting, generating and qualifying methods | Low candidate yield, repeated failed search | Revised production FIU |
| C: Evolutionary mechanism intelligence | Process for improving method-production and learning mechanisms | Slow adaptation, ineffective learning policy | Revised evolutionary mechanism |

These levels describe functional roles rather than a rigid hierarchy of software components. A FIU may serve different roles in different contexts. Recursion occurs when a method-production or learning mechanism becomes an explicit learning target. Merely repeating a fixed generator does not establish Level C learning.

## 3. Architectural dependencies

- SPEC-001 supplies lifecycle capabilities LC08–LC14, coverage records and plane boundaries.
- SPEC-002 supplies donor localization, selective inheritance, seed generation, probing and publication contracts.
- MET and DGML-IFL motivate method learning and counterexample-driven localization.
- FIU motivates recursive composition, mother–child relationships and learning both process and product.
- NCII motivates partial, full and conditional inheritance from multiple donors.
- RDI motivates residual localization and directional exploration.
- CDE motivates a publication gate; MTE and Two-Ways CCC motivate constrained qualification and counterexample testing.

These are conceptual alignments, not certified interoperability statements. Adapters MUST preserve source identifiers, semantic conditions, versions and evidence provenance. UTN identifiers SHOULD be reused where compatible.

## 4. Evolutionary Mechanism Asset (EMA)

An EMA is a proposed asset role for a versioned method that produces or improves other methods or learning mechanisms. It is not a new irreducible SI primitive. It MAY be represented by a FIU, Calling Graph, executable policy, or a hybrid structure.

An EMA MUST identify its target level, input and output contracts, applicable contexts, dependencies, resource limits, evidence, evaluation protocol and lineage. It MUST distinguish executable logic from descriptive claims. A language-model explanation alone does not establish an executable or effective mechanism.

Illustrative record (not a canonical UTN schema):

```json
{
  "asset_id": "ema:adaptive-probe-selector",
  "version": "0.1.0-candidate.1",
  "target_level": "B",
  "representation": "FIU",
  "parent_refs": ["ema:fixed-probe-selector@0.1.0"],
  "donor_refs": ["method:coarse-to-fine-search@0.1.0"],
  "input_contract": "residual-context-v1",
  "output_contract": "candidate-probe-plan-v1",
  "applicability": {"domain": "bounded-search", "noise": "estimated"},
  "budget": {"max_probes": 40, "max_depth": 2},
  "evaluation_protocol": "eval:held-out-search-v1",
  "evidence_refs": [],
  "state": "candidate",
  "authority": "sandbox-only"
}
```

The empty evidence list is intentional: the example is unqualified. Asset identity and version MUST remain stable for the lifetime of an evaluation. Changes to executable logic require a new version.

## 5. Residual localization across levels

Task residuals describe discrepancies between expected and observed task outcomes. Method-production residuals describe deficiencies in the process that produced a method. Evolutionary residuals describe deficiencies in the mechanism used to improve production processes.

A residual record MUST retain the observation, expectation, context, uncertainty, affected asset version and evidence references. A proposed cause MUST be distinguished from an observed discrepancy. For example, repeated poor search outcomes may result from noisy measurements rather than a defective generator.

Localization SHOULD begin at the lowest plausible level. Escalation to a higher learning level requires evidence that lower-level changes are insufficient or disproportionately costly. Counterexamples and failed probes SHOULD remain accessible as negative evidence rather than being discarded after successful publication.

## 6. Reference interfaces

| Operation | Input | Output |
|---|---|---|
| `localize_learning_residual` | Observations, expectations, asset snapshot | Typed residuals and competing explanations |
| `select_learning_target` | Residuals, dependency graph, budget | Target level, asset and scope |
| `propose_mechanism_delta` | Target, donor fragments, seeds | Candidate EMA or method delta |
| `compose_learning_fiu` | Candidate components and contracts | Executable sandbox plan |
| `execute_learning_trial` | Frozen candidate, task set, budget | Trace, costs, outcomes and failures |
| `qualify_mechanism` | Trial evidence, frozen evaluation policy | Scoped qualification decision |
| `publish_mechanism` | Qualified delta, authorized approval | New version and publication receipt |
| `monitor_and_rollback` | Deployment evidence, dependency graph | Retention, quarantine or rollback decision |
| `learn_evolution_mechanism` | Production histories, residuals, qualified donors | Candidate improvement to a learning mechanism |

The last operation is generative, not authorizing. Publication MUST use the same independently governed gate regardless of learning level. Calls SHOULD carry transaction identifiers, immutable input versions and explicit resource budgets. Repeated publication requests with the same transaction identifier MUST NOT create duplicate assets.

## 7. Recursive FIU composition

A mother FIU MAY call child FIUs for localization, donor retrieval, candidate construction, diagnostic probing, evaluation and evidence packaging. Child results MAY be reused across candidate branches when their input versions, context, dependencies and evaluation conditions remain compatible.

Two distinct products SHOULD be retained: the produced task method and the production process that produced it. A successful product does not automatically qualify its producer as generally useful. Conversely, a failed product may provide useful evidence about the production process.

Every recursive invocation MUST consume a bounded resource allocation from its parent transaction. Depth, branching, wall time, compute and external action permissions MUST be enforced outside candidate-controlled code. Exhaustion produces a recorded incomplete outcome, not an automatic success or an unbounded retry.

![Evolution of intelligence evolution](../figures/Fig-009-Evolution-of-Intelligence-Evolution.png)

## 8. Recursive growth computation

Let A_t be the published asset snapshot, G_t the active method-production mechanism, H_t the active mechanism-learning process, E_t the observed evidence, and R_t the localized residuals. A conceptual update is:

```text
D_t = G_t(A_t, E_t, R_t, budget_t)
A_(t+1) = GateMerge(A_t, D_t, Q_t)
U_t = H_t(G_t, A_t, E_t, R_t, production_history)
G_(t+1) = GateMerge(G_t, U_t, Q_t)
V_t = ProposeImprovement(H_t, learning_history, residuals)
H_(t+1) = GateMerge(H_t, V_t, Q_t)
```

Q_t denotes a frozen, externally governed qualification policy for the transaction. GateMerge may reject, defer, branch or integrate a candidate. It is not ordinary unconditional merging. The equations describe interfaces, not a convergence theorem or a guarantee of positive growth.

Changes to Q itself require a separate governance transaction, authorized review and independent evaluation. A candidate MUST NOT modify the policy used to judge its own trial.

## 9. Three-plane organization

| Plane | Responsibility | Prohibited shortcut |
|---|---|---|
| Execution | Run authorized task methods and capture evidence | Direct promotion of successful executions |
| Growth | Localize residuals, inherit, generate, compose and learn | Self-approval or unauthorized deployment |
| Control | Set budgets, evaluation protocols, permissions and publication rules | Unrecorded changes to evaluation criteria |

Logical separation MUST be maintained even in a single-process MVP. Production and evaluation MAY share infrastructure, but the candidate MUST NOT control hidden test cases, acceptance thresholds, evidence integrity or publication authority. Evaluator independence is a property of the trust boundary, not merely a different agent name.

## 10. Qualification protocol

Before a trial, freeze the baseline, candidate version, target context, metrics, acceptance thresholds, test partition and budget. Test compatibility and hard constraints first. Use low-cost probes to eliminate unsuitable candidates before expensive evaluation.

Qualification MUST assess:

- Contract and dependency compatibility.
- Task performance and failure severity.
- Generalization to held-out contexts and counterexamples.
- Cumulative generation, validation, execution and maintenance costs.
- Negative transfer and regression on retained capabilities.
- Reproducibility, uncertainty and evidence integrity.
- For Level B/C, downstream production yield and improvement over multiple rounds.

Qualification is scoped to a context and protocol. Insufficient evidence yields an inconclusive decision. Hard-constraint failure cannot be compensated by a higher aggregate utility score. Two-Ways CCC and MTE-inspired checks MAY be implemented through adapters; this document does not redefine their original algorithms.

## 11. State machine and publication gate

```text
candidate -> sandboxed -> evaluated -> qualified -> published
                       -> rejected
                       -> inconclusive
published -> quarantined -> restored | revoked | superseded
```

Only the control plane may authorize publication. A qualified asset is not necessarily published: dependency changes, permissions or deployment constraints may prevent integration. A rejected candidate may be revised under a new version. An inconclusive candidate may receive further authorized trials.

Publication MUST atomically record the new version, evidence references, applicable scope, dependency changes and rollback target. Concurrent publication against a stale snapshot MUST trigger conflict detection and requalification where affected. Revocation MUST propagate dependency impact notices; downstream assets require review rather than automatic deletion of historical evidence.

## 12. Growth transaction and lineage

A transaction binds residual, learning target, donor fragments, seed proposals, candidate versions, trial traces, resource consumption, qualification decisions and publication receipts. It SHOULD link to the SPEC-002 inheritance transaction rather than duplicate donor provenance.

Lineage distinguishes derivation, inheritance, composition, evaluation and supersession relationships. A derived asset MUST NOT inherit the qualification status of its parent automatically. A rollback restores an authorized compatible version; it does not erase the failed experiment. Sensitive evidence and proprietary donor content require appropriate access controls and retention rules.

## 13. Bottom-up example: adaptive search

Consider a bounded one-dimensional optimization task with noisy objective observations. A fixed grid-search method consumes 40 probes. A candidate task method uses coarse-to-fine refinement. It may miss narrow peaks; a counterexample localizes that failure.

At Level A, a revised method adds a restart probe. At Level B, a production FIU learns to choose between refinement, restart and noise-aware stopping according to measured residuals. At Level C, a candidate learning mechanism changes how production policies are compared: it proposes allocating more diagnostic trials to ambiguous failures and fewer to clearly dominated candidates.

Each level is evaluated against its own baseline. The Level C candidate is tested by its downstream ability to produce better Level B policies on unseen task families, not by its explanation of why it should work. The illustrative 40-probe budget is a design choice, not measured performance. All candidate-generation and evaluation probes count toward the cumulative experiment budget.

## 14. C0–C3 comparative experiment

| Group | Mechanism |
|---|---|
| C0 | Fixed method-generation process |
| C1 | Growing qualified task-method assets, fixed production process |
| C2 | Learning and improving method-production mechanisms |
| C3 | Learning and improving the mechanisms that learn production mechanisms |

Use identical initial assets, task distributions, base models, external access and total resource envelopes. Separate development tasks, mechanism-selection tasks and final held-out task families. Run repeated independent seeds and multiple growth rounds. Count training, inference, storage, validation and human intervention costs. Report uncertainty, regressions and failure rates alongside gains.

C3 must demonstrate that its mechanism-learning updates contribute beyond C2 under matched budgets. An ablation freezing H after initialization helps distinguish genuine mechanism evolution from additional search compute. Report negative and inconclusive results; no ordering of group performance is assumed.

## 15. Testable hypotheses

| ID | Hypothesis | Evidence against it |
|---|---|---|
| SPEC003-H1 | Qualified production-mechanism learning improves held-out method yield relative to fixed production | No improvement or worse yield at matched cost |
| SPEC003-H2 | Typed residual localization reduces wasted higher-level learning trials | Similar or greater cost without improved outcomes |
| SPEC003-H3 | Recursive mechanism learning improves multi-round adaptation beyond C2 | Gains disappear under matched budgets or held-out evaluation |
| SPEC003-H4 | Scoped qualification and lineage reduce regression and recovery cost | No reduction, or overhead exceeds benefit under the tested conditions |

These are local hypotheses supporting EFI-C06 and related growth claims. They are not established empirical findings.

## 16. Failure modes and controlled recursion

Principal failure modes include recursive cost explosion, evaluator overfitting, reward hacking, donor contamination, semantic drift, false causal attribution, dependency breakage and premature convergence. Use bounded branching, immutable evidence, independent test partitions, diversity-preserving alternatives, staged deployment and rollback.

A mechanism MUST stop or defer when budget, depth, evidence or authority limits are reached. It SHOULD retain an explicit open residual for future relay. A higher learning level does not imply higher operational authority. No candidate may expand its own permissions or bypass publication by embedding an unauthorized action in a child FIU.

## 17. Minimum viable conformance

An MVP claiming Level A/B conformance MUST implement versioned assets, typed residuals, bounded candidate generation, sandbox trials, independent qualification, publication records and rollback. A Level C claim additionally requires an explicit mechanism-learning target, a versioned update to that mechanism, and held-out multi-round evaluation of downstream production effects.

Required negative-path tests include budget exhaustion, incompatible donor, failed hard constraint, inconclusive evidence, attempted self-approval, stale publication snapshot and rollback with dependent assets. Coverage status SHOULD be registered under SPEC-001 separately for design, implementation and validation.

The MI-SESI and RDI projects may serve as future domain-specific validation carriers. Neither is assumed to have implemented this specification. Begin with the bounded-search example before introducing complex domain feedback.

## 18. Open residuals and relay

Open questions include the appropriate granularity of EMA assets, when to escalate learning levels, how to compare mechanism improvements across domains, how to preserve diverse lineages, and how to measure net intelligence growth without rewarding asset proliferation alone.

Related EFI texts:

- [SPEC-001 — Lifecycle and Coverage](SPEC-001-Intelligence-Lifecycle-and-Coverage-Framework.md)
- [SPEC-002 — Seed and Inheritance Interfaces](SPEC-002-Intelligence-Seed-and-Inheritance-Interfaces.md)
- [EFI-008 — Pipeline and Recursive Method Learning](../papers/EFI-008-Pipeline-and-Recursive-Method-Learning.md)
- [EFI-009 — Learning the Mechanisms of Intelligence Evolution](../papers/EFI-009-Learning-the-Mechanisms-of-Intelligence-Evolution.md)
- [EXT-006 — Intelligence Growth Engineering](../extensions/EXT-006-From-Intelligence-Design-to-Intelligence-Growth-Engineering.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

Formal DOI references, relative links and compatibility with earlier SI specifications require release-time review. The EMA schema, interface names and conformance levels are proposed design choices; no implementation or experiment is claimed here.

> Make the mechanisms of intelligence growth learnable, but keep the qualification of their evolution independently governed.

Evolutionary freedom is expressed through the capacity to propose, test, inherit and improve new possibilities—not through exemption from evidence, resource constraints or accountable control.
