# EX-003 — Recursive Method Learning Pipeline

**A Bottom-Up Lab for FIU-Based Method Production, Residual-Driven Learning, and Evolution of Learning Mechanisms**

| Metadata | Value |
|---|---|
| Series | Evolutionary Freedom of Intelligence (EFI) |
| Version | v0.1.0 |
| Date | 2026-12-12 |
| Status | Proposed experimental design; not an executed benchmark |
| Prerequisites | EX-001, EX-002, SPEC-001–005 |

![Pipeline and recursive method learning](../figures/Fig-008-Pipeline-and-Recursive-Method-Learning.png)

*Figure 008. Conceptual organization of recursive method learning. Arrows describe proposed computational dependencies, not demonstrated autonomous learning.*

## 1. Purpose

A pipeline can execute a method repeatedly without learning anything about that method. A method-learning pipeline can instead accumulate qualified improvements. A recursive method-learning pipeline goes further: the mechanism that produces improvements becomes an object of learning.

This laboratory asks whether such recursion produces measurable net benefits under finite resources. It connects FIU (Flow Intelligence Unit), NCII selective inheritance, residual localization, generative intelligence seeds and independent qualification in a small reproducible environment. No new foundation model is required for the initial implementation.

## 2. Three levels of learning

| Level | Learning target | Example output | Residual |
|---|---|---|---|
| A | Task method | Adaptive search procedure | Search regret, missed optimum |
| B | Method-production mechanism | Context-dependent donor selection and composition rule | Failed proposals, wasted probes |
| C | Learning mechanism | Improved procedure for updating the production rule | Slow adaptation, unstable updates, overfitting |

These levels describe functional roles rather than three mandatory physical subsystems. A FIU may occupy different roles in different calling contexts. Recursion means that a mechanism is explicitly represented, evaluated and modified by a learning process; repeated execution alone is insufficient.

## 3. Synthetic task environment

Minimize a hidden objective over the integer domain X = {0,...,100}. The evaluator knows the complete latent objective; the search method sees only budgeted observations. Define four families, with instance-specific parameters:

- F1: `f(x) = ((x-a)/100)^2`, with a sampled uniformly from X.
- F2: `f(x) = min(0.03+((x-a)/30)^2, ((x-b)/20)^2)`, with a and b separated by at least 30 units.
- F3: `f(x) = 0.2*(1-exp(-(x-a)^2/(2*w^2)))`, with w sampled from {1,2,3}.
- F4: use an F1–F3 latent objective, but return `y=f(x)+epsilon`, with independent Gaussian noise of standard deviation sampled from {0.005,0.02}.

The method returns a recommended point, its uncertainty assessment and an execution trace. The evaluator computes latent regret `f(x_returned)-min(f(x))`. It does not reveal the hidden parameters to the learner. Family labels are evaluator metadata; production rules must use observable diagnostics rather than privileged labels.

## 4. Initial method and donor registry

Begin with M0: start at x=50, probe adjacent points at a fixed step of five, move toward the best observed improvement, and stop when no improvement is detected or the budget is exhausted. Clamp points to the domain; use a deterministic tie rule. The baseline returns the best observed point.

| Donor | Fragment | Conditional applicability |
|---|---|---|
| D1 | Distributed coarse probes | Uncertain global location |
| D2 | Multi-start search | Suspected multiple basins |
| D3 | Local step refinement | Evidence of a promising region |
| D4 | Repeated measurement | Unstable comparisons |
| D5 | Uncertainty-aware ranking | Noise and small observed differences |
| D6 | Budget-aware scheduling | Competing exploration and refinement needs |

These are candidate fragments, not universal improvements. NCII proposes partial or conditional inheritance; the evaluator determines whether the resulting method is useful within a specified scope.

## 5. Mother–child FIU organization

The mother FIU coordinates the method-production episode. Child FIUs implement independently replaceable operations:

```text
FIU-Mother: Produce-and-Qualify-Method
  Observe-and-Localize-Residual
  Retrieve-Donor-Fragments
  Generate-and-Compose-Candidates
  Screen-and-Allocate-Budget
  Execute-Controlled-Trials
  Qualify-and-Publish
  Record-Production-Residual
```

A second mother FIU learns how to improve this pipeline. It consumes production histories, proposes changes to the production mechanism, and submits them to a separate qualification gate. A third functional role evaluates changes to the update procedure itself. Each child receives a bounded budget and a typed input/output contract. Child failure returns an explicit residual rather than silently becoming a successful parent result.

## 6. Dual-layer method intelligence

Every FIU may retain two distinct classes of assets:

1. Result-layer intelligence: the qualified method, its scope, dependencies and evidence.
2. Production-layer intelligence: the procedure used to locate, inherit, compose, test and improve that method.

A successful result does not automatically qualify its production mechanism. A method might succeed by chance; the production mechanism must demonstrate repeatable benefit across independent episodes. Failed attempts remain useful as counterexamples and may support cheaper future exclusion.

## 7. Level A — Learning a task method

Suppose M0 stops in a nearly flat region. The residual localizer records small observed differences and insufficient coverage. These observations are compatible with a narrow optimum, noise, or a genuinely flat objective; they do not establish which explanation is correct.

A candidate method M1 inherits D1 and D3: reserve 12 observations for distributed probes, refine the most promising regions with up to 20 observations, and reserve the remaining 8 for confirmation. Under noisy observations, D4 and D5 may replace part of the refinement budget. This is a proposed 40-query schedule, not a demonstrated optimum.

For the illustrative F3 instance a=73, w=2, the latent values at x=70 and x=75 are approximately 0.1351 and 0.0787; x=73 gives zero. These calculated values illustrate why refinement can be valuable after discovery. They are not an observed trajectory and are not exposed to the method before evaluation. Coarse probes can still miss a narrow optimum entirely.

## 8. Level B — Learning method production

Let P0 be a fixed production rule that tries donor combinations in a predetermined order. P1 instead uses observable diagnostics: spatial coverage, disagreement between repeated observations, apparent local improvement and remaining budget.

A minimal learnable P1 is a table indexed by discretized diagnostic signatures. Each entry ranks candidate compositions by historical qualified yield and evaluation cost. Update estimates from development episodes only, retain uncertainty for sparse cells, and reserve exploration capacity for alternatives. The learned table is a method-production asset, not a task solution.

Compare P1 against P0 using the same donor pool and candidate operators. A better production mechanism should find qualified task methods at lower cumulative cost or achieve better task performance at equal cost. Simply producing more candidates is not success.

## 9. Level C — Learning the learning mechanism

Let U0 be a fixed update procedure for P1: update its ranking table after each development batch using a fixed smoothing parameter and exploration allocation. U1 is a candidate alternative that adapts these settings to evidence scarcity, observed distribution shift and production residuals.

For the first MVP, restrict U1 to a finite set of explicit update policies, such as fixed-window estimates, exponentially weighted estimates, and uncertainty-sensitive exploration. A meta-learning FIU proposes policy selection rules from prior development histories. Evaluate each rule on fresh sequences of tasks and compare cumulative performance, including the cost of learning the rule.

This is a deliberately bounded form of recursive evolution. It does not require unbounded self-modification or claim that an arbitrary learning mechanism can improve itself indefinitely.

![Evolution of intelligence evolution](../figures/Fig-009-Evolution-of-Intelligence-Evolution.png)

## 10. Evolutionary Mechanism Asset (EMA)

The following proposed record illustrates how a Level B or C mechanism can become an explicit intelligence asset. It is not a finalized UTN schema.

```json
{
  "asset_id": "EMA-P1-001",
  "role": "method_production",
  "version": "0.1.0-candidate",
  "parent_refs": ["P0@0.1.0"],
  "donor_refs": ["D1", "D3", "D4"],
  "input_contract": "observable-diagnostics-v1",
  "output_contract": "ranked-candidate-compositions-v1",
  "applicability": "bounded-integer-search",
  "residual_refs": ["R-production-001"],
  "evaluation_policy_ref": "EX003-policy-v1",
  "evidence_refs": [],
  "status": "proposed",
  "execution_scope": "sandbox-only",
  "rollback_ref": "P0@0.1.0"
}
```

Empty evidence references are intentional: the record is a proposal, not a qualified asset. A published version must identify immutable evidence, the evaluator version, its authorized scope and its lineage.

## 11. Residual-driven learning and localization

Maintain separate residual registries for task, production and evolutionary levels. A high task regret can trigger Level A exploration; repeated costly failures of the same composition strategy can trigger Level B learning; repeated instability of the production updates can trigger Level C learning.

Do not automatically escalate every failure. First test inexpensive explanations, including invalid inputs, insufficient observations, stale assets and budget exhaustion. Group recurring residuals by qualified perspectives and retain counterexamples. A residual is a signal to investigate, not proof of a particular causal explanation.

## 12. Reference execution algorithm

```python
# Pseudocode: contracts, evaluator and storage require implementation.
for batch in development_stream:
    snapshot = registry.snapshot()
    budget = control.admit(batch)
    traces = execute_tasks(snapshot.methods, batch, budget)
    task_r = localize_task_residuals(traces)
    candidates = snapshot.producer.propose(task_r, snapshot.donors, budget)
    for candidate in bounded_screen(candidates, budget):
        evidence = independent_trial(candidate, snapshot, budget)
        control.qualify_and_merge(candidate, evidence)
    production_r = localize_production_residuals(candidates, evidence_log())
    if should_update_producer(production_r, budget):
        p_delta = snapshot.update_rule.propose(production_r)
        control.qualify_and_merge(p_delta, independent_trial(p_delta, snapshot, budget))
    if should_update_learning_rule(history(), budget):
        u_delta = meta_fiu.propose(history())
        control.qualify_and_merge(u_delta, independent_trial(u_delta, snapshot, budget))
    control.close_and_record(budget)
```

All trial calls consume the shared ledger. A failed or deferred proposal leaves the last qualified version active. Independent trials use data unavailable to the candidate generator. The final test set is never used by this loop.

## 13. C0–C3 controlled comparison

| Group | Enabled growth | Fixed components |
|---|---|---|
| C0 | Fixed production of candidate methods | Producer and update policy; no persistent learned method additions |
| C1 | Persistent qualified method assets | Producer and update policy |
| C2 | C1 plus learned method-production mechanism | Update policy |
| C3 | C2 plus learned improvement of the update mechanism | Protected authorization and evaluation policy |

All groups begin with identical initial methods, donors, task distributions, access rights and evaluation rules. C0 may generate and use an episode-local candidate but cannot accumulate learned assets across episodes. C3 may not alter the benchmark, redefine success, or grant itself permissions. Compare C1–C0, C2–C1 and C3–C2 separately; report negative and inconclusive results.

## 14. Reproducible experimental protocol

Proposed initial configuration: ten independent seeded runs per group; 20 development rounds per run, with 12 tasks per round balanced across the four families. Reserve separate qualification streams and a locked final set of 80 tasks per run, including shifted parameter distributions. Use identical paired instances across groups and matched noise streams indexed by instance, location and observation count.

Use a common cumulative development allowance of 30,000 objective calls per run, including candidate trials and qualification; cap each task attempt at 40 calls. A separate equal final-test allowance permits at most 3,200 calls per group per run. These are starting design choices and should be calibrated on a pilot before preregistration. Also record CPU time, storage, candidate generation, any LLM tokens and human intervention. If non-query costs differ materially, report resource-performance frontiers rather than asserting equal total cost.

Freeze the final evaluation protocol before comparative runs. The control service can release scoped qualification decisions without exposing hidden objectives or held-out examples. Record every adaptive qualification attempt and use fresh samples or an explicit multiple-testing policy to limit selection bias.

## 15. Metrics and qualification

Primary metric: mean latent regret on locked tasks, reported by family and round where applicable. Secondary metrics: cumulative objective calls, success rate at regret <= 0.01, qualified candidate yield, cost per qualified improvement, transfer performance, rollback rate, and false exclusion rate on an independently sampled subset of screened-out candidates.

For an initial publication gate, propose a paired mean-regret improvement of at least 0.005 on independent qualification tasks, with a confidence interval excluding zero and no family showing mean degradation greater than 0.01. Mechanism changes must also satisfy a declared cost ceiling. These thresholds are illustrative, not established domain requirements. If evidence is insufficient, defer publication. Report paired uncertainty across independent runs and distinguish statistical uncertainty from practical significance.

## 16. Controlled growth, reuse and failure tests

Reuse intermediate observations only when task identity, observation semantics, objective version and noise assumptions are compatible. Cached measurements must not be counted as new independent samples. Share qualified donor fragments with provenance; do not reuse hidden evaluation labels. A mother FIU cannot allocate more resources than its remaining budget, including all descendants.

Required negative tests include: incompatible donor interfaces; exhausted child budgets; misleading weak evidence; noisy false improvements; stale cached observations; overfitted production rules; repeated meta-level changes without improvement; candidate attempts to modify evaluation policy; and rollback after a regression. Revoking an asset must identify dependent FIUs and suspend or requalify affected descendants. Keep failed evidence and alternative branches rather than erasing them.

## 17. Hypotheses and MVP roadmap

- EX003-H1: C1 reduces repeated discovery cost relative to C0 on recurring task families. Reject or narrow the claim if persistent assets offer no net benefit.
- EX003-H2: C2 improves qualified yield or regret at equal cumulative resources relative to C1. Test separately on shifted distributions.
- EX003-H3: C3 improves multi-round adaptation relative to C2 after accounting for meta-learning costs. A null or negative result is informative.
- EX003-H4: residual-localized escalation and compatible intermediate reuse improve resource efficiency without increasing regression or false exclusion. Compare against always-escalate and no-reuse ablations.

MVP stage I implements C0/C1 with Python functions, a JSON registry and an independent evaluator. Stage II adds C2 and the diagnostic ranking table. Stage III adds C3 with a small explicit policy library and protected governance. Advance only after reproducibility, budget accounting and failure-path tests pass. Later experiments may substitute learned CCC encoders or LLM-assisted proposal generation without changing the evidence requirements.

## 18. Relay and conclusion

Potential relays include alternative residual classifiers, different donor-selection policies, uncertainty-aware qualification, cross-domain transfer to historical market replay or synthetic geological observations, and formal analysis of recursion stability. Each relay should state what it inherits, what it changes, and how its contribution can be falsified.

A qualified method may solve a task. A qualified production mechanism may improve the discovery of methods. A qualified learning mechanism may improve how those production mechanisms evolve. None of these transitions is guaranteed merely by adding a recursive call.

> The objective is not to maximize the depth of recursion, but to learn whether recursion can produce qualified, reusable intelligence at a sustainable cost.

### Related EFI assets

- [EX-001 — From Mutation to Intelligence Proliferation](EX-001-From-Mutation-to-Intelligence-Proliferation.md)
- [EX-002 — NCII-Based Growing Intelligence Cantilever](EX-002-NCII-Based-Growing-Intelligence-Cantilever.md)
- [EFI-008 — Pipeline and Recursive Method Learning](../papers/EFI-008-Pipeline-and-Recursive-Method-Learning.md)
- [EFI-009 — Learning the Mechanisms of Intelligence Evolution](../papers/EFI-009-Learning-the-Mechanisms-of-Intelligence-Evolution.md)
- [SPEC-003 — Recursive Method Evolution and Qualification](../specs/SPEC-003-Recursive-Method-Evolution-and-Qualification.md)
- [SPEC-005 — Controlled Growth and Evolutionary Governance](../specs/SPEC-005-Controlled-Growth-and-Evolutionary-Governance.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

**Evidence boundary:** This laboratory specifies a proposed implementation and evaluation protocol. No comparative runs, measured gains or cross-repository compatibility audit are claimed. Figure and document links refer to the planned EFI repository layout and require release-time verification.
