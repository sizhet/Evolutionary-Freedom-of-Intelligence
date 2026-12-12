# EFI-013 — From Implicit Intelligence to Active Structural Learning

## Toward Dual-Encoding Intelligence and Recursively Evolving Method-Learning Architectures

**Series:** Evolutionary Freedom of Intelligence (EFI)  
**Version:** v0.1.0  
**Date:** 2026-12-12  
**Status:** Research perspective, architectural proposal, and open relay; not an experimentally validated system.

![Proposed post-Transformer dual-encoding architecture](../figures/Fig-013-Post-Transformer-Dual-Encoding-Architecture.png)

*Figure 13. A proposed organization of word-mediated intelligence, structural intelligence, event translation, and qualified growth. The architecture is a research hypothesis, not a prediction of a particular commercial model.*

## Abstract

Large language models demonstrate remarkable capabilities acquired through learning over language and other encoded experience. Structural Intelligence (SI) has repeatedly explored whether some of these capabilities can be interpreted as implicit structural organization, implicit method intelligence, and implicit inheritance and composition. Such interpretations are useful, but retrospective explanation alone is insufficient as an engineering program. This paper proposes a transition toward active structural learning: discovering candidate CCCs, Links, SOS structures, perspectives, events, and methods from practice; organizing them as persistent and inspectable intelligence assets; and learning how to improve their encoding, retrieval, inheritance, composition, and qualification. A proposed Word-Encoding LLM and CCC-Encoding intelligence system communicate through bidirectional Event language interfaces. The initial implementation need not train a new foundation model. It can begin with a fixed LLM and an external structural engine, progress toward learned structural encoding, and eventually investigate recursive method learning. The central hypothesis is that active structural organization may improve the yield, resilience, and cumulative growth of intelligence under comparable resource budgets. The paper distinguishes architectural possibilities from empirical claims and invites independent implementations and counterexamples.

**Keywords:** active structural learning, CCC-Encoding, Word-Encoding, Event language, NCII, FIU, method learning, intelligence proliferation, evolutionary freedom.

## 1. Motivation: Beyond Retrospective Explanation

The EFI discussion began with a historical observation: SI has accumulated a broad repertoire of structures for expressing, organizing, locating, computing, inheriting, and growing intelligence. NCII adds an especially important route by which fragments of existing intelligence can participate in constructing new intelligence. This coverage is a preliminary architectural judgment, not a completeness theorem.

Across the preceding SI research, LLM behavior has repeatedly suggested possible implicit counterparts of explicit SI mechanisms. The ability to generate alternative procedures, recognize analogies, transfer patterns, and compose explanations motivates the hypothesis of implicit method intelligence. Yet an observed capability does not establish the internal mechanism that produced it.

The next research question is therefore constructive rather than merely interpretive:

> Can a language model participate in discovering, organizing, and improving the structural mechanisms through which its own useful intelligence is accumulated and grown?

This question changes the emphasis from explaining existing intelligence to engineering additional routes for intelligence production. It is not necessary to settle the internal interpretation of every Transformer representation before beginning this work.

## 2. Implicit Intelligence and Its Engineering Boundaries

Implicit intelligence refers here to capabilities accessible through a learned model without a separately identified, persistent, and qualified structural asset corresponding to each capability. It does not imply that model internals lack structure. Nor does it imply that explicit assets are always superior.

A model may produce a useful method in one context but fail to retrieve it consistently in another. A successful response may contain a transferable fragment whose applicability conditions remain unstated. A failure may reveal a useful residual without automatically creating a durable learning asset.

These observations motivate several engineering questions:

- Can useful fragments be identified and assigned stable identities?
- Can their provenance, applicability, and failure conditions be retained?
- Can alternative expressions be aligned without collapsing meaningful differences?
- Can an inherited fragment be qualified in a new context?
- Can the procedure that performs these operations itself be improved?

Existing retrieval, tool use, fine-tuning, reinforcement learning, and agent memory already address portions of this problem. EFI proposes a particular structural integration, not a claim that current LLMs are entirely passive or that these research questions are unprecedented.

## 3. Active Structural Learning

Active structural learning is the proposed process of turning observed experience into candidate structural assets, testing their usefulness, and improving the mechanisms that perform this conversion.

It encompasses several distinguishable learning targets:

| Target | Candidate learning operation | Qualification question |
|---|---|---|
| CCC | Discover a useful attribute or contextual comparison | Does it distinguish relevant outcomes? |
| Link | Discover a typed relationship | Does the relationship hold under its stated conditions? |
| SOS | Organize related structures and roles | Does the organization preserve meaningful distinctions? |
| Perspective | Discover an alternative representation | Does it improve localization or computation at acceptable cost? |
| Event | Identify an observation, intervention, or transition | Are context, ordering, and provenance preserved? |
| Method | Extract or construct a reusable procedure | Does it transfer to held-out tasks? |
| Learning mechanism | Improve the procedure for discovering the above | Does it improve future learning under a fixed budget? |

CCC and SOS retain their meanings in the preceding SI research. This paper does not replace their canonical definitions with a new universal schema.

Active learning is not synonymous with automatic acceptance. Discovery, proposal, qualification, and promotion are distinct operations. A plausible structural description may remain a candidate indefinitely or be rejected.

## 4. A Possible Post-Transformer Direction

The term *post-Transformer* is used as a research horizon, not a forecast that attention-based models will disappear. A new architectural layer may emerge above, alongside, or within a Transformer-based system. The useful distinction is between the existing learned language capability and additional mechanisms that actively organize and grow reusable structural intelligence.

Three implementation possibilities deserve comparison:

1. A fixed language model coupled to an external structural engine.
2. A language model coupled to a learned structural encoder and decoder.
3. A more tightly integrated model or model family with joint language and structural learning objectives.

The first is the recommended MVP. The second and third should be justified by measured limitations of the preceding stage, rather than by an assumption that a new neural architecture is necessary.

The proposed transition is analogous to the SI research trajectory: from expression and localization, through structural computation and method learning, toward learning the mechanisms of intelligence growth.

## 5. Word-Encoding and CCC-Encoding Intelligence

The proposed dual-encoding organization assigns complementary roles to two intelligence channels.

| Dimension | Word-Encoding LLM | CCC-Encoding intelligence |
|---|---|---|
| Primary expression | Language and token-mediated representations | Contextual structural assets and their encodings |
| Principal strengths to investigate | Broad semantic interpretation, generation, analogy | Inspectable localization, comparison, composition, and qualification |
| Persistence | Model parameters and associated memory | Versioned assets, links, methods, evidence, and lineage |
| Learning signal | Language and task-related objectives | Structural fidelity, retrieval utility, transfer, and qualified outcomes |
| Typical contribution | Propose or interpret a candidate | Organize, compare, test, retrieve, and preserve candidates |

These are functional roles rather than mutually exclusive capabilities. Language models can already perform structural reasoning, and structural systems can incorporate learned representations.

The expression **CCC-Encoding LLM** names a possible future learned component. It is not a requirement that the initial structural system be a language model in the conventional sense. A hybrid of databases, metric encoders, graph operations, SI-SQL, and learned modules may be more appropriate for an early implementation.

A metric encoding is also not the asset itself. Original evidence and contextual distinctions must remain accessible when encoding introduces folding, distortion, or information loss.

## 6. Event Language as a Bidirectional Interface

Event language provides a proposed bridge between word-mediated observations and structural computation. It should preserve what happened, under which conditions, according to which evidence, and with what observed result.

Consider the statement:

> Method M succeeds under context A but fails under context B. The failure appears associated with constraint C.

A candidate event representation might contain:

```yaml
event_id: example-001
subject: method-M
observations:
  - context: A
    outcome: success
  - context: B
    outcome: failure
candidate_residual: context-dependent-failure
candidate_link:
  relation: possibly-associated-with
  target: constraint-C
status: candidate
provenance: illustrative-example
```

This is a schematic interface, not a canonical CCC or Event specification. The candidate association is not a causal conclusion.

Word-to-structure translation extracts candidate identities, context, relationships, and uncertainty. Structure-to-word translation produces a readable account, explanation, or proposed action grounded in the assets. Both directions must retain access to source evidence and identify information that cannot be faithfully translated.

Round-trip evaluation should test semantic preservation, not merely textual similarity. A fluent reconstruction that silently removes a constraint is a failure.

See [EXT-002](../extensions/EXT-002-Event-Language-and-Bidirectional-Intelligence-Translation.md) and [SPEC-004](../specs/SPEC-004-Dual-Encoding-and-Event-Translation-Interfaces.md).

## 7. From Practice to Persistent Intelligence Assets

A proposed active learning cycle is:

1. Observe a task, execution trace, intervention, or failure.
2. Translate relevant experience into candidate events and structural descriptions.
3. Localize differences against existing CCCs, Links, SOS structures, and methods.
4. Identify residuals, missing distinctions, and possible donors.
5. Generate or inherit candidate assets.
6. Conduct low-cost probes and independent qualification.
7. Promote, retain as conditional, reject, or defer each candidate.
8. Record lineage and return qualified assets to future task and learning pipelines.

The cycle couples the functional and growth closures introduced in [EFI-004](EFI-004-Intelligence-Functional-and-Growth-Closures.md). A task outcome becomes a potential input to growth; qualified growth becomes a potential input to future tasks.

Not every observation deserves a persistent asset. Deduplication, context-sensitive retention, resource budgets, and reversible updates are necessary to avoid an ever-growing collection of low-value fragments.

## 8. NCII, Intelligence Seeds, and FIU Composition

NCII expands the candidate generation space beyond local mutation. A useful fragment of a donor method may be inherited even when the complete donor method is unsuitable. Partial, conditional, and multi-source inheritance allow the system to explore new compositions without treating weak evidence as proof.

A candidate intelligence seed should retain donor identity, inherited fragment, target context, adaptation requirements, evidence, and qualification status. The seed may participate in a FIU pipeline together with other seeds and existing methods.

FIUs provide a proposed organization for executable intelligence flows, including branching, recursive composition, intermediate results, and mother-child generation relationships. The task-solving FIU and the FIU that generates or improves task-solving FIUs are distinct learning objects.

The combined research hypothesis is that active structural learning makes more useful donors available, NCII makes more selective inheritance possible, and FIU composition converts selected possibilities into testable procedures. Qualification governs whether the result becomes a durable asset.

## 9. Learning the Structural Language Itself

An especially important transition occurs when the system is not limited to filling a fixed structural vocabulary. It may propose new CCC distinctions, link types, perspectives, or event schemas when existing expressions fail to preserve relevant information.

For example, repeated failures in a search procedure may reveal that distance alone is insufficient and that local observation density is a useful additional CCC. The proposed distinction should be evaluated for predictive value, transfer, encoding cost, and redundancy before promotion.

This is an extension of Language Scaling: not simply more words or more tokens, but potentially richer qualified means of expressing and organizing intelligence. It connects the present paper to LMSI, MSCWEA, and CICWE.

Schema evolution must be versioned. Old assets must remain interpretable; mappings between versions must preserve uncertainty and record loss. Candidate vocabulary must not silently redefine the criteria by which it is evaluated.

See [EXT-003](../extensions/EXT-003-Active-Discovery-and-Evolution-of-Structural-Languages.md).

## 10. Recursive Method Learning and Evolutionary Mechanisms

Let I_t denote the qualified intelligence assets at round t, E_t the observed experience, R_t the localized residuals, and G_t the current growth mechanism. A conceptual recurrence is:

```text
Candidates_t = G_t(I_t, E_t, R_t)
Delta_t      = Qualify(Candidates_t, evidence, constraints, budget)
I_(t+1)      = ReversibleMerge(I_t, Delta_t)
G_candidate  = Learn(G_t, I_t, E_t, R_t, evaluation_history)
G_(t+1)      = IndependentlyQualifyOrRetain(G_candidate, G_t)
```

This is an architectural skeleton, not a convergence result. In particular, the last operation must be capable of retaining the old mechanism when a proposed change fails. Evaluation criteria and permissions must not be unilaterally weakened by the mechanism being evaluated.

The recursion may be applied at three levels: learning task methods, learning method-production procedures, and learning how to improve the procedures that learn method production. The objective is net competence growth, not recursion depth or asset count.

See [EFI-008](EFI-008-Pipeline-and-Recursive-Method-Learning.md) and [EFI-009](EFI-009-Learning-the-Mechanisms-of-Intelligence-Evolution.md).

## 11. The Irrigation Analogy

![From natural irrigation to recursively evolving intelligence engineering](../figures/Fig-017-From-Natural-Irrigation-to-Recursive-Intelligence-Engineering.png)

The originating EFI discussion compared current language-centered learning to a natural gravity-fed irrigation system that depends heavily on upstream water supply. A dual-encoding architecture resembles an engineered irrigation system that adds reservoirs, distribution channels, monitoring, and controlled allocation. A recursively learning system adds the capacity to improve the design and operation of its irrigation infrastructure.

| Irrigation function | Proposed intelligence counterpart |
|---|---|
| Rainfall and upstream flow | Language data and external experience |
| Reservoir | Persistent qualified CCC, Link, SOS, and method assets |
| Channels and gates | Calling Graphs, FIUs, localization, and controlled routing |
| Inter-basin transfer | Selective inheritance and cross-context transfer |
| Water monitoring | Evidence, residual measurement, and qualification |
| Engineering improvement | Active structural learning and recursive method learning |

The analogy does not imply that current LLMs lack engineering infrastructure. Nor does it establish that a dual-encoding system will produce more intelligence or withstand distribution shifts better. These are comparative hypotheses.

Its value is to distinguish scaling the supply of intelligence from scaling the capacity to collect, organize, reuse, and regenerate it.

## 12. Three-Stage MVP Roadmap

### Stage 1 — Fixed LLM plus external structural intelligence

Use a fixed base model, a small versioned structural store, typed event translation, retrieval, and independent task evaluation. Begin with manually defined CCCs and link types. Test whether useful experience can be captured and reused more reliably than with text memory alone.

**Exit criterion:** repeatable improvement on held-out tasks or a demonstrated efficiency advantage, with traceable evidence and acceptable translation error. If the advantage is absent, investigate the residual before expanding the architecture.

### Stage 2 — Learned CCC-Encoding and bidirectional translation

Train or adapt a structural encoder on qualified assets and task traces. Compare metric localization with exact structural retrieval. Preserve source records for drill-down. Evaluate learned schema proposals separately from learned encodings of an existing schema.

**Exit criterion:** measurable improvement over Stage 1 in retrieval utility, translation fidelity, transfer, or resource-adjusted competence, without unacceptable information loss.

### Stage 3 — Recursively growing dual-encoding intelligence

Introduce NCII, seed proliferation, FIU generation, residual feedback, and controlled learning of method-production mechanisms. Use sandboxed candidate mechanisms, versioned promotion, independent evaluation, and rollback.

**Exit criterion:** sustained net improvement across multiple learning rounds and unseen tasks compared with a fixed growth mechanism under matched cumulative budgets. A single successful self-modification is insufficient evidence.

## 13. Bottom-Up Example: Adaptive Search

Consider a bounded search problem with an evaluation budget. A baseline language model proposes a coarse-to-fine search procedure. In one task family, coarse sampling finds promising regions; in another, narrow peaks are repeatedly missed.

The structural learner records task context, sampling density, observed misses, and budget. It proposes a CCC describing local observation coverage and a conditional link between sparse coverage and missed candidates. The link remains provisional until tested.

A donor method from another search setting supplies a selective refinement fragment through NCII. A candidate FIU combines coarse exploration, uncertainty-triggered refinement, and a stopping rule. The system evaluates it on held-out functions, including counterexamples where refinement wastes evaluations.

If qualified, the method is stored with applicability conditions. Across subsequent rounds, the system may learn that certain low-cost probes predict whether refinement is useful. That probe-selection method becomes a candidate improvement to method production itself.

This example illustrates three different outcomes: a better search method, a better way to produce search methods, and a better way to learn method-production procedures. It is a hypothetical experiment, not a reported result.

## 14. Comparative Evaluation: B0–B4

| Group | Architecture |
|---|---|
| B0 | Word-Encoding LLM with fixed task interface |
| B1 | Same LLM with text memory or RAG |
| B2 | Same LLM with explicit CCC assets and fixed structural operations |
| B3 | B2 with learned CCC-Encoding and Event translation |
| B4 | Dual encoding with NCII, seed proliferation, and active method learning |

Use identical task families, initial evidence, base model, external access permissions, and independent evaluation. Match cumulative inference, training, retrieval, storage, and probing budgets where feasible; report any remaining differences. Include strong retrieval and agent-memory baselines rather than intentionally weak comparators.

Measure task success, evaluation cost, translation fidelity, useful donor reuse, transfer to unseen contexts, robustness under missing or noisy evidence, and net competence across rounds. Report uncertainty over repeated runs and distinguish training tasks from held-out evaluation.

Ablate event translation, structural retrieval, inheritance, and mechanism learning separately. Use shuffled or irrelevant donor controls to detect spurious benefits. Compare with C0–C3 in EFI-009 when investigating recursive mechanism learning.

A negative result is valuable: it may identify a structural overhead, encoding distortion, or qualification bottleneck that should become a new residual.

## 15. Testable Hypotheses and Failure Modes

| Hypothesis | Potential disconfirmation |
|---|---|
| H13-1: Explicit structural assets improve reusable intelligence retrieval. | Text memory matches or exceeds performance under equal budgets. |
| H13-2: Bidirectional translation preserves task-relevant distinctions. | Round-trip errors systematically erase constraints or introduce unsupported links. |
| H13-3: Learned CCC encoding improves localization. | Exact retrieval or fixed encoding remains superior after accounting for cost. |
| H13-4: Selective inheritance improves cross-context method production. | Donor contamination or qualification overhead eliminates net benefit. |
| H13-5: Learning growth mechanisms improves cumulative competence. | Gains disappear on held-out tasks, plateau, or reverse under matched budgets. |

Additional failure modes include schema fragmentation, false causal interpretation, self-confirming evaluation, redundant asset proliferation, catastrophic forgetting, and excessive dependence on a single donor or model. Each should be tracked as a distinct residual rather than hidden within a single aggregate score.

## 16. Controlled Growth and Governance

Active structural learning must distinguish the freedom to propose from the authority to execute or promote. Candidate assets may be explored broadly within resource and permission boundaries. Promotion requires evidence appropriate to the intended use.

The system should preserve provenance, versioned schemas, immutable evaluation records, independent qualification, access controls, explicit resource budgets, stopping conditions, and rollback. Sensitive or unauthorized experience must not be absorbed into persistent assets merely because it is available. High-impact actions require appropriate external authorization.

Recursive mechanisms should not be permitted to redefine their own success criteria, expand their own permissions, or disable oversight. Human and independent system governance remain compatible with the EFI conception of evolutionary freedom.

## 17. Research Context and Open Relay

This proposal intersects existing research on retrieval-augmented generation, program induction, learned representations, continual learning, and agent skill libraries. Useful starting points include *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks* (Lewis et al., 2020), *DreamCoder: growing generalizable, interpretable knowledge with wake-sleep Bayesian program learning* (Ellis et al.), and *Voyager: An Open-Ended Embodied Agent with Large Language Models* (Wang et al., 2023). These are related-work pointers, not evidence that the EFI architecture is novel or validated; bibliographic details and comparative coverage should be checked before release.

Within SI, the principal conceptual dependencies are LMSI, MSCWEA, CICWE, MET, DGML-IFL, GRMI, NCII, FIU, and RDI. Their formal release identifiers and interface versions require alignment before implementation.

A relay participant may implement only the Event translator, compare structural and text retrieval, test donor inheritance, propose an alternative encoder, or challenge the recursive learning hypothesis. Acceptance of the complete SI framework is not a prerequisite.

Related repository documents:

- [EFI-012 — LLM Scaling and Intelligence Proliferation](EFI-012-LLM-Scaling-and-Intelligence-Proliferation.md)
- [EXT-001 — Post-Transformer Dual-Encoding and Recursive Intelligence Evolution](../extensions/EXT-001-Post-Transformer-Dual-Encoding-and-Recursive-Intelligence-Evolution.md)
- [EX-005 — Three-Stage Dual-Encoding MVP](../examples/EX-005-Three-Stage-Dual-Encoding-MVP.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)
- [Relay Invitation](../RELAY-INVITATION.md)

## 18. Conclusion

The proposed transition from implicit intelligence to active structural learning is not a rejection of the achievements of language models. It is an attempt to inherit those achievements and build additional means of organizing, qualifying, and growing them.

A model may help discover a structure. A qualified structure may become an intelligence asset. An asset may become a donor. A donor fragment may become a generative seed. A seed may participate in a new method. A successful method-production process may itself become a learning object.

The research horizon is not simply a Word-Encoding LLM accompanied by a CCC-Encoding LLM. It is a system in which the mechanisms connecting language, structure, practice, inheritance, and method learning can themselves become objects of controlled evolution.

> The next major advance in artificial intelligence may come not only from increasing the rainfall of intelligence, but also from learning how to collect, organize, distribute, reuse, and regenerate it.

> The deeper evolutionary transition may occur when intelligence begins to learn how to build and improve its own irrigation infrastructure.

**From implicit intelligence to active structural learning; from active structural learning to recursively evolving intelligence engineering.**

---

*Release note: Figure paths and cross-document links refer to the planned EFI v0.1.0 repository. The proposed interfaces, examples, and experiments are conceptual and have not been executed. No DOI or empirical performance claim is assigned here.*
