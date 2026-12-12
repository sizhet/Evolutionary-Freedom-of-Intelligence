# EFI-008 — Pipeline and Recursive Method Learning

## From Compositional Intelligence Production to the Recursive Evolution of Method Learning

**Series:** Evolutionary Freedom of Intelligence (EFI)  
**Version:** v0.1.0 | **Date:** 2026-12-12  
**Status:** Research perspective, proposed architecture, and experimental design; not an implementation report.

![Pipeline and Recursive Method Learning](../figures/Fig-008-Pipeline-and-Recursive-Method-Learning.png)

*Figure 8. Proposed coupling of intelligence seeds, compositional FIUs, qualified method assets, and recursive learning of their production mechanisms.*

## Abstract

Intelligence proliferation creates possibilities; it does not by itself create reliable intelligence production. This paper proposes a pipeline-based organization of method learning in which selectively inherited intelligence fragments, generative method seeds, executable methods, observations, and qualification processes participate in recursively composable Flow Intelligence Units (FIUs). Two coupled learning layers are distinguished: learning methods that solve tasks, and learning methods that generate, organize, evaluate, and improve those task-solving methods. Qualified outputs can become donors for subsequent generations, while residuals direct further exploration. The architecture connects NCII, the Growing Intelligence Cantilever, functional and growth closures, and the proposed Word-Encoding/CCC-Encoding dual architecture. A bottom-up example and controlled comparison protocol make the proposal open to empirical challenge. The central hypothesis is that organizing and learning the mechanisms of intelligence production can improve cumulative competence under bounded resources, rather than merely increase the number of generated assets.

**Keywords:** Structural Intelligence, FIU, NCII, method learning, pipeline, intelligence proliferation, residual, recursive evolution, evolutionary freedom.

## 1. Motivation: From Seeds to Production

EFI-005 and EFI-006 distinguish intelligence inheritance and proliferation from local mutation alone. EFI-007 describes how a qualified structure can extend toward an unresolved gap with support from multiple sources. Yet a collection of promising seeds is not an operational method. A donor may have an incompatible interface; a candidate may fail under a new constraint; a useful fragment may require several complementary fragments before it can produce a useful result.

The missing organizational question is how to turn heterogeneous possibilities into reproducible production processes. A pipeline is proposed as a unit of such organization. It connects discovery, inheritance, transformation, execution, observation, qualification, and integration. Its value lies not merely in sequencing operations, but in making the organization of those operations available for learning.

## 2. A Pipeline Is More Than a Fixed Sequence

A conventional fixed pipeline executes an established arrangement of stages. An intelligence-learning pipeline may also select, branch, substitute, compose, and revise stages under explicit constraints. It can be represented as a typed calling graph with dependencies, conditions, resource budgets, and observable outcomes. A simple linear sequence is a special case.

The following are distinct learning objects:

- Node intelligence: what a stage does and under which conditions it is useful.
- Link intelligence: which outputs can support which inputs, including conversion and compatibility requirements.
- Path intelligence: which combinations of stages solve a class of problems.
- Organizational intelligence: how paths are generated, selected, tested, and revised.

A path that works is evidence about a particular configuration, not proof that every node or link is independently useful. Ablation and controlled substitution are needed to separate their contributions.

## 3. Flow Intelligence Units as Compositional Building Blocks

EFI inherits the FIU research direction rather than replacing its specifications. An FIU is treated here as an organizational unit for a flow of intelligence, with a declared purpose, interfaces, executable or interpretable method, evidence, and conditions of applicability. An FIU may contain child FIUs and may itself participate in a larger flow.

A proposed minimal EFI-facing view is:

| Field | Purpose |
|---|---|
| Identity and version | Stable reference and reproducibility |
| Purpose and scope | Task, context, and applicability boundaries |
| Input/output contracts | Typed CCC, Link, SOS, Event, or other assets |
| Calling structure | Dependencies, branches, and child FIUs |
| Execution policy | Resource limits, stopping rules, permissions |
| Evidence and residuals | Observations, failures, uncertainty, provenance |
| Qualification state | Candidate, scoped acceptance, rejection, retirement |
| Lineage | Donors, transformations, parent and child versions |

This is a proposed adapter view, not a claim of compatibility with every existing FIU interface. The canonical FIU and NCII specifications should govern implementation alignment.

## 4. Mother–Child FIUs and Recursive Composition

A mother FIU may organize child FIUs for a task. A method-generating mother FIU may also propose a new child FIU, test its behavior, and submit it for qualification. A child can subsequently become a mother in another context. These are functional roles, not permanent ranks.

Composition and generation must remain distinguishable: calling an existing child does not create a new method; constructing a novel child does not qualify it. Shared intermediate results may be reused only when their provenance, context, version, and dependency conditions remain compatible. Delta-aware reuse should invalidate affected results rather than silently reuse stale evidence.

Recursive composition is bounded at execution time by depth, cost, time, and cycle policies. Recursive representation does not require unbounded runtime recursion.

## 5. Two Layers of Method Intelligence

| Layer | Learning object | Typical output |
|---|---|---|
| Task-method intelligence | How to solve a task | A qualified task FIU or method path |
| Method-production intelligence | How to discover, generate, compose, test, and improve task methods | A qualified generation or learning FIU |

The second layer can itself be represented through methods and FIUs. Consequently, it may become a learning object of a further layer. This is the architectural opening toward learning the mechanisms of intelligence evolution.

A system that generates many solutions with an unchanged generator exhibits proliferation, but not necessarily learning of its production mechanism. A system that changes its generator must demonstrate that the change improves future production under comparable conditions. Merely rewriting a prompt or increasing search budget is insufficient evidence.

## 6. A Coupled Production and Growth Pipeline

A proposed operational cycle is:

1. Represent the task and its constraints using available structural assets.
2. Localize relevant methods and residuals through qualified perspectives.
3. Retrieve donor fragments and propose NCII inheritance candidates.
4. Generate seeds and assemble candidate FIU paths.
5. Exclude incompatible candidates through inexpensive checks.
6. Execute bounded probes and collect observations.
7. Qualify candidates against independent acceptance criteria.
8. Integrate accepted deltas with scope, lineage, and rollback information.
9. Analyze production traces and propose improvements to the production pipeline.
10. Evaluate those improvements on separate tasks before promotion.

Stages 1–8 couple functional and growth closures. Stages 9–10 open the growth mechanism itself to learning. Rejected candidates remain evidence where retention is appropriate; they do not become trusted execution assets by default.

## 7. NCII and Generative Method Seeds

NCII supplies a route from existing intelligence to new candidate intelligence. Partial, conditional, and multi-source inheritance allow a pipeline to reuse a useful property without importing an entire donor method. A seed may contain a transferable relation, a parameterization strategy, a constraint, a method fragment, or a hypothesis about composition.

Weak evidence can justify allocating a small exploration budget. It cannot establish correctness or authorize unrestricted deployment. Donor qualification does not automatically transfer to a recipient. The receiving context must qualify the inherited contribution, including its interactions with other fragments.

A pipeline can also learn which donor selection and seed construction strategies are productive. This makes NCII not only a component of method generation, but a potential learning object within method-production intelligence.

## 8. Residual-First Direction and the Growing Cantilever

Unrestricted composition produces a combinatorial search problem. Residuals supply direction: identify what the current method cannot explain, achieve, or satisfy. A residual may concern performance, correctness, coverage, resource use, or the absence of an adequate representation.

The Growing Intelligence Cantilever offers a construction pattern: extend a qualified anchor by a small candidate delta; actively seek support from upstream, downstream, lateral, cross-perspective, or cross-domain sources; test the extension; and promote it only within its demonstrated scope.

A failed extension can reveal a missing support, a mistaken perspective, or an invalid inheritance assumption. Such failures can improve the next search policy. The physical cantilever analogy is inspirational, not a mechanical law of intelligence.

## 9. Conceptual Computational Skeleton

Let `A_t` be the versioned qualified asset registry, `E_t` the available observations, `R_t` the localized residuals, and `G_t` the current method-production policy. Let `B_t` denote a bounded resource budget.

```text
C_t = Generate(G_t, A_t, E_t, R_t, B_t)
O_t = Probe(C_t, B_t)
D_t = Qualify(C_t, O_t, constraints, independent_evidence)
A_(t+1) = Integrate(A_t, D_t)

P_t = ProposePolicyDelta(G_t, production_traces, R_t)
G_(t+1) = PromoteIfQualified(G_t, P_t, held_out_tasks, B_meta)
```

The symbols describe interfaces, not a solved optimization problem. Integration can reject a delta, narrow its scope, or retire a previously accepted asset. Promotion of a policy delta requires evidence separate from the traces used to propose it. `B_meta` must be accounted for in comparisons; learning overhead is not free.

The recursive possibility arises because `G_t` can itself be represented as a compositional method asset. A higher-level policy may propose improvements to it, subject to the same separation of proposal and qualification. No infinite hierarchy is required for an MVP.

## 10. Three Planes and Generational Lineage

For an initial implementation, three functional views are useful: execution, learning, and governance. These are local organizational views, not a replacement for canonical SI plane definitions.

Execution produces outcomes and observations. Learning proposes changes to assets and production methods. Governance determines admissibility, budgets, permissions, qualification, and promotion. A learning component should not silently weaken the criteria by which its own proposals are accepted.

Record both differential lineage (what changed relative to a parent) and generational lineage (which donors and production processes contributed). Multiple donors may produce a graph rather than a single tree. Differential trees may organize particular perspectives on that graph without discarding cross-lineage provenance.

A qualified child method can become a donor in another pipeline. A qualified production method can help create further generations of methods. This is a potential mechanism of collective and intergenerational intelligence accumulation.

## 11. Word-Encoding and CCC-Encoding Intelligence

The proposed dual-encoding architecture provides a research context for pipeline learning. A Word-Encoding LLM may propose methods, interpret observations, and discover candidate relations. A CCC-Encoding component may organize typed structural assets, localize residuals, retrieve donors, and support qualification. The latter need not initially be a separate neural model: an explicit structural engine is a valid MVP starting point.

Bidirectional Event-language conversion can connect linguistic observations to structural events and return structural evidence to the language model. For example, a report that a method succeeds under condition A but fails under condition B can become a versioned event linking the method, context, outcome, and residual. Conversion must preserve uncertainty and provenance; it must not turn an unverified explanation into an observed fact.

Production traces then become potential learning material for both components. Whether learned CCC encoding improves retrieval, transfer, or method learning beyond explicit assets and text memory remains an empirical question.

## 12. Bottom-Up Example: Learning an Adaptive Search Pipeline

Consider a simulator in which a controller must locate a target under variable noise and a limited number of observations. A baseline FIU performs a fixed coarse-to-fine search. In a high-noise regime, early observations sometimes send the search down the wrong branch.

A residual records incorrect localization and wasted probes. Candidate donors include repeated measurement from a noise-filtering method, adaptive step sizing from another search method, and a stopping rule from a resource-constrained controller. NCII proposes conditional inheritance of these fragments rather than wholesale replacement.

A mother FIU constructs alternative paths: coarse probe, uncertainty estimate, optional repeat, refinement, and stopping. Interface checks reject incompatible units before simulation. Bounded probes compare candidate paths against the baseline using the same target distribution and observation budget. A candidate that improves reliability only under high noise is stored with that condition, not promoted universally.

At the second learning layer, production traces may suggest that uncertainty checks should precede expensive refinement when measurement variance is high. This is a candidate improvement to the method-generation policy. Test it on new target distributions and a different search task before accepting it. If it fails to transfer, retain the narrower task method and reject or scope the policy delta.

This example is a proposed lab, not a reported result. It separates successful task execution from successful learning of how to produce task methods.

## 13. Controlled Comparison: G0–G4

| Group | Allowed growth mechanisms |
|---|---|
| G0 | Local mutation of the baseline method |
| G1 | Whole-method imitation or transfer, in addition to G0 |
| G2 | Partial and conditional NCII inheritance, in addition to G1 |
| G3 | Generative seeds and compositional FIU pipelines, in addition to G2 |
| G4 | Recursive production-policy learning and residual feedback, in addition to G3 |

Use the same initial assets, tasks, external access, base model where applicable, and independent qualification rules. Match total resource budgets, including generation, execution, verification, storage, and meta-learning costs. Run multiple random seeds and report uncertainty. Reserve held-out tasks and later rounds for testing cumulative improvement. A nested comparison identifies incremental effects but does not fully isolate interactions; add factorial ablations where feasible.

Measure task success, cost per qualified method, gap-bridging success, transfer to new contexts, false acceptance, regressions, and net competence over rounds. Track candidate count separately from qualified assets and actual task competence. A larger registry with worse reliability is not successful growth.

## 14. Isolating Recursive Method Learning

A complementary experiment compares fixed generation (C0), growing task-method assets with a fixed generator (C1), learned method generation (C2), and learning improvements to the learning mechanism itself (C3). These are proposed operational categories; each must specify which policy components may change.

Freeze the evaluation suite and acceptance rules before experimentation. Compare performance on unseen task families and measure whether improvements persist after controlling for additional compute and accumulated assets. Include a frozen-policy replay using the same asset registry to distinguish asset accumulation from production-policy improvement.

A null result, increased verification cost, or declining transfer performance would weaken the hypothesis that recursive method learning provides a net advantage in that setting.

## 15. Controlled Proliferation and Failure Modes

Important risks include combinatorial explosion, incompatible compositions, correlated donor errors, circular evidence, stale intermediate results, benchmark leakage, and policy drift. A recursive learner can amplify errors as readily as useful methods if qualification is weak.

Use explicit candidate budgets, typed contracts, provenance, independent tests, scoped acceptance, versioned policies, and reversible deltas. Detect dependency cycles and enforce stopping rules. Deduplicate equivalent candidates without discarding distinct evidence. Keep a trusted baseline and regression suite. Human approval and external governance remain necessary where the application demands them.

Stop a growth episode when its budget is exhausted, no admissible candidate remains, or the expected value of further exploration falls below a declared threshold. Unresolved residuals may be recorded for later relay rather than forced into an artificial closure.

## 16. The Irrigation Analogy: Learning to Build Better Infrastructure

The EFI irrigation analogy distinguishes reliance on upstream intelligence supply from engineered collection, organization, distribution, and reuse. A pipeline resembles an engineered network of reservoirs, channels, gates, and monitoring stations. FIUs represent reusable functional sections; residuals indicate shortages or inefficiencies; qualification protects against unsafe or ineffective changes.

Recursive method learning adds a further possibility: the system learns how to improve the design and operation of the irrigation infrastructure itself. It is no longer only a consumer of available water or a producer of crops; it may improve the mechanisms that make production possible.

Existing LLM systems already contain substantial engineered training, tool use, and feedback mechanisms. The analogy therefore expresses a proposed additional organizational capability, not a literal description of current LLMs or a prediction of measured yield.

## 17. Claims, Evidence Boundaries, and Relay

This paper supports EFI-C04 (coupled closures), EFI-C05 (inheritance and composition), EFI-C06 (recursive method learning), and EFI-C09 (dual encoding). The architecture is conceptual. The comparative advantages are hypotheses. Neither recursive representation nor a successful single pipeline establishes open-ended evolution, consciousness, or unlimited growth.

Open research questions include: What is the appropriate FIU granularity? When does reuse outperform regeneration? Which residual representations best direct composition? How should correlated evidence be discounted? When does meta-learning cost exceed its benefit? Can production policies transfer across domains? Which governance mechanisms remain stable as learning policies evolve?

The relay invites independent implementations, negative results, alternative architectures, and interface refinements. A contributor need not adopt the entire SI framework. A reproducible counterexample may be as valuable as a successful method.

### Companion texts

- [EFI-004 — Functional and Growth Closures](EFI-004-Intelligence-Functional-and-Growth-Closures.md)
- [EFI-005 — NCII and Intelligence Seed Proliferation](EFI-005-NCII-and-Intelligence-Seed-Proliferation.md)
- [EFI-007 — Growing Intelligence Cantilever](EFI-007-Growing-Intelligence-Cantilever.md)
- [EFI-009 — Learning the Mechanisms of Intelligence Evolution](EFI-009-Learning-the-Mechanisms-of-Intelligence-Evolution.md)
- [SPEC-003 — Recursive Method Evolution and Qualification](../specs/SPEC-003-Recursive-Method-Evolution-and-Qualification.md)
- [EX-003 — Recursive Method Learning Pipeline](../examples/EX-003-Recursive-Method-Learning-Pipeline.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

These links refer to the planned EFI repository structure. Formal citations and interface versions for the preceding FIU, NCII, MET, DGML-IFL, and related SI research should be reconciled before release.

## 18. Conclusion: From Intelligence Production to Learning Its Production

The potential value of a pipeline is not limited to executing a known sequence. It may make the process of intelligence production explicit enough to be inspected, inherited, recomposed, tested, and improved. FIUs provide compositional units; NCII supplies selective inheritance; seeds organize possibilities; residuals direct exploration; qualification governs integration. Recursive method learning may then improve how these mechanisms work together.

A successful method can become an intelligence asset. A successful pipeline can become a method-production asset. A successful improvement to that pipeline can become evidence for learning how to improve intelligence production itself.

> Intelligence may learn how to produce methods, how to organize the production of methods, and how to improve the mechanisms through which that production evolves.

The freedom envisioned by EFI is not freedom from evidence or constraints. It is the possibility of discovering and qualifying new ways to grow within them.

**From intelligence production, to learning intelligence production, to the evolution of intelligence production mechanisms.**
