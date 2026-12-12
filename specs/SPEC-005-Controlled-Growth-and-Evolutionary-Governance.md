# SPEC-005 — Controlled Growth and Evolutionary Governance

## A Reference Specification for Controlled Intelligence Proliferation, Independent Qualification, and Open-Ended Evolutionary Governance

**Series:** Evolutionary Freedom of Intelligence (EFI)  
**Version:** v0.1.0  
**Date:** 2026-12-12  
**Status:** Proposed reference specification; not an implemented or validated standard.

![From natural irrigation to recursive intelligence engineering](../figures/Fig-017-From-Natural-Irrigation-to-Recursive-Intelligence-Engineering.png)

*Figure 017. The irrigation analogy motivates the engineering of intelligence growth. It does not establish the comparative performance of the proposed architecture.*

## 1. Purpose and scope

EFI investigates whether intelligence can learn not only task methods but also the mechanisms through which methods and intelligence assets grow. This specification defines the control boundary for that investigation. It connects lifecycle coverage (SPEC-001), selective inheritance and seed generation (SPEC-002), recursive method evolution (SPEC-003), and dual-encoding translation (SPEC-004).

Evolutionary freedom means an expanding capacity to discover and qualify possibilities, not unrestricted execution authority. Governance should make exploration affordable, failures informative, integration reversible where possible, and evidence reusable. It must not equate proliferation with competence or suppress alternative approaches merely because they depart from existing structures.

The terms MUST, SHOULD and MAY describe requirements for a proposed conforming EFI implementation, not claims about existing SI implementations. The field names below are provisional interoperability contracts.

## 2. Governance invariants

- **GOV-01 — Separation of proposal and authority.** A candidate MUST NOT grant itself qualification, publication or execution authority.
- **GOV-02 — Evidence preservation.** Original observations, counterexamples, donor references and evaluation versions MUST remain traceable.
- **GOV-03 — Scoped qualification.** Acceptance MUST identify the context, perspective, dependencies, validity interval and permitted uses.
- **GOV-04 — Bounded exploration.** Every growth transaction MUST have enforceable resource and recursion limits.
- **GOV-05 — Controlled integration.** Publication MUST require an authorized gate distinct from candidate generation.
- **GOV-06 — Reversible evolution.** Changes SHOULD be staged and reversible; irreversible effects require explicit authorization and a mitigation plan.
- **GOV-07 — Governed governance evolution.** Proposed changes to control mechanisms MUST be evaluated under an independently authorized policy; a candidate policy cannot authorize its own activation.
- **GOV-08 — Open alternatives.** Rejection in one context MUST NOT automatically imply universal invalidity. Preserve useful residuals and eligible alternative branches.

## 3. Three-plane organization

| Plane | Responsibility | Authority boundary |
|---|---|---|
| Execution | Execute qualified methods, observe outcomes, report residuals | No implicit authority to publish new assets |
| Growth | Localize donors, generate seeds, compose FIUs, propose method and language deltas | Sandbox and proposal permissions only by default |
| Control | Set budgets, evaluate evidence, authorize publication and execution, monitor and revoke | Independently governed; no automatic expansion of authority |

These are logical roles, not necessarily three physical services. A small MVP may implement them within one process, provided permission checks, evaluation inputs and audit records remain independently controlled. A second LLM call alone does not establish independence.

![Functional and growth closures](../figures/Fig-004-Intelligence-Functional-and-Growth-Closures.png)

*Figure 004. Functional and growth closures are coupled through residuals and qualified deltas. Control requirements apply across both closures and recursive mechanism learning.*

## 4. Governed objects and granularity

Governance applies to CCC, Link, SOS, Perspective, Event schemas, encoders, methods, FIUs, donor fragments, seeds, candidate deltas and Evolutionary Mechanism Assets (EMAs). It also applies to evaluators, routing methods, budget allocators and governance-policy proposals.

Qualification of a composite does not automatically qualify each component for independent use. Qualification of a component does not establish qualification of a new composition. A child FIU inherits only explicitly delegated permissions and resource allocations. UTN-compatible identifiers SHOULD be used where available; this specification does not redefine UTN.

## 5. Control policy and resource budgets

A versioned control policy MUST define permitted operations, protected assets, evaluator requirements, evidence thresholds, execution scopes and escalation conditions. Budget accounting includes candidate generation, retrieval, model inference, experiments, validation, storage, maintenance and human review where relevant.

A parent transaction MUST reserve resources before delegating work. Child allocations cannot exceed the parent's remaining allocation. Shared costs must be attributed once, not silently omitted or double-counted. Budget exhaustion stops new work and preserves partial evidence; it does not convert unfinished candidates into qualified assets.

Recommended limits include maximum candidates, FIU depth, concurrent branches, wall time, compute expenditure, external actions and validation attempts. Hard safety and authorization constraints are not exchangeable for expected utility.

## 6. Growth Transaction contract

The following JSON is illustrative and uses synthetic identifiers and budget units. It extends the transaction concept in EXT-006 and SPEC-001–003 without asserting schema compatibility with earlier repositories.

```json
{
  "transaction_id": "gt-005-001",
  "parent_transaction_id": null,
  "policy_ref": "policy:efi-mvp@1",
  "snapshot_ref": "assets:baseline@7",
  "residual_ref": "residual:search-cost@1",
  "learning_level": "method_production",
  "donor_refs": ["method:coarse-search@2"],
  "candidate_refs": ["candidate:adaptive-routing@1"],
  "scope": {"task_family": "synthetic-search", "mode": "sandbox"},
  "budget": {"compute_units": 100, "max_candidates": 8, "max_depth": 2},
  "spent": {"compute_units": 0, "candidates": 0},
  "evaluation_plan_ref": "eval:held-out-search@1",
  "authority_ref": "role:publication-reviewer",
  "state": "proposed",
  "evidence_refs": [],
  "rollback_ref": "assets:baseline@7"
}
```

All references MUST resolve to immutable versions at evaluation time. Mutable aliases may be used for discovery but not as the sole basis of qualification. A transaction MUST distinguish proposed cost from actual expenditure and record termination reasons.

## 7. Candidate lifecycle and publication gate

The proposed state sequence is:

```text
PROPOSED -> ADMITTED -> PROBING -> EVALUATED -> QUALIFIED
                                             -> REJECTED
                                             -> INCONCLUSIVE
QUALIFIED -> PUBLISHED -> SUSPENDED -> REVOKED
                       -> SUPERSEDED
```

Any prepublication state may terminate as CANCELLED or BUDGET_EXHAUSTED. Qualification and publication are distinct. Publication requires a valid qualification record, dependency checks, current policy authorization and a compatible asset snapshot. Stale snapshots require revalidation or explicit conflict resolution. A suspended asset cannot be newly selected for execution. Reinstatement requires an authorized review and current evidence.

CDE Publication Gate is the intended conceptual predecessor; exact integration remains a relay task. Publication SHOULD be atomic with respect to asset registration and audit records. External side effects may require compensating actions rather than literal rollback.

## 8. Weak evidence, low-cost exclusion and MTE

NCII weak evidence can prioritize a donor or seed without establishing truth, causal transfer or execution suitability. Use inexpensive checks before expensive trials: type compatibility, missing preconditions, contradictory evidence, invalid units, prohibited operations and dependency conflicts.

Two-Ways CCC may support positive applicability checks and exclusion of incompatible candidates. MTE-related constraints should be applied through explicitly versioned adapters rather than silently assumed to be equivalent to the EFI gate. Scores may guide search but cannot override hard constraints. Correlated donor evidence must not be counted as independent confirmation.

Low-cost exclusion is itself a learnable method. Its false-negative rate must be measured, including a budgeted sample of excluded candidates, so that efficiency does not destroy exploration diversity.

## 9. Independent qualification contract

A qualification record MUST contain candidate and baseline versions, evaluation scope, evaluator identity and version, dataset or environment references, metrics, uncertainty, counterexamples, resource cost, decision and expiry or review conditions.

Evaluation plans SHOULD be committed before examining held-out results. Separate generation traces from evaluation evidence. Protect test sets against leakage and repeated adaptive overfitting. For high-impact actions, require appropriate domain review and authorization beyond automated scoring.

A candidate may be accepted only if all hard constraints pass and the predefined acceptance rule is satisfied. An inconclusive result is not a pass. The evaluator must report limitations and negative results. A qualified asset may be used only within its qualified scope and separately granted permissions.

## 10. Controlled proliferation and branch management

Maintain a bounded frontier of candidate branches. Prioritize by residual relevance, estimated information gain, cost, uncertainty and diversity. Deduplicate equivalent proposals without erasing distinct provenance. Allocate a limited exploration budget to alternatives that are poorly represented by existing assets.

Differential trees may organize related candidates and qualified variants. Merge only after compatibility and evidence checks. Preserve incompatible but useful alternatives as scoped branches. Prune or archive low-value branches with explicit reasons; do not destroy evidence needed for later counterexample learning.

A growing intelligence cantilever is supported by successive qualified extensions, not by accumulating unverified links. A discovered support can become a donor only under the relevant qualification and access conditions.

## 11. Recursive governance evolution

Governance methods can themselves be learning targets: donor screening, budget allocation, test selection, routing, duplicate detection and monitoring. Their proposed improvements are EMAs or other versioned assets, not automatically authoritative policies.

Distinguish an operational governance method from the authority that approves its deployment. A candidate may propose a new evaluator or policy, but the active independently authorized control policy remains binding during its evaluation. Evaluate changes in shadow mode against fixed external objectives, protected test cases and adversarial failure cases. Require explicit approval for changes to authority, hard constraints or evaluation objectives.

The recursion boundary is an engineering control decision. EFI does not require an infinite stack of evaluators. A trusted external authority and a fixed minimum policy can terminate the chain for an MVP.

## 12. Dual-encoding and language governance

SPEC-004 translation envelopes must preserve source references, uncertainty, schema versions and mapping losses. A fluent reverse translation is not evidence of structural correctness. Metric proximity is not inheritance qualification.

Language Delta proposals require compatibility checks, migration tests and evidence that new distinctions improve downstream tasks. Maintain old decoders or explicit migration mappings when necessary. Prevent candidate encoders, schemas and translation methods from silently rewriting historical observations. Distinguish corrected interpretation from original evidence.

## 13. Monitoring, revocation and collective relay

Monitor task outcomes, resource use, drift, dependency failures, permission violations and changes in donor reliability. When an asset is suspended or revoked, traverse its dependency and inheritance lineage to identify affected descendants. Quarantine affected assets pending impact assessment rather than assuming all descendants are invalid or safe.

A relay package SHOULD include scoped qualification, provenance, licensing and access conditions, negative evidence, dependencies and reproduction instructions. Receiving systems must independently qualify inherited assets for their own contexts. Respect confidentiality and human authorization; sharing intelligence does not imply sharing unrestricted raw data or execution privileges.

## 14. Reference computation interfaces

| Interface | Contract |
|---|---|
| `admit_growth_transaction` | Validate policy, scope, snapshot and resource reservation; return admission or rejection |
| `allocate_child_budget` | Reserve bounded child allocation and record parent dependency |
| `screen_candidate` | Return exclusion reasons, uncertainty and eligible next probes |
| `schedule_probe` | Authorize a sandbox trial within remaining budget |
| `qualify_candidate` | Return independently produced scoped qualification record |
| `publish_delta` | Check authorization, evidence and snapshot; atomically register approved delta |
| `monitor_asset` | Return drift, failures and dependency alerts |
| `suspend_or_revoke` | Disable new use and initiate dependency impact assessment |
| `rollback_transaction` | Restore eligible state or invoke approved compensating procedure |
| `propose_governance_delta` | Create a non-authoritative candidate control improvement |
| `authorize_policy_update` | External authorized decision on a qualified policy proposal |

All mutating interfaces MUST be idempotent for the same operation identifier or explicitly reject duplicates. Errors MUST distinguish policy denial, insufficient budget, invalid evidence, version conflict and infrastructure failure. No error path may implicitly grant permission.

## 15. Reference control loop

```text
policy = load_authorized_policy()
snapshot = pin_asset_snapshot()
tx = admit_growth_transaction(residual, policy, snapshot)
if not tx.admitted: return tx.reason
while budget_available(tx) and frontier_not_empty(tx):
    candidate = select_candidate(tx.frontier)
    screening = screen_candidate(candidate, policy)
    if screening.excluded:
        record_residual_and_reason(screening)
        continue
    evidence = schedule_probe(candidate, tx, policy)
    decision = independent_qualifier(candidate, evidence, policy)
    record(decision)
    if decision.qualified:
        request_authorized_publication(candidate, decision, snapshot)
    else:
        retain_counterexamples(decision)
close_transaction_and_release_unused_budget(tx)
propose_governance_delta(transaction_history)  # proposal only
```

Publication requests can fail even after qualification. The controller must handle conflicts without silently overwriting another transaction. Monitoring continues after publication. The pseudocode is illustrative and omits implementation-specific scheduling and concurrency details.

## 16. Bottom-Up example: adaptive search

Consider a synthetic one-dimensional search task with noisy observations and occasional narrow peaks. A fixed search method produces a residual: excessive evaluation cost or missed peaks. NCII locates a coarse-to-fine search fragment and a noise-aware stopping fragment. The growth plane proposes a composed FIU and a revised screening method.

For illustration, allocate 100 compute units: 15 for localization and generation, 45 for exploratory probes, 30 for held-out qualification, and 10 for monitoring and contingency. These are hypothetical allocations, not measured costs. The controller rejects candidates that exceed bounds or omit required exploration. A candidate that reduces evaluations but misses more peaks than the predefined tolerance fails qualification. A candidate that improves average performance but fails under high noise may be retained as a restricted branch if the predeclared scoped rule permits it.

A later transaction may propose improving the screening method itself. It must be evaluated on fresh task families, including previously excluded alternatives. The original controller remains authoritative until a separately authorized update. This example demonstrates governance of both task-method and method-production learning without requiring live market actions or other irreversible effects.

## 17. MVP conformance and testable hypotheses

Stage I uses a fixed controller, explicit assets, bounded transactions and independent publication. Stage II adds learned screening, routing and translation methods under the fixed policy. Stage III investigates qualified recursive improvements to growth mechanisms and explicitly authorized governance updates. Advancement requires passing the prior stage's failure tests; it is not automatic.

Minimum conformance tests include budget exhaustion, nested budget oversubscription, candidate self-publication, stale snapshot conflict, missing provenance, correlated evidence, failed migration, revoked donor dependency, duplicate publication, evaluator tampering, and rollback after a failed deployment. Tests must verify that failure leaves the active authority boundary intact.

Compare G0–G4 inheritance/proliferation groups and C0–C3 recursive-learning groups under the same task families, initial assets, evaluation rules, tool access and cumulative resource budgets. Add a governance ablation comparing fixed budgeted screening with learned screening under the same independent gate. Any ungoverned comparison must remain isolated in a synthetic sandbox with no external effects.

| Hypothesis | Test and falsification condition |
|---|---|
| SPEC005-H1 | Low-cost exclusion improves qualified yield per resource unit; refuted in the tested scope if savings vanish or valuable candidates are excluded beyond tolerance. |
| SPEC005-H2 | Scoped branching reduces negative transfer compared with unconditional merging; refuted if transfer failures do not decrease at matched cost. |
| SPEC005-H3 | Versioned lineage and revocation reduce recovery cost after injected donor failure; refuted if recovery is no better or introduces unacceptable disruption. |
| SPEC005-H4 | Learned governance methods improve multi-round net competence under fixed independent qualification; refuted if gains disappear on held-out tasks or costs exceed benefits. |
| SPEC005-H5 | Controlled diversity improves discovery of useful alternatives; refuted if matched-budget exploration produces no meaningful benefit. |

Report task utility, qualified yield, false acceptance and exclusion, negative transfer, recovery cost, diversity, total resource expenditure and uncertainty. Do not treat asset count, recursion depth or self-reported confidence as sufficient evidence of progress.

## 18. Open residuals, integration and conclusion

Open issues include efficient qualification at scale, evaluation independence under shared models, cross-BU policy interoperability, revocation propagation, adaptive budget allocation, semantic migration, and long-horizon measurement of net competence. MI-SESI and RDI are proposed domain validation carriers; initial experiments should use historical replay or synthetic environments before any authorized operational deployment.

Related EFI documents:

- [SPEC-001 — Intelligence Lifecycle and Coverage Framework](SPEC-001-Intelligence-Lifecycle-and-Coverage-Framework.md)
- [SPEC-002 — Intelligence Seed and Inheritance Interfaces](SPEC-002-Intelligence-Seed-and-Inheritance-Interfaces.md)
- [SPEC-003 — Recursive Method Evolution and Qualification](SPEC-003-Recursive-Method-Evolution-and-Qualification.md)
- [SPEC-004 — Dual Encoding and Event Translation Interfaces](SPEC-004-Dual-Encoding-and-Event-Translation-Interfaces.md)
- [EXT-006 — From Intelligence Design to Intelligence Growth Engineering](../extensions/EXT-006-From-Intelligence-Design-to-Intelligence-Growth-Engineering.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)
- [Open Residuals and Relay](../research/OPEN-RESIDUALS-AND-RELAY.md)

These links follow the planned EFI repository structure. Compatibility with NCII, FIU, CDE, MTE, UTN and other preceding SI specifications requires a release-stage audit. No experiment, implementation or formal proof of open-ended evolution is claimed here.

The objective of evolutionary governance is not to freeze intelligence within its current structures. It is to preserve the conditions under which new possibilities can be explored, tested, inherited and improved without losing the integrity of the intelligence already accumulated.

> Open the space of intelligence generation. Govern the integration of intelligence. Learn how to improve growth mechanisms without allowing them to authorize their own evolution.

**Controlled growth is not the opposite of evolutionary freedom. It is a proposed engineering condition for sustaining it.**

*Inspire · Explain · Encourage · Relay.*
