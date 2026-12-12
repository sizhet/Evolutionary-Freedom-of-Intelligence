# EX-001 — From Mutation to Intelligence Proliferation

## A Bottom-Up Comparative Lab for Mutation, Selective Inheritance, Generative Seeds, and Recursive Method Learning

**Series:** Evolutionary Freedom of Intelligence (EFI)  
**Version:** v0.1.0  
**Date:** 2026-12-12  
**Status:** Proposed experimental protocol; illustrative traces, not measured results.

![From Mutation to Intelligence Proliferation](../figures/Fig-006-From-Mutation-to-Intelligence-Proliferation.png)

## 1. Purpose

Early Calling Graph gap-bridging research emphasized mutation of an existing structure. EFI places mutation within a broader family of growth operations: selective inheritance, cross-context transfer, recombination, generative synthesis, active discovery, and recursive method learning. These operations overlap; mutation remains a valuable baseline and may be preferable when the residual is small.

This lab asks whether the broader generation space yields more qualified methods per unit of resource, and under which conditions it does not. The objective is not to maximize candidate count. It is to close a localized competence gap while preserving evidence, applicability boundaries, and reusable learning assets.

## 2. Minimal task environment

Use a one-dimensional black-box minimization problem on the integer grid X = {0, ..., 100}. A query returns a noisy objective value. The optimizer has no access to the hidden function or its minimizer. The evaluator alone retains the clean objective.

Construct four task families:

| Family | Hidden clean objective | Intended challenge |
|---|---|---|
| F1 | (x-a)^2/10000 | Smooth, single basin |
| F2 | min((x-a)^2/10000, d+(x-b)^2/10000) | Multiple basins |
| F3 | 0.2 - 0.2 exp(-(x-a)^2/(2w^2)) | Narrow optimum, flat surroundings |
| F4 | F1 or F2 plus observation noise | Uncertain comparison |

Sample a,b from the grid, with separation at least 20 for F2; d from [0.01,0.08]; w from {1,2,3}. Use zero-mean Gaussian observation noise with standard deviation 0 for F1–F3 and 0.01 or 0.03 for F4. These are proposed synthetic settings, not domain-calibrated models. Clip neither objective nor noise. All methods return a previously queried point.

## 3. Baseline method and localized residual

Start with M0: query x=50; probe adjacent points; move toward an observed improvement; stop if neither neighbor improves or the query budget is exhausted. Cache observations; repeated queries are permitted only when explicitly requested for uncertainty estimation. Ties are broken by the smaller coordinate.

M0 can be efficient near a smooth minimum but can stop on a plateau, settle in a local basin, or follow noise. Record these as candidate residual classes, not as established diagnoses from a single failure.

The residual record contains task context, method version, observations, stopping reason, remaining budget, and evidence references. The hidden family label and true minimizer must not be included in the optimizer's record.

## 4. Shared donor library

All groups receive the same initial library and development evidence. The group rules restrict which operations may use it.

| Donor | Fragment | Applicability concern |
|---|---|---|
| D1 | Variable step size | May skip narrow minima |
| D2 | Coarse grid sampling | Coverage depends on spacing |
| D3 | Multi-start search | Restarts consume budget |
| D4 | Replicated measurement | Reduces noise but limits coverage |
| D5 | Budget-aware stopping | May stop too early |

Each donor has a version, input/output contract, observed evidence, limitations, and source identifier. Donor evidence is generated on development tasks only. A qualified donor is not automatically qualified in a new context.

## 5. Seven growth operations

1. Local mutation: modify step size, stopping threshold, or restart parameters already present in the parent method.
2. Selective inheritance: import a donor fragment with explicit conditions.
3. Cross-context transfer: adapt a donor method to a different observation regime.
4. Recombination: compose compatible fragments into a candidate FIU.
5. Generative synthesis: propose a new search or diagnostic fragment from residual evidence.
6. Active discovery: allocate probes to distinguish competing residual explanations.
7. Recursive method learning: improve the mechanism selecting, composing, or testing candidates.

These are operational categories rather than disjoint mathematical primitives. Record the actual operations used so that attribution remains possible.

## 6. Comparative groups G0–G4

| Group | Allowed growth mechanism |
|---|---|
| G0 | Local mutation of M0 and its descendants |
| G1 | G0 plus whole-method imitation and transfer |
| G2 | G1 plus NCII partial and conditional inheritance |
| G3 | G2 plus generative seeds and FIU composition |
| G4 | G3 plus residual-driven learning of the method-production mechanism |

All groups may retain qualified assets produced by their permitted operations. G0 may tune existing parameters but may not import new donor operations; G1 may transfer a complete donor method but not extract its fragments. G2 may replace or insert a donor fragment through a fixed adapter, but not synthesize new fragments. G3 may generate and compose new fragments using a fixed generator. G4 may propose versioned changes to that generator or its selection policy. Independent qualification remains identical across groups.

This is a cumulative capability comparison, not a pure single-factor causal experiment. Additional ablations should isolate each mechanism.

## 7. NCII inheritance proposal

Suppose a development trace contains several adjacent observations with negligible differences. This is weak evidence for a plateau, a noisy comparison, or a broad shallow basin. D2 and D3 may be relevant donors; D4 may help discriminate noise from flatness.

```json
{
  "proposal_id": "IP-001",
  "target_method": "M0@1",
  "residual_ref": "R-001",
  "donor_fragments": ["D2@1:coarse_probe", "D4@1:repeat_measurement"],
  "inheritance_mode": "conditional_partial",
  "conditions": ["remaining_queries >= 8", "local_improvement_uncertain"],
  "evidence_refs": ["development-trace-001"],
  "status": "candidate",
  "qualification_ref": null
}
```

The proposal is illustrative. Its conditions must be operationalized and tested. Neither similarity nor a plausible explanation grants execution authority outside the experimental sandbox.

## 8. Generative seed and candidate FIU

A seed S1 combines a diagnostic probe with a coarse-to-fine search strategy. It is not a finished method. The candidate FIU has four child units:

- F-A: estimate local comparison uncertainty using a bounded number of repeats.
- F-B: sample a coarse grid when the local trace remains inconclusive.
- F-C: refine around the best observed region using adaptive steps.
- F-D: stop and return the best supported queried point within budget.

A mother FIU allocates the shared query budget. Each child receives a bounded allocation; unused queries return to the parent. Every query, including a diagnostic query, is charged once. The candidate must also handle the possibility that coarse sampling misses a narrow basin.

![Growing Intelligence Cantilever](../figures/Fig-007-Growing-Intelligence-Cantilever.png)

## 9. Worked trace (illustrative)

Consider a noiseless F3 instance with a=73 and w=2. At x=50 and its immediate neighbors, objective values are nearly 0.2. A finite-precision or tolerance-based local search may stop there. A mutation increasing step size can help, but its success depends on the chosen step and stopping rule.

A coarse probe at x=70 gives approximately 0.1351; a probe at x=75 gives approximately 0.0787. Refinement at x=73 gives 0. These values follow the stated synthetic function, not an executed optimizer trial. A grid of spacing 10 might identify x=70 as a promising region, but a narrower optimum or noisy observations could defeat that strategy.

The learning object is not merely the point 73. It is the conditional method fragment: when local evidence is uninformative, allocate bounded exploration to locate a promising region and refine it. Its scope and failure cases must be retained.

## 10. Growth transaction

```json
{
  "transaction_id": "GT-001",
  "parent_asset": "M0@1",
  "residual_ref": "R-001",
  "seed_refs": ["S1@1"],
  "candidate_ref": "FIU-search@candidate-1",
  "budget": {"task_queries": 30, "development_queries": 3000},
  "policy_ref": "lab-policy@1",
  "evidence_refs": [],
  "state": "proposed",
  "publication_authority": "independent-evaluator"
}
```

The transaction is a proposed adapter to SPEC-001–005, not a replacement for their contracts. Development budget is cumulative per group and includes unsuccessful trials. Candidate publication requires a recorded qualification decision.

## 11. Experimental protocol

Use a reproducible random seed registry and disjoint task partitions: 100 development instances, 100 qualification instances, and 200 final test instances, stratified by family. Use at least five independent run seeds. Each group receives 30 queries per task and a cumulative development allowance of 3000 queries per run. These are initial settings to be frozen before testing; increase sample size through a preregistered power analysis if needed.

The qualification set may be accessed only through a bounded evaluator interface; cap the number of submissions equally across groups. The final test set is never used for selection or policy updates. For multi-round learning, split development into chronological batches and retain a final unseen parameter regime for transfer evaluation.

Use paired task instances and reproducible noise streams indexed by instance, coordinate, and repeat number. Record compute, model calls, tokens, wall time, storage, and human intervention separately. Apply common caps where practical; otherwise report resource-performance frontiers rather than claiming equal total cost from equal query counts alone.

## 12. Reference execution skeleton

```python
for group in groups:
    assets = initial_assets.copy()
    generator = initial_generator(group)
    for batch in development_batches:
        traces = run_tasks(assets, batch, budget=ledger)
        residuals = localize_residuals(traces)
        proposals = generator.propose(residuals, assets, group.rules)
        for candidate in bounded_screen(proposals, ledger):
            result = independent_evaluator.qualify(candidate, ledger)
            if result.accepted and authority.permits(result):
                assets = publish_version(assets, candidate, result)
            else:
                archive_rejection(candidate, result)
        if group.name == "G4":
            delta = propose_generator_delta(traces, residuals)
            generator = qualify_and_publish_or_keep(generator, delta, ledger)
    freeze(assets, generator)
    evaluate_on_unseen_tasks(assets, final_test_set)
```

This is pseudocode; the oracle, ledger, generator, evaluator and publication functions require implementation. Qualification costs must be accounted for separately and capped consistently. Candidate generators cannot modify evaluator thresholds or grant themselves authority.

## 13. Metrics and qualification

Primary outcome: clean simple regret, r = f(x_returned) - min_x f(x), computed by the evaluator. Secondary outcomes include success rate at regret <= 0.01, median queries to first qualifying point, worst-family regret, and resource cost.

Growth metrics include qualified deltas per development query, rejected candidates per accepted delta, donor reuse across unseen contexts, negative transfer rate, and net performance change across rounds. Report candidate diversity separately from effective competence.

An illustrative qualification policy requires at least 10% reduction in mean regret against the current parent on the qualification set, no family mean regret deterioration exceeding 0.01, and no budget or authority violation. If parent mean regret is zero, require non-inferiority and a separately specified cost improvement. Freeze thresholds before experiments. Use paired bootstrap confidence intervals and report uncertainty; do not interpret a threshold pass alone as statistical proof.

## 14. Failure paths and governance

Test donor mismatch, narrow-basin misses, noise-driven false improvements, duplicate seeds, incompatible FIU contracts, exhausted child budgets, stale donor versions, evaluator leakage, and attempted self-publication. A rejected candidate remains an evidence-bearing research record but cannot become an authorized execution asset.

Low-cost screening should reject obvious contract violations before expensive probes. Measure false exclusion by independently sampling screened-out candidates. Preserve a bounded exploration allocation for alternative branches. Rollback restores the previous asset version and invalidates dependent qualification where necessary; it does not erase historical evidence.

## 15. Testable hypotheses

- EX001-H1: G2 improves transfer efficiency over G1 when donor fragments are useful but whole donor methods are mismatched.
- EX001-H2: G3 improves qualified gap-closure yield over G2 on heterogeneous residuals under matched budgets.
- EX001-H3: G4 improves later-round method-production efficiency over G3 on unseen task regimes, after accounting for generator-learning costs.
- EX001-H4: G0 remains competitive or superior on small, smooth residuals where additional organization and qualification overhead dominate.

Null or negative results are valid research outcomes. Report effect sizes by family and run seed, including failures. The hypotheses do not establish open-ended evolution or explain empirical LLM scaling laws.

## 16. MVP acceptance and deliverables

A minimal implementation must reproduce the task generator, M0, donor library, group restrictions, resource ledger, immutable traces, independent qualification, and final evaluation. First implement G0 and G2; then add G1 and G3 to complete the comparison; finally introduce G4 only after the fixed-generator baseline is stable.

Publish configuration files, source code, seed registry, raw traces, rejected proposals, qualified assets, evaluation scripts, and a results table. Leave result cells empty until experiments run. Record software versions and any deviations from the frozen protocol.

## 17. Open residuals and relay

The one-dimensional environment isolates search behavior but cannot establish benefits in market informetrics, geoscience, or general-purpose reasoning. A later relay may introduce multidimensional search, changing objectives, expensive observations, multiple cooperating BUs, and adversarial or misleading donor evidence.

MI-SESI and RDI are potential downstream validation environments, not validated applications of this lab. Transfer requires domain-specific objectives, evidence policies, and safety constraints. Researchers may replace NCII scoring, the seed generator, the FIU scheduler, or the evaluator independently while preserving comparable experimental contracts.

## 18. Related EFI assets and conclusion

- [EFI-005 — NCII and Intelligence Seed Proliferation](../papers/EFI-005-NCII-and-Intelligence-Seed-Proliferation.md)
- [EFI-006 — Beyond Mutation to Generative Intelligence Growth](../papers/EFI-006-Beyond-Mutation-to-Generative-Intelligence-Growth.md)
- [SPEC-002 — Intelligence Seed and Inheritance Interfaces](../specs/SPEC-002-Intelligence-Seed-and-Inheritance-Interfaces.md)
- [SPEC-003 — Recursive Method Evolution and Qualification](../specs/SPEC-003-Recursive-Method-Evolution-and-Qualification.md)
- [SPEC-005 — Controlled Growth and Evolutionary Governance](../specs/SPEC-005-Controlled-Growth-and-Evolutionary-Governance.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

Mutation explores variations of what is already present. Selective inheritance and generative composition may open additional routes to a qualified solution. Recursive method learning asks whether the mechanisms that discover those routes can themselves improve.

The engineering question is not how many possibilities can be generated, but how efficiently useful possibilities can be discovered, qualified, inherited, and developed further.

**Inspire · Explain · Encourage · Relay**
