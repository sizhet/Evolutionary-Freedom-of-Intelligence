# EX-006 — Intergenerational Intelligence and Collective Learning

## A Bottom-Up Lab for Cross-Generational Intelligence Inheritance, Collective Method Learning, and Open-Ended Evolution

**Series:** Evolutionary Freedom of Intelligence (EFI)  
**Version:** v0.1.0  
**Date:** 2026-12-12  
**Status:** Proposed experimental design; not an executed benchmark.

![Collective Learning and Evolutionary Freedom](../figures/Fig-016-Collective-Learning-and-Evolutionary-Freedom.png)

## 1. Purpose

A generation of intelligence need not begin where its predecessor began. It may inherit observations, qualified methods, methods for producing methods, and potentially the mechanisms through which those production methods evolve. This lab investigates whether such inheritance produces cumulative competence rather than merely cumulative storage.

The objective is to make a small, reproducible computational example of the EFI proposition that collective evolutionary freedom may increase when intelligence can inherit and improve its own means of growth. This is an engineering hypothesis, not a claim about consciousness, human free will, or unlimited computational resources.

## 2. From Individual Learning to Collective Evolution

An isolated learner solves a task and may retain a useful method during its lifetime. A collective system can relay that method to another learner operating in a different context. A stronger relay may transmit the construction process, its failed alternatives, and a qualified procedure for improving that process.

Three collective capabilities are distinguished:

- Collective access: participants can retrieve shared observations and results.
- Collective competence: participants can reuse qualified methods and structural assets.
- Collective evolutionary capability: participants can inherit, evaluate, and improve mechanisms for producing and learning methods.

These capabilities are not guaranteed to increase monotonically. Incompatible assumptions, obsolete methods, excessive coordination costs, and inherited errors can reduce performance.

## 3. Five Levels of Inheritable Intelligence

| Level | Inherited object | Example |
|---|---|---|
| L0 | Knowledge and experience | Search observations, outcomes, counterexamples |
| L1 | Task methods | Coarse-to-fine search with explicit preconditions |
| L2 | Method-production methods | A procedure that composes restart and refinement fragments |
| L3 | Method-learning mechanisms | A residual-driven procedure that revises the producer |
| L4 | Evolutionary mechanism learning | A procedure that proposes and evaluates changes to the learning mechanism |

These are functional roles rather than five new irreducible data structures. CCC, Link, SOS, Event, Method, FIU and Evolutionary Mechanism Asset (EMA) records may represent them. The same asset can occupy different roles in different contexts.

## 4. A Synthetic Multi-Generation Task Environment

Use bounded integer minimization on X = {0, ..., 100}. The evaluator knows the latent objective; the learner sees only requested observations. Four task families extend EX-001 through EX-003:

- F1: f(x) = ((x-a)/100)^2, with a sampled from X.
- F2: f(x) = min(((x-a)/100)^2, 0.03 + ((x-b)/100)^2), with distinct a and b.
- F3: f(x) = 0.2 - 0.2 exp(-(x-a)^2/8), a narrow optimum.
- F4: the F3 objective with observations y = f(x) + epsilon, epsilon sampled independently from N(0, sigma^2), sigma in {0.01, 0.03, 0.06}.

The true minimizer is a in all four families. The evaluator scores the latent objective at the returned point, not the most favorable noisy observation. Learners must not access a, b, latent objective values, or held-out seeds except through the authorized observation interface.

Use four generations with changing mixtures of families, plus a final unseen mixture. Generation means a fresh learner instance with a defined inheritance package, not a biological generation or necessarily a newly trained model.

## 5. Generational Relay Scenario

| Generation | Training mixture | Potential residual | Candidate contribution |
|---|---|---|---|
| Gen 0 | F1 | Excessive local search cost | Local refinement method |
| Gen 1 | F1, F2 | Premature local convergence | Restart fragment and conditional composition |
| Gen 2 | F2, F3 | Missed narrow basins | Exploratory coverage and adaptive refinement |
| Gen 3 | F3, F4 | False comparisons under noise | Repeated observation and uncertainty-aware selection |
| Final receiver | Held-out mixture of F1–F4 | Transfer and coordination costs | Independent assessment of inherited capability |

The table describes possible discoveries, not results. No generation is required to discover a particular method. A failure to discover or transfer a useful asset is a valid experimental outcome.

## 6. A Worked Inheritance Example

Suppose Gen 1 records a local-search failure and proposes a restart fragment. Gen 2 encounters a narrow optimum centered at x=73. For the F3 function, f(50) is approximately 0.2, f(70) is approximately 0.17892, f(75) is approximately 0.07869, and f(73)=0.

These are analytic values, not measured agent results. A hypothetical coarse probe at 75 may justify a local refinement around that point. A probe at 70 alone may be insufficient under substantial noise. The receiver may inherit the restart fragment while replacing its stopping condition and sampling schedule.

NCII permits the receiver to inherit only the useful fragment, subject to a new qualification scope. A qualified composition may become a donor for Gen 3. The producer that discovered the composition may separately become a candidate EMA. This separates task success from evidence that the production mechanism generalizes.

## 7. Minimum Intergenerational Intelligence Package

A relay package should contain enough information for the receiver to interpret, reproduce, challenge and conditionally inherit its contents. The following JSON is illustrative and is not a finalized cross-repository schema.

```json
{
  "package_id": "relay-gen2-v1",
  "schema_version": "0.1.0",
  "source_generation": 2,
  "parent_packages": ["relay-gen1-v1"],
  "assets": [
    {
      "asset_ref": "method:adaptive-refinement@1",
      "role": "L1",
      "status": "candidate",
      "donor_refs": ["method:restart@1"],
      "conditions": ["bounded integer domain", "authorized probe budget"],
      "evidence_refs": ["event:trial-017"],
      "counterexample_refs": ["event:missed-basin-004"],
      "dependencies": ["interface:observe@1"]
    }
  ],
  "mechanism_refs": [],
  "policy_ref": "policy:receiver-independent-v1",
  "resource_ledger_ref": "ledger:gen2",
  "revocation_refs": [],
  "provenance_ref": "manifest:gen2-v1"
}
```

The package is a transport envelope, not an authorization token. Candidate assets remain candidates. A receiver must verify provenance, dependency compatibility, scope, evidence availability and local execution permission. Missing evidence must remain explicitly missing.

## 8. NCII and Active Support Discovery

The receiver localizes its residual and searches potential donors across upstream observations, downstream outcomes, lateral methods, perspectives, computational planes and domains. Donor similarity is only a retrieval signal. A second-stage inspection checks actual CCC conditions, Link semantics, SOS organization, method contracts and counterexamples.

Full inheritance copies a compatible method within its qualified scope. Partial inheritance selects fragments. Conditional inheritance attaches new context constraints and requires appropriate tests. Multi-source inheritance may compose fragments from several generations or independent participants.

The receiver records why each donor was accepted, rejected or deferred. Rejected donors may remain useful under another perspective. A revocation or contradiction must propagate to affected descendants through the lineage graph.

## 9. FIU-Based Collective Relay Pipeline

A mother FIU coordinates the following child FIUs:

1. Receive and validate the package manifest.
2. Localize the current task or learning residual.
3. Retrieve potential donors and inspect source evidence.
4. Construct inheritance proposals and candidate seeds.
5. Compose and execute bounded experimental methods.
6. Independently qualify candidates and check regressions.
7. Integrate authorized deltas and preserve failed trials.
8. Evaluate the production process and propose mechanism changes.
9. Export a new versioned relay package.

Each child receives a bounded budget from its parent. Shared intermediate results may be reused only when input, context, version and authorization match. The evaluator and publication authority remain independent of candidate production.

## 10. Intergenerational Inheritance Ablation: I0–I4

| Group | Package available to each new generation |
|---|---|
| I0 | No inherited package; fresh independent learner |
| I1 | L0 observations, knowledge and results |
| I2 | L0–L1, including qualified task methods |
| I3 | L0–L3, including method-production and method-learning mechanisms |
| I4 | L0–L4, including qualified procedures for improving evolutionary mechanisms |

All groups use the same base learner, task schedule, initial donor library, observation API and protected evaluation policy. A group may learn locally during a generation, but its outgoing package is restricted to its assigned inheritance level. I0 receives the common initial library but no prior-generation additions.

I3 combines L2 and L3 for a compact first experiment. A later I3a/I3b ablation should separate their contributions. I4 does not receive authority to change the protected evaluator or its own permissions.

## 11. Collective Learning Ablation: CL0–CL4

A separate experiment compares parallel participants within a generation:

| Group | Collective organization |
|---|---|
| CL0 | Independent participants |
| CL1 | Shared text, observations and results |
| CL2 | Shared structural assets and whole methods |
| CL3 | NCII fragment inheritance, seeds and FIU composition |
| CL4 | Shared and evolving method-production and learning mechanisms |

Use four participants with disjoint training tasks and a common held-out evaluation set. Compare aggregate performance and the performance of a fresh receiver. Keep total collective resources equal, not merely the budget per participant. I and CL are distinct axes: inheritance across generations and organization across participants. A factorial experiment can follow once each axis is understood.

## 12. Experimental Protocol and Resource Accounting

Proposed initial configuration: 40 training tasks per generation per group, 80 final held-out tasks, 10 independent seeded repetitions, and at most 40 objective observations per task. Use the same sampled tasks across groups. Keep training, development qualification and final evaluation seeds disjoint. Do not feed final evaluation outcomes back into the tested lineage.

For the first implementation use deterministic Python producers and fixed proposal limits. For an LLM-backed extension, pin model versions and prompts and record tokens, calls and tool use. Account for objective probes, proposal generation, retrieval, storage, translation, communication, qualification, mechanism learning and human annotation. Charge the cost of building inherited assets to the lineage that uses them; report both cumulative and marginal receiver costs.

Set total budgets before the experiment. Report performance against several budget levels rather than treating unlike resource types as interchangeable without an explicit conversion policy.

## 13. Independent Qualification and Stage Gates

A candidate task method may be promoted for a declared scope if it improves development-set mean latent regret by at least 5% relative to the incumbent, without increasing the 90th percentile regret by more than 0.01, and remains within budget. These thresholds are proposed starting values, not established standards. If the incumbent mean regret is zero, require non-inferiority and a separately measured cost reduction instead.

A production mechanism must be tested on fresh method-production tasks; a learning mechanism must be tested across multiple fresh production rounds. A single successful task cannot qualify an EMA. Use paired uncertainty estimates and retain inconclusive candidates without granting execution privileges.

Publication requires independent authorization, versioned dependencies and a rollback reference. Governance changes follow SPEC-005 and are not self-authorized by the candidate.

## 14. Evaluation Metrics

Measure final receiver competence, cumulative lineage competence and cost:

- Latent simple regret: f(x_returned) - min_x f(x).
- Success rate: proportion with regret at most 0.01.
- Transfer gain: paired receiver performance relative to I0 or the relevant CL baseline.
- Qualified asset reuse: fraction of accepted inherited assets actually used in qualified executions.
- Production yield: qualified useful deltas per proposal and per unit of resource.
- Negative transfer: inherited executions that perform worse than the corresponding fresh baseline.
- Contamination and recovery: affected descendants and cost of revocation or rollback.
- Mechanism improvement: held-out production efficiency across rounds, including the cost of learning the mechanism.

Report means, medians, tail regret, paired confidence intervals and resource-performance frontiers. Asset counts, lineage depth and message volume are diagnostic measures, not evidence of intelligence growth by themselves.

## 15. Reference Execution Skeleton

```python
for group in inheritance_groups:
    for seed in experiment_seeds:
        package = None
        ledger = ResourceLedger(total_budget)
        for generation, tasks in enumerate(training_schedule(seed)):
            learner = fresh_learner(base_config)
            receiver = verify_and_filter(package, group, protected_policy)
            learner.import_candidates(receiver)
            for task in tasks:
                result = execute_bounded(learner, task, ledger)
                residual = localize_residual(result, learner.history)
                candidates = propose_deltas(learner, residual, ledger)
                qualified = independent_qualify(candidates, dev_tasks, ledger)
                authorized_merge(learner, qualified, protected_policy)
            propose_and_test_mechanism_updates(learner, dev_tasks, ledger)
            package = export_allowed_assets(learner, group, ledger)
        final_receiver = fresh_learner(base_config)
        final_receiver.import_candidates(
            verify_and_filter(package, group, protected_policy)
        )
        evaluate_frozen_receiver(final_receiver, held_out_tasks(seed), ledger)
```

This is interface-level pseudocode, not executable software. The implementation must enforce package restrictions, prevent evaluation leakage, and charge every nested operation to the resource ledger. Final receiver adaptation, if studied, must be a separate protocol with equal adaptation budgets.

## 16. Failure Paths and Falsifiable Hypotheses

Inject a donor with incompatible units, a stale schema, a misleading success summary, a missing evidence reference, a revoked dependency and a producer that attempts to bypass qualification. Verify quarantine, explicit residual creation, dependency tracing and recovery. Also test duplicated packages, conflicting donors and interrupted publication.

| ID | Hypothesis | Evidence against the hypothesis |
|---|---|---|
| EX006-H1 | Qualified method inheritance improves receiver competence over knowledge-only inheritance at comparable cost. | I2 does not improve the held-out resource-performance frontier over I1. |
| EX006-H2 | Inheriting production and learning mechanisms improves multi-round qualified production yield. | I3 provides no sustained gain over I2 after charging mechanism costs. |
| EX006-H3 | Inheriting evolutionary mechanism learning improves adaptation to changing task mixtures. | I4 fails to outperform I3 or increases harmful transfer and cost. |
| EX006-H4 | Selective collective inheritance improves reuse relative to whole-method sharing. | CL3 provides no net gain over CL2 or increases contamination. |
| EX006-H5 | Collective mechanism learning can improve fresh receiver competence beyond shared structural assets. | CL4 provides no sustained gain over CL3 under equal collective budgets. |

Null or negative results are useful relay assets. They may identify the conditions under which simpler inheritance or independent exploration is preferable.

## 17. Minimum Implementation and Relay Directions

A first MVP requires Python functions, JSON or SQLite asset storage, a dependency graph, a resource ledger and an independent evaluator. No new LLM training is required. Suggested modules are `tasks.py`, `observe.py`, `assets.py`, `relay.py`, `producers.py`, `qualification.py`, `ledger.py`, and `run_experiment.py`.

![From Natural Irrigation to Recursive Intelligence Engineering](../figures/Fig-017-From-Natural-Irrigation-to-Recursive-Intelligence-Engineering.png)

The irrigation analogy illustrates the distinction between receiving intelligence resources, building channels for reuse, and inheriting the ability to improve those channels. It is an analogy, not empirical evidence that engineered dual encoding must outperform existing LLMs.

Possible relays include cross-domain transfer from synthetic search to authorized RDI observations or historical MI-SESI replay, heterogeneous learner teams, learned CCC encoders, Event Language evolution, and federated asset registries. No live trading or external intervention is required. Preserve licensing, provenance and privacy boundaries when exchanging assets.

## 18. Conclusion and Related EFI Assets

A generation may inherit a solution. It may inherit a method for finding solutions. It may also inherit a qualified mechanism for improving the way such methods are learned. The last possibility is the central research opening of this example.

The experiment does not establish unlimited evolution. It asks whether finite, governed relays can sustain measurable improvements across changing environments, and whether the ability to grow intelligence can itself become an inheritable intelligence asset.

> The inheritance of intelligence may become the inheritance of the capacity to grow intelligence.

Related reading:

- [EFI-011 — From Genetic to Intergenerational Intelligence Inheritance](../papers/EFI-011-From-Genetic-to-Intergenerational-Intelligence-Inheritance.md)
- [EFI-014 — Collective Learning and the Future of Intelligence Evolution](../papers/EFI-014-Collective-Learning-and-the-Future-of-Intelligence-Evolution.md)
- [EXT-005 — Human Freedom and Intergenerational Intelligence](../extensions/EXT-005-Human-Freedom-and-Intergenerational-Intelligence.md)
- [SPEC-002 — Intelligence Seed and Inheritance Interfaces](../specs/SPEC-002-Intelligence-Seed-and-Inheritance-Interfaces.md)
- [SPEC-003 — Recursive Method Evolution and Qualification](../specs/SPEC-003-Recursive-Method-Evolution-and-Qualification.md)
- [SPEC-005 — Controlled Growth and Evolutionary Governance](../specs/SPEC-005-Controlled-Growth-and-Evolutionary-Governance.md)
- [EX-003 — Recursive Method Learning Pipeline](EX-003-Recursive-Method-Learning-Pipeline.md)
- [EX-005 — Three-Stage Dual-Encoding MVP](EX-005-Three-Stage-Dual-Encoding-MVP.md)

**Evidence boundary:** All experimental groups, thresholds, sample sizes and package fields are proposed reference designs. The analytic example is not an executed experiment. No performance advantage, formal completeness, or cross-repository interface conformance is asserted. Verify relative links, figure assets and compatibility with prior SI specifications before release.
