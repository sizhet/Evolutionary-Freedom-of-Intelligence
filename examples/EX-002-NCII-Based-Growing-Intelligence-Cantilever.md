# EX-002 — NCII-Based Growing Intelligence Cantilever

## A Bottom-Up Lab for Weak-Evidence Inheritance, Active Support Discovery, and Incremental Intelligence Construction

**Series:** Evolutionary Freedom of Intelligence (EFI)  
**Version:** v0.1.0  
**Date:** 2026-12-12  
**Status:** Proposed executable experiment design; illustrative traces, not measured results.

![Growing Intelligence Cantilever](../figures/Fig-007-Growing-Intelligence-Cantilever.png)

*Figure 7. Conceptual architecture of incremental intelligence construction. A qualified extension may become a new anchor; a discovered support may become a donor; a construction process may become a method-learning asset.*

## 1. Purpose

A Calling Path may contain a gap between a known starting condition and a desired outcome. Local mutation can explore variations of an existing path, but useful support may also reside in other nodes, methods, perspectives, or domains. Node CCC Intelligence Inheritance (NCII) provides a proposed mechanism for locating and selectively inheriting such support.

This lab investigates whether a gap can be bridged through successive, independently qualified extensions rather than by generating an entire replacement path in one step. The cantilever is an engineering metaphor for dependency-aware construction, not a physical model or a guarantee of monotonic progress.

## 2. Learning objectives

The implementation should distinguish a donor from a qualified support, a support from a complete solution, and a successful construction from a reusable construction method. It should demonstrate conditional inheritance, active support discovery, residual localization, reversible integration, and the reuse of qualified intermediate assets. A failed branch should produce evidence without being promoted as a successful method.

## 3. Minimal task environment

Use a deterministic one-dimensional search simulator with integer positions 0 through 100. The task is to return a position whose latent objective is within 0.01 of the global minimum. Observations may be noisy. The learner receives only observations and task constraints, not the latent function or optimum. An independent evaluator holds the latent objective.

Define four synthetic families:

| Family | Latent objective | Challenge |
|---|---|---|
| A | `(x-c)^2/10000` | Smooth basin |
| B | `min(0.04+(x-a)^2/10000, (x-b)^2/10000)` | Competing basins |
| C | `0.2*(1-exp(-(x-c)^2/8))` | Narrow optimum |
| D | Family C plus observation noise only | Uncertain comparisons |

For A and C sample integer `c` uniformly from 10 through 90. For B sample `a` from 10 through 35 and `b` from 65 through 90. For D use independent zero-mean Gaussian observation noise with standard deviation 0.03. The latent objective remains unchanged. These are proposed simulator settings, not empirical findings.

## 4. Initial anchor and target gap

The initial qualified anchor A0 is a local search method tested only on smooth, noiseless single-basin tasks. It starts at x=50, compares neighboring positions, and moves toward an observed improvement. It stops when neither neighbor improves the current observation. Cache deterministic observations; do not reuse noisy observations as if they were exact.

The target is a method that handles narrow basins and noisy observations within a fixed evaluation budget. The gap is not simply a missing node: it includes missing discovery, refinement, comparison, and stopping capabilities. The original qualification of A0 does not extend automatically to these new contexts.

## 5. Initial donor library

| Donor | Candidate fragment | Inheritance condition |
|---|---|---|
| D1: restart search | Alternative starting points | Multiple basins or weak local progress |
| D2: coarse scan | Distributed probes | Bounded searchable domain |
| D3: local refinement | Neighbor search around a promising point | Evidence of a local basin |
| D4: repeated measurement | Replicated observations | Noise and affordable measurements |
| D5: uncertainty-aware comparison | Compare means and uncertainty | Sufficient samples and declared noise assumptions |
| D6: budgeted scheduler | Reserve evaluations for refinement | Explicit remaining budget |

All groups receive the same library and provenance. Donor qualification is limited to its original task scope. Similarity of CCC encodings may prioritize retrieval but cannot establish applicability.

## 6. Active support discovery

A residual may trigger discovery in six directions: upstream prerequisites, downstream consequences, lateral alternatives, cross-perspective representations, cross-plane mechanisms, and cross-domain analogies. In this lab, the directions are retrieval roles, not mandatory distinct physical repositories.

For example, a flat local observation suggests a lateral coarse scan; uncertainty in ranking suggests a cross-perspective comparison of mean and variance; premature budget exhaustion suggests a cross-plane scheduling mechanism. A cross-domain analogy to repeated sensor measurements may suggest D4, but must still be tested in the search simulator.

## 7. Weak-evidence inheritance record

The following JSON is an illustrative adapter to SPEC-002, not a replacement for its canonical interface.

```json
{
  "proposal_id": "IP-002-01",
  "target_ref": "A0@1",
  "residual_ref": "R-flat-01",
  "donor_refs": ["D2@1", "D3@1"],
  "inheritance_mode": "partial_conditional",
  "fragment_refs": ["distributed_probe", "local_refine"],
  "conditions": ["bounded_integer_domain", "remaining_budget"],
  "supporting_evidence_refs": ["flat_local_trace"],
  "counterevidence_refs": [],
  "status": "proposed"
}
```

The flat trace is weak evidence for trying distributed probes, not proof of a narrow optimum. Missing evidence must remain missing rather than being replaced by generated confidence. A ranking score, if used, is a retrieval priority and not a calibrated probability unless separately validated.

## 8. Constructing the cantilever

![NCII and Intelligence Seed Proliferation](../figures/Fig-005-NCII-and-Intelligence-Seed-Proliferation.png)

Construct candidate extensions in small transactions:

| Extension | Inherited support | Local qualification target |
|---|---|---|
| A1 | D2 distributed probes | Discover promising regions in narrow-basin tasks |
| A2 | D3 local refinement | Improve the best discovered region within budget |
| A3 | D4 and D5 | Reduce erroneous ranking under observation noise |
| A4 | D6 | Preserve refinement budget and terminate safely |

The table is a candidate construction order, not a prequalified lineage. Each extension must be tested against its parent and relevant alternatives. A1 may fail, A3 may be too expensive, and A4 may require earlier integration. Local qualification permits scoped reuse; end-to-end qualification remains necessary because component interactions may introduce regressions.

## 9. Illustrative deterministic trace

Consider family C with c=73. A0 starting at 50 encounters a nearly flat region. A candidate coarse scan probes 0, 5, ..., 100. At x=75 the latent objective is approximately 0.0787; at x=70 it is approximately 0.1351. Refinement around 75 can inspect 74 and 73, where the latent values are approximately 0.0235 and 0 respectively.

These values are calculated from the specified function, not collected from a running agent. The example illustrates a possible route from residual to support to extension. It does not establish that a spacing of five is sufficient for every narrower basin or that noisy rankings will identify the same region.

## 10. FIU composition

Represent the candidate as a mother FIU with child FIUs for discovery, ranking, refinement, and stopping. Each child declares its inputs, outputs, applicability, maximum cost, and failure result. The mother reserves a refinement budget before discovery, passes observation references rather than duplicating observations, and terminates with an explicit unresolved residual if the budget is exhausted.

A reusable child result may be promoted only with provenance and a scoped qualification record. A successful mother FIU is not evidence that all of its children are universally reusable.

## 11. Growth transaction and dependency graph

Use SPEC-001 through SPEC-003 and SPEC-005 for the authoritative transaction and publication contracts. The minimal lab adapter records transaction ID, parent version, residual references, donor references, candidate delta, conditions, policy version, resource ledger, evidence references, status, and rollback reference.

Represent dependencies as typed links from each extension to its parent and inherited fragments. Keep alternatives as branches. If a donor is revoked, traverse dependent assets and suspend affected qualifications pending reassessment. Do not erase historical evidence. Rollback restores a known version; it does not undo irreversible external effects, which this simulator deliberately excludes.

## 12. Comparison groups

| Group | Allowed growth mechanism |
|---|---|
| G0 | Local mutation of existing method parameters and steps |
| G1 | Whole-method imitation and transfer |
| G2 | NCII partial and conditional inheritance |
| G3 | G2 plus generative seeds and FIU composition |
| G4 | G3 plus recursive learning of construction mechanisms |

These are the EFI comparison groups, not rankings. Within G3 add a matched ablation: whole-path generation versus incremental cantilever construction. Within G4 compare active support discovery against fixed donor retrieval. Equalize initial assets, task streams, model access, evaluation rules and total resource ceilings. Record actual costs even when ceilings are equal.

## 13. Experimental protocol

Use disjoint development, qualification, and final test sets. As an initial pilot, generate 20 development and 20 qualification instances per family, plus 100 final instances per family. Freeze final instances and evaluator before training. Repeat the full experiment with at least five independently seeded streams; use paired streams across groups. Do not tune methods on final results.

Set an initial task budget of 80 observations per instance and a separate cumulative growth budget of 10,000 simulator observations per group per stream. Charge all probes, failed branches, repeated observations, and qualification runs to the appropriate ledger. Record model calls, tokens, wall time, storage, and human intervention separately; impose equal ceilings on those resources where applicable. These pilot sizes are not a statistical power calculation.

## 14. Reference execution skeleton

```python
for task in development_stream:
    result = execute(active_method, task, task_budget)
    residual = localize(result, task.constraints)
    if residual is None:
        continue
    donors = retrieve(residual, asset_registry)
    for delta in propose_extensions(residual, donors, growth_budget):
        tx = admit_transaction(delta, policy, growth_budget)
        if tx is None:
            continue
        evidence = probe_in_sandbox(tx)
        decision = independent_qualify(tx, evidence, policy)
        if decision.accepted:
            publish_versioned(tx, decision)
        else:
            retain_failure(tx, evidence, decision)
    if group == 'G4':
        propose_and_independently_test_builder_update()
```

The skeleton is pseudocode. The independent evaluator controls hidden objectives and publication decisions. Builder updates must be tested against a frozen incumbent on separate development/qualification batches, never on the final test set. A candidate cannot change its own evaluation policy or resource authority.

## 15. Metrics and qualification

Measure final task success, latent regret, observation cost, total growth cost, time to first qualified bridge, qualified donor reuse, false acceptance, false exclusion, branch survival, and downstream regressions. Report uncertainty across paired streams and task families rather than only aggregate averages.

A proposed pilot publication gate requires no budget or authority violations, a positive paired improvement on the declared target family, and no more than five percentage points of observed success-rate regression on previously qualified families. Report confidence intervals; if evidence is inconclusive, defer publication. These thresholds are illustrative and must be preregistered or revised before the experiment, not after observing favorable outcomes. Qualification is scoped to the tested distribution and policy version.

## 16. Learning the construction method

A G4 builder may learn that flat residuals benefit from distributed probes, that noisy comparisons require replication, or that a small diagnostic experiment should precede an expensive branch. Store such rules as candidate Evolutionary Mechanism Assets (EMA), with conditions, counterexamples, costs, and lineage. Compare the updated builder with the fixed builder on later unseen task families and measure net qualified yield per resource unit.

The key distinction is between learning a bridge and learning how to construct bridges. The latter is not demonstrated merely by storing more successful paths. It requires evidence that the production mechanism itself improves under comparable conditions.

## 17. Failure paths and testable hypotheses

Required negative tests include an incompatible donor, a false similarity match, an unqualified fragment promoted as a support, a locally successful extension that causes an end-to-end regression, an exhausted budget, a revoked donor, a failed rollback, and an attempted self-authorization. Verify that each produces an explicit failure or deferred state without silent promotion.

- **EX002-H1:** Incremental construction improves qualified bridge yield relative to whole-path generation at matched resource cost on selected gap families.
- **EX002-H2:** Conditional partial inheritance reduces negative transfer relative to whole-method transfer on heterogeneous tasks.
- **EX002-H3:** Active support discovery increases useful donor coverage without unacceptable false exclusion or retrieval cost.
- **EX002-H4:** Learning the construction mechanism improves later qualified bridge production relative to a fixed builder.

Null or adverse results are legitimate outcomes. Simpler mutation may dominate on smooth tasks. The lab must preserve such counterexamples and identify where added structural complexity is not justified.

## 18. Relay and conclusion

A minimal implementation can begin with Python functions, a JSON asset registry, a dependency graph, and a deterministic evaluator. No learned encoder or new LLM is required for the first stage. Later relays may add CCC encoding, Event Language, learned donor retrieval, or cross-domain FIU inheritance. MI-SESI historical replay and RDI synthetic or authorized observation tasks are possible later validation environments, not evidence of present effectiveness.

Related EFI assets:

- [EFI-005 — NCII and Intelligence Seed Proliferation](../papers/EFI-005-NCII-and-Intelligence-Seed-Proliferation.md)
- [EFI-007 — Growing Intelligence Cantilever](../papers/EFI-007-Growing-Intelligence-Cantilever.md)
- [SPEC-002 — Intelligence Seed and Inheritance Interfaces](../specs/SPEC-002-Intelligence-Seed-and-Inheritance-Interfaces.md)
- [SPEC-003 — Recursive Method Evolution and Qualification](../specs/SPEC-003-Recursive-Method-Evolution-and-Qualification.md)
- [SPEC-005 — Controlled Growth and Evolutionary Governance](../specs/SPEC-005-Controlled-Growth-and-Evolutionary-Governance.md)
- [EX-001 — From Mutation to Intelligence Proliferation](EX-001-From-Mutation-to-Intelligence-Proliferation.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

All interfaces and experimental settings in this lab are proposed. Cross-repository compatibility, figure availability, and formal references require release review. No comparative experiment has yet been executed.

> A qualified extension may become a new anchor. A discovered support may become a new donor. A qualified construction mechanism may become a means of constructing further intelligence.

The objective is not merely to extend a cantilever farther, but to investigate whether intelligence can learn how to discover supports, construct qualified extensions, and improve the mechanisms of its own construction.
