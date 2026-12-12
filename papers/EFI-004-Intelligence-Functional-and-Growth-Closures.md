# EFI-004 — Intelligence Functional and Growth Closures

## Closing the Mechanisms of Intelligence Growth without Closing the Space of Evolution

**Series:** Evolutionary Freedom of Intelligence (EFI)  
**Version:** v0.1.0  
**Date:** 2026-12-12  
**Status:** Conceptual framework and open research proposal; implementation and comparative validation remain open.

![Functional and growth closures](../figures/Fig-004-Intelligence-Functional-and-Growth-Closures.png)

*Figure 4. Proposed coupling of functional and growth closures. The diagram describes an architectural hypothesis, not a validated autonomous system.*

## Abstract

Intelligence may be organized not only to solve problems but also to learn from the process of solving them. This distinction motivates two coupled closures: a **Functional Closure**, through which existing intelligence is localized, organized, executed, and evaluated; and a **Growth Closure**, through which experience, residuals, inherited intelligence, and generative seeds produce qualified changes to the intelligence system itself. The addition of Node CCC Intelligence Inheritance (NCII) to the Structural Intelligence (SI) research program suggests a particularly important connection between these closures: existing intelligence can become a donor of new intelligence rather than merely a resource for execution. This paper explains the proposed architecture, its historical motivation, its recursive extension to method-learning mechanisms, and its implications for evolutionary freedom. Closure is used in an operational and architectural sense, not as a proof of mathematical completeness, convergence, or unlimited progress. The central proposition is that closure of a growth mechanism need not imply closure of its evolutionary space.

## 1. From solving problems to growing problem-solving intelligence

A conventional computational system may repeatedly solve problems using a relatively stable collection of methods. Its improvement often requires an external designer to identify limitations, construct new methods, and integrate them into the system.

Learning systems already relax this separation in important ways. Parameter learning, reinforcement learning, program synthesis, and continual learning can all change aspects of problem-solving behavior. EFI asks a complementary question: can the structures, methods, and mechanisms of method learning themselves become identifiable, inheritable, and qualified objects of growth?

The distinction is not between systems that learn and systems that do not. It is between different objects and organizational levels of learning.

The historical SI research trajectory has gradually moved from CCC, differential trees, localization, and structural computation toward residual-driven method learning, generative method seeds, FIU composition, and NCII inheritance. These developments motivate a coupled architecture in which the experience of using intelligence becomes material for growing intelligence.

## 2. What closure means — and what it does not mean

A closure in this paper is a repeatable operational cycle with explicit interfaces through which outputs and feedback can become inputs to subsequent operations.

| Property | Intended meaning |
|---|---|
| Functional closure | A task can pass through representation, localization, method selection, execution, and outcome assessment. |
| Growth closure | Experience or residuals can trigger candidate generation, qualification, integration, and subsequent reuse. |
| Coupled closure | Functional experience informs growth; qualified growth changes later functional behavior. |
| Recursive closure | Selected growth mechanisms can themselves become objects of controlled learning. |

Closure does not establish that every task can be solved, every residual eliminated, every method discovered, or every future cycle improved. Nor does it imply independence from external observations, human participation, computation, or environmental resources.

A cycle may terminate with a failure report, a deferred residual, or a decision to retain the current method. These are legitimate outcomes. A system that always claims improvement is not necessarily a learning system; it may simply lack adequate qualification.

## 3. Functional Closure: using existing intelligence

The functional cycle begins with a task situated in a context. It may be described as:

```text
Task / Event / Context
    -> Represent and frame
    -> Localize relevant intelligence
    -> Select or compose a method
    -> Execute under constraints
    -> Observe and qualify the outcome
    -> Return result, evidence, and residuals
```

CCC and Link provide candidate representation objects; SOS organizes subject-related states and structures; differential trees and metric encodings support localization at multiple granularities. Calling Graphs, FIUs, and method assets support the organization of operations. Two-Ways CCC and other qualification mechanisms can contribute to checking applicability and consistency.

These are complementary architectural roles, not a requirement that every task invoke every SI mechanism. A simple task should remain simple. The functional closure should support early termination, low-cost exclusion, and fallback when a proposed method is unsuitable.

The result of execution should include more than an answer. Where feasible, it should retain the relevant context, method version, observations, cost, constraints, and evidence of success or failure. This makes functional experience available for later learning.

## 4. Growth Closure: producing qualified intelligence changes

The growth cycle transforms experience into candidate intelligence assets and evaluates their value.

```text
Experience / Residual / Opportunity
    -> Localize the gap and its context
    -> Retrieve donors and generative seeds
    -> Inherit, mutate, transfer, or compose candidates
    -> Execute controlled probes
    -> Qualify against evidence and constraints
    -> Integrate, branch, defer, or reject
    -> Observe subsequent use and new residuals
```

The cycle is deliberately pluralistic. Mutation remains useful, but it is one generation operator among several. A candidate may inherit a small CCC fragment, a conditional Link, a method step, a qualification rule, or an entire method. Multiple donors may contribute different components.

Growth is not synonymous with asset accumulation. A useful change may simplify a method, remove an unreliable relationship, narrow an applicability boundary, merge redundant assets, or improve a rejection rule. Negative results can become valuable evidence without becoming executable methods.

## 5. The interface between the closures

The functional cycle supplies evidence; the growth cycle supplies qualified changes. Their coupling should be explicit rather than an undocumented side effect of execution.

| Functional-to-growth interface | Growth-to-functional interface |
|---|---|
| Task context and perspective | Qualified method or structure version |
| Execution trace and observed outcome | Applicability and exclusion conditions |
| Residual and uncertainty | Localization and selection updates |
| Resource cost and constraint violations | Provenance and qualification evidence |
| Successful reusable fragments | Rollback reference and monitoring requirements |

A functional failure need not immediately trigger learning. Repeated residuals, high-value opportunities, or low-cost probes may justify a growth operation. Conversely, a successful task may expose a reusable method fragment even in the absence of failure.

The system should preserve the distinction between an observed event, an inferred explanation, a candidate method, and a qualified asset. Conflating these categories would turn feedback into a source of structural contamination.

## 6. A conceptual computational formulation

Let $I_t$ denote the versioned intelligence assets available at iteration $t$, $G_t$ the current generation and learning mechanisms, and $K_t$ the applicable constraints and resource budgets.

For a task $x_t$, a functional operation produces:

$$ (y_t,E_t,R_t)=F(x_t,I_t;K_t). $$

Here $y_t$ is the result or explicit failure, $E_t$ is recorded experience, and $R_t$ is a set of residuals or opportunities. Residuals need not be scalar errors: they may include missing relations, unexpected outcomes, cost excess, uncertain applicability, or unresolved structural differences.

The growth mechanism proposes candidates:

$$ C_t=G_t(I_t,E_t,R_t;K_t). $$

Qualification separates accepted changes from rejected and deferred candidates:

$$ (A_t,J_t,D_t)=Q(C_t,V_t;K_t), $$

where $V_t$ denotes validation evidence, preferably including observations independent of candidate construction.

The next asset state is:

$$ I_{t+1}=\operatorname{Integrate}(I_t,A_t;K_t). $$

Integration may include versioned replacement, branching, deletion, or no change. Rejected and deferred candidates may be retained as evidence, but must not silently acquire execution privileges.

These expressions define conceptual interfaces, not a convergence theorem or a complete implementation specification.

## 7. NCII as a bridge between use and growth

NCII adds an important perspective to the coupled closures. Intelligence need not be inherited only as a complete method or through strict deductive membership. Partial, conditional, multi-source, and weak-evidence inheritance can supply candidates for subsequent qualification.

Consider a method that succeeds under one operating condition. Its entire execution path may not transfer to another condition. Nevertheless, its observation strategy, stopping rule, constraint check, or local transformation may be valuable to a new method.

The functional closure discovers these fragments through use. The growth closure identifies potential donors, localizes transferable components, and tests their suitability in a recipient context.

Weak evidence is valuable because it expands the candidate space. It does not establish validity. The distinction between **inheritance eligibility** and **execution qualification** is therefore fundamental.

A qualified inherited fragment can become a donor in a later cycle. This creates a potential mechanism of intelligence proliferation without requiring unrestricted duplication of entire methods.

## 8. Growing Intelligence Cantilever

Earlier Calling Graph gap-bridging discussions emphasized mutation as a possible way to extend an incomplete path. The later NCII and method-learning perspectives suggest a broader construction process.

A gap may be approached through several partially supported extensions. Each extension can inherit fragments from different donors. Low-cost exclusion and controlled experiments can remove unsuitable candidates. A qualified extension becomes a new support from which the next gap can be explored.

The cantilever metaphor is useful because it distinguishes speculative reach from established support. A long chain of weakly supported inferences is not equivalent to a sequence of independently qualified extensions.

The growth closure should therefore preserve local evidence, dependency relationships, and the possibility of retracting downstream assets when an upstream support is invalidated.

See [EFI-007](EFI-007-Growing-Intelligence-Cantilever.md) for the planned dedicated treatment.

## 9. Pipeline composition and recursive method learning

FIUs and method-learning pipelines offer a way to organize growth operations into reusable units. A pipeline may contain localization, donor selection, candidate generation, probing, qualification, and integration units. Each unit can have its own method assets, evidence, and residuals.

This organization enables two distinct levels of learning:

- Object-level learning improves a method that solves a task.
- Meta-level learning improves a method that generates, selects, or qualifies task-solving methods.

For example, a system may first learn a better search method. Later, it may learn that a particular donor-selection strategy produces better search methods under a fixed experimental budget. The latter is a change to the learning mechanism rather than merely another task method.

A recursive extension can be written conceptually as:

$$ G_{t+1}=\operatorname{GovernedLearn}(G_t,I_t,E_t,R_t;K_t). $$

The proposed change to $G_t$ must be evaluated separately from the candidates generated by it. A generator should not be allowed to establish its own superiority merely by changing its scoring rules. Protected evaluation criteria, held-out tasks, and versioned rollback are important safeguards.

## 10. Bottom-up example: adaptive search under changing conditions

Consider a simulated one-dimensional localization task. A system must find a target within a bounded interval using noisy observations and a limited number of probes.

The initial method uses uniform sampling followed by local refinement. It performs adequately under low noise but wastes probes when the observation function is irregular.

| Step | Functional closure | Growth closure |
|---|---|---|
| 1 | Execute the initial search method | Record probe count, error, and noise conditions |
| 2 | Detect repeated budget overruns | Localize residual to refinement and stopping rules |
| 3 | Continue using a safe baseline | Retrieve donor fragments from robust sampling and adaptive stopping methods |
| 4 | Execute candidate methods in simulation | Compare candidates under matched budgets and independent seeds |
| 5 | Use a qualified candidate where applicable | Integrate its version, evidence, and applicability conditions |
| 6 | Observe performance on new conditions | Test whether the donor-selection procedure itself can be improved |

A candidate may combine coarse localization with repeated measurements near uncertain boundaries and an adaptive stopping rule. This is an illustrative possibility, not an experimental result.

If no candidate improves the relevant trade-off, the baseline remains active. The failed experiments still provide information about the limits of inheritance and composition.

## 11. Dual encoding and Event language

A Word-Encoding LLM may interpret experience, propose explanations, and generate candidate methods. A CCC-Encoding model or structural engine may organize CCCs, Links, SOS, Events, and method assets for localization, comparison, and reuse.

Event language provides a possible bridge between them. A natural-language report such as “the method failed after the observation noise increased” can be translated into a structured event containing context, method version, observation change, outcome, and uncertainty. The structural record can later be rendered into language for explanation or candidate generation.

The two closures offer a practical test of this architecture: functional experience supplies material for structural learning, while qualified structural assets improve subsequent functional operations.

An initial MVP can use a frozen LLM and external structured storage. A learned CCC encoder and bidirectional distillation can be introduced only after the value of explicit structural assets has been assessed. No separate large model is required to test the first coupling hypothesis.

See [EXT-001](../extensions/EXT-001-Post-Transformer-Dual-Encoding-and-Recursive-Intelligence-Evolution.md) and [SPEC-004](../specs/SPEC-004-Dual-Encoding-and-Event-Translation-Interfaces.md).

## 12. The irrigation analogy: closing a cycle, opening possibilities

Natural irrigation illustrates the value of an abundant upstream supply. Engineered irrigation adds reservoirs, channels, measurement, scheduling, and controlled distribution. A further stage learns from operating experience to improve the irrigation infrastructure itself.

The functional closure resembles the operation of an irrigation system to support agricultural production. The growth closure resembles the process of learning from shortages, failures, and successful designs to improve that infrastructure.

The analogy highlights a potential change in the source of productivity: not only more upstream resources, but better collection, organization, reuse, and production mechanisms.

Existing LLMs already incorporate substantial engineering, feedback, tools, and sometimes external memory; they are not literally passive natural systems. Nor does the analogy establish that dual encoding will produce superior performance. That comparison remains an empirical question.

## 13. Qualification and governance are enabling infrastructure

Open candidate generation and controlled integration should be treated as complementary principles.

A practical architecture should include:

- Explicit resource budgets and termination conditions for growth operations.
- Provenance for inherited components and generated methods.
- Independent or protected validation criteria, including out-of-distribution tests where relevant.
- Versioned assets, dependency tracking, and reversible integration.
- Isolation of experimental methods from consequential execution until qualified.
- Human authorization for changes to protected objectives, permissions, and safety constraints.

Qualification is not a permanent guarantee. Evidence can become stale as contexts change. Monitoring and requalification should therefore remain part of both closures.

The objective is not maximal autonomous modification. It is useful, accountable growth under appropriate constraints.

## 14. Comparative validation roadmap

The following groups are proposed for a small controlled experiment, consistent with EFI's broader proliferation comparison.

| Group | Growth capability |
|---|---|
| G0 | Mutation-only candidate generation |
| G1 | Whole-method imitation or transfer |
| G2 | NCII-style partial and conditional inheritance |
| G3 | NCII, generative seeds, and pipeline composition |
| G4 | G3 plus recursive learning of generation mechanisms and residual feedback |

A fixed-method functional baseline should also be included to estimate the value of growth itself. All groups should use matched initial assets, task distributions, observation access, and resource budgets. Where a group incurs additional learning cost, that cost must be counted. Ablations should isolate individual mechanisms rather than attributing all differences to the complete architecture.

Measure task success, error, probe cost, time to qualification, transfer to unseen contexts, invalid inheritance rate, rollback frequency, and net improvement across multiple rounds. For G4, assess whether the learned generator improves future learning on held-out tasks relative to a fixed generator with the same asset access.

Potential disconfirming results include no improvement over simpler retrieval, excessive qualification costs, systematic transfer errors, or deteriorating performance across generations. Such results should guide architectural revision rather than be hidden by asset-count metrics.

## 15. Claims and evidence boundaries

| Claim | Status in EFI v0.1.0 |
|---|---|
| EFI-C03: SI has broad lifecycle coverage | Preliminary historical assessment; repository-level audit remains open |
| EFI-C04: Functional and growth closures can be coupled | Architectural proposition |
| EFI-C05: Fine-grained inheritance and composition can expand useful generation space | Testable hypothesis |
| EFI-C06: Recursive method learning can improve learning mechanisms | Testable hypothesis |
| EFI-C07: Bounded intelligence evolution may remain open-ended | Conceptual and theoretical research proposition |

The existence of a cycle is not evidence of cumulative improvement. A finite system with fixed state space may repeat states indefinitely without producing meaningful novelty. Open-endedness requires careful specification of the environment, resources, representational changes, and time horizon.

The historical coverage of SI is likewise not a proof that all necessary intelligence structures have been discovered. New primitives, alternative architectures, and counterexamples remain welcome.

## 16. Open residuals and Relay invitations

Several questions are especially suitable for independent research:

1. What is the smallest experience record that supports reliable later method learning?
2. When does fine-grained inheritance outperform whole-method transfer after qualification cost is included?
3. How can a system distinguish productive structural novelty from redundant proliferation?
4. Which components of a growth mechanism can be safely learned, and which should remain protected?
5. Can learned structural encodings improve the coupling of the two closures beyond text memory or conventional retrieval?
6. How should evidence and dependency invalidation propagate across generations of inherited methods?
7. Under what conditions does recursive learning improve future learning rather than merely overfit its evaluation environment?

Researchers need not adopt the entire SI framework to participate. A small counterexample, a better qualification mechanism, a simpler representation, or a carefully controlled experiment can become a valuable seed for another research effort.

## 17. Research inheritance and navigation

This paper draws conceptually on earlier SI work concerning differential trees and CCC, MET, DGML-IFL, IBMT, GRMI, MES-SI, RDI, CICWE, FIU, and NCII. Their roles are summarized here as research inheritance, not as independently audited implementation evidence. Formal repository versions and DOI references should be verified before release.

Related EFI texts (planned repository links):

- [EFI-003 — Historical Structural Coverage of SI](EFI-003-Historical-Structural-Coverage-of-SI.md)
- [EFI-005 — NCII and Intelligence Seed Proliferation](EFI-005-NCII-and-Intelligence-Seed-Proliferation.md)
- [EFI-008 — Pipeline and Recursive Method Learning](EFI-008-Pipeline-and-Recursive-Method-Learning.md)
- [EFI-009 — Learning the Mechanisms of Intelligence Evolution](EFI-009-Learning-the-Mechanisms-of-Intelligence-Evolution.md)
- [SPEC-003 — Recursive Method Evolution and Qualification](../specs/SPEC-003-Recursive-Method-Evolution-and-Qualification.md)
- [SPEC-005 — Controlled Growth and Evolutionary Governance](../specs/SPEC-005-Controlled-Growth-and-Evolutionary-Governance.md)
- [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

## 18. Closing reflection

The functional closure allows intelligence to act with what it has inherited and learned. The growth closure allows it to investigate what it does not yet know how to do. Their coupling may turn each qualified experience into a resource for subsequent intelligence growth.

The deeper possibility is that the methods of growing intelligence can themselves become objects of learning. This is not a promise of inevitable progress. It is an invitation to investigate a new level of evolutionary organization.

> Closure of the growth mechanism does not imply closure of the evolutionary space.

A mature local closure may provide continuity, evidence, and support for exploration beyond its current boundaries. What becomes closed is the operational path through which intelligence can learn and return to practice — not the set of structures, methods, or possibilities that future intelligence may discover.

**Use intelligence to solve problems. Use the experience of solving problems to grow intelligence. Use growing intelligence to learn how to grow better.**

That is the research horizon of the coupled closures in EFI.
