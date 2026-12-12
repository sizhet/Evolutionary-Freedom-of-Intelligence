# EFI-006 — Beyond Mutation to Generative Intelligence Growth

## From Local Structural Variation to Multi-Source, Compositional, and Recursively Growing Intelligence

**Series:** Evolutionary Freedom of Intelligence (EFI)  
**Version:** v0.1.0  
**Date:** 2026-12-12  
**Status:** Research perspective, conceptual architecture, and proposed experimental program

![From mutation to intelligence proliferation](../figures/Fig-006-From-Mutation-to-Intelligence-Proliferation.png)

*Figure 6. Mutation remains a useful operator within a larger ecology of inheritance, generation, composition, qualification, and recursive learning. Conceptual illustration; not a measured performance comparison.*

## Abstract

Early Structural Intelligence (SI) investigations into Calling Graph gaps emphasized mutation as a possible mechanism for extending incomplete computational structures. This was a productive starting point, but it did not fully express the diversity of mechanisms through which intelligence might grow. Node CCC Intelligence Inheritance (NCII), Generative Method Seeds, Flow Intelligence Units (FIUs), residual intelligence, and recursive method learning suggest a broader research program: intelligence may grow through selective inheritance, cross-context transfer, recombination, active structural discovery, and the generation of new methods and method-learning mechanisms. Mutation is retained as one operator within this ecology rather than treated as its universal explanation. This paper proposes an operational taxonomy, a controlled growth loop, and a comparative experimental design for investigating whether these mechanisms improve qualified intelligence growth under comparable resource constraints. The central hypothesis is not that more candidates necessarily produce more intelligence, but that organized and qualified proliferation may enlarge the space of useful evolutionary possibilities.

**Keywords:** Structural Intelligence; NCII; mutation; intelligence seeds; proliferation; method learning; Calling Graph; residual intelligence; evolutionary freedom.

## 1. Historical motivation: revisiting Calling Graph gaps

An incomplete Calling Graph presents an engineering question: how can a missing computational step, connection, or method be discovered and constructed? An early answer was to modify existing structures and search for a variation capable of bridging the gap. This mutation-oriented view was reasonable when the available intelligence assets and their inheritance interfaces were relatively limited.

The subsequent SI research program changes the question. A missing link need not be repaired exclusively by modifying its immediate neighbors. A useful fragment may reside in another method, another perspective, another domain, or another generation of intelligence assets. Several fragments may jointly supply a bridge that no single donor provides.

The historical insight motivating EFI is therefore a change in the available mechanisms of growth, not a claim that all foundational structures have been discovered. The earlier mutation-oriented approach becomes a special case of a richer generative architecture.

## 2. What mutation does well

For this paper, local mutation means a bounded modification of an existing representation, relation, parameter, rule, or method. Examples include replacing a Calling Graph edge, changing a search threshold, inserting a step, or modifying a branch condition.

Mutation offers important advantages: it can be inexpensive, preserve much of a working structure, support controlled delta experiments, and permit relatively straightforward rollback. Local search can be especially effective when a qualified solution is already close to the required behavior.

Its limitation is conditional rather than absolute. A restricted neighborhood may omit useful structures; repeated local changes may be costly when the required solution lies far from the starting representation. Mutation can also be defined broadly enough to include major structural changes. Accordingly, the distinction in this paper is operational: we compare explicitly specified local variation operators with additional donor-based and generative operators, not mutually exclusive philosophical categories.

## 3. From variation to an ecology of growth operators

| Operator family | Principal operation | Typical qualification question |
|---|---|---|
| Local mutation | Modify an existing asset | Does the delta improve behavior without unacceptable regression? |
| Selective inheritance | Import a qualified or candidate fragment | Which donor properties remain applicable? |
| Cross-context transfer | Adapt a method to another recipient context | Are the required assumptions preserved? |
| Recombination | Join fragments from multiple donors | Are interfaces and constraints compatible? |
| Generative synthesis | Construct a candidate from seeds, constraints, and residuals | Does the candidate actually resolve the target gap? |
| Active discovery | Identify a new CCC, Link, SOS, or perspective | Is the discovered structure useful and reproducible? |
| Recursive method learning | Improve the operators that generate or qualify methods | Does the change improve future learning on held-out tasks? |

These families overlap. A transfer may involve mutation; a recombination may require synthesis; an active discovery may generate a new seed. The taxonomy is a proposed experimental decomposition rather than a canonical partition of intelligence.

## 4. NCII: making inherited intelligence generative

NCII expands the donor-recipient relationship beyond strict logical implication and whole-method copying. Analogy, partial correspondence, shared constraints, and structural similarity may supply weak evidence for a candidate inheritance.

A recipient may inherit only a CCC fragment, a relation, an ordering principle, a constraint, or a submethod. Conditional inheritance preserves the conditions under which a fragment is expected to work. Multi-source inheritance permits complementary fragments to be assembled while preserving their distinct provenance.

Weak evidence licenses investigation, not automatic acceptance. A donor's qualification in its original context does not establish qualification in the recipient context. Transfer must be evaluated against recipient constraints, relevant counterexamples, and execution evidence.

See [EFI-005](EFI-005-NCII-and-Intelligence-Seed-Proliferation.md) for the inheritance and seed interface perspective.

## 5. Generative Method Seeds

An intelligence seed is a reusable, context-bearing fragment or proposal capable of participating in candidate generation. It may be derived from an existing asset, a failed execution, an analogy, a residual pattern, or an actively discovered structure.

A seed should carry, where available, its source, semantic role, applicability conditions, unresolved assumptions, interface requirements, evidence references, and generation lineage. A seed is not necessarily an executable method and is not automatically a qualified asset.

The proposed lifecycle is:

`Donor / Observation / Residual → Seed → Candidate Composition → Probe → Qualification → Integration → New Donor`

This lifecycle makes a distinction between candidate proliferation and qualified growth. A system that generates thousands of redundant or invalid seeds may have increased its inventory while decreasing its practical effectiveness.

## 6. FIU and pipeline composition

Flow Intelligence Units provide a proposed organizational substrate for stepwise and recursive method composition. A parent FIU may coordinate child FIUs, including candidate generation, execution, observation, and qualification. A child may itself be a composite flow.

The same pipeline can be viewed at two levels: as a method for solving a task and as a method for generating, selecting, or improving task-solving methods. Reusable intermediate results and versioned interfaces can reduce repeated computation. Generational lineages can preserve the relationship between inherited fragments, adapted methods, and later descendants.

Composition requires explicit compatibility checks. Two individually useful units may interact badly through shared state, incompatible assumptions, or resource contention. A pipeline must therefore be evaluated as a whole as well as at the level of its constituent units.

## 7. Residual-directed growth and the intelligence cantilever

A residual is not merely an error magnitude. It may indicate a missing relation, an inadequate perspective, a failed assumption, a missing computational step, or an unresolved applicability condition. Residual localization directs the search for useful growth operators.

The Growing Intelligence Cantilever metaphor describes incremental extension from available qualified supports. NCII may identify additional supports beyond the immediate neighborhood; seeds may propose new spans; controlled experiments may determine whether those spans can bear the required computational load.

The metaphor must not imply that a chain of individually plausible fragments is globally sound. End-to-end qualification, dependency tracking, and the possibility of withdrawing unsupported extensions remain essential. See [EFI-007](EFI-007-Growing-Intelligence-Cantilever.md).

## 8. A conceptual computational model

Let A_t denote the qualified asset registry, R_t the localized residuals, E_t the available evidence, and O_t the permitted growth operators at iteration t. Let B_t be the resource budget.

```text
S_t = DiscoverSeeds(A_t, R_t, E_t, B_t)
C_t = Generate(O_t, A_t, S_t, R_t, B_t)
Q_t = Qualify(C_t, E_t, constraints, validation_budget)
A_(t+1) = VersionedIntegrate(A_t, Q_t)
O_(t+1) = QualifyOperatorUpdates(Learn(O_t, generation_traces, outcomes))
```

The final line is optional and represents a higher-level research objective. Operator updates must pass independent evaluation before deployment. Versioned integration may add, replace, retire, or quarantine assets; growth need not mean monotonically increasing registry size.

This is a conceptual interface, not a convergence theorem. No assumption is made that the residual vanishes, that useful candidates always exist, or that recursive learning necessarily improves performance.

## 9. Controlled proliferation

A larger generation space is valuable only when search, evaluation, and integration remain tractable. Candidate explosion, correlated donor errors, incompatible interfaces, and feedback contamination may outweigh the benefits of additional operators.

A practical growth controller should:

- Allocate explicit generation, execution, and validation budgets.
- Deduplicate candidates while preserving meaningful alternative perspectives.
- Apply inexpensive exclusion tests before expensive probes.
- Record provenance and avoid treating correlated evidence as independent confirmation.
- Separate candidate assets from qualified operational assets.
- Use scoped, reversible integration and regression tests.
- Retain useful negative results and failed applicability conditions.
- Stop, defer, or request external evidence when qualification is insufficient.

These controls express a central EFI principle: openness of generation does not imply unconditional acceptance of generated intelligence.

## 10. Bottom-Up example: bridging an adaptive search gap

Consider a bounded search method that performs well on smooth objective functions but repeatedly misses narrow feasible regions. The residual is localized to its coarse sampling and termination behavior.

A local mutation operator may reduce the sampling interval or increase the iteration limit. A donor-based operator may inherit a variable-resolution subdivision rule from a different search method. Another donor may contribute a feasibility rejection test. A generative composition may combine coarse localization, adaptive refinement, and early exclusion in a new FIU pipeline.

The candidate is evaluated on known synthetic functions, including narrow regions, noisy observations, discontinuities, and cases where refinement offers no advantage. Evaluation measures success, objective evaluations, runtime, false exclusion, and regression on the original task family.

A successful pipeline could become a new donor. Its generation trace might also reveal a reusable strategy for selecting complementary search fragments. That strategy is a candidate method-learning asset, requiring separate validation on new task families.

This example is illustrative. No experimental outcomes are asserted.

## 11. Comparative experiment: G0–G4

| Group | Available growth mechanisms |
|---|---|
| G0 | Bounded local mutation only |
| G1 | G0 plus whole-method imitation and transfer |
| G2 | G1 plus NCII partial and conditional inheritance |
| G3 | G2 plus generative seeds and pipeline composition |
| G4 | G3 plus residual-guided recursive method learning |

Use identical initial assets, task distributions, base models where applicable, external information access, and total resource budgets. Match validation rigor and account for operator-learning overhead. Freeze held-out evaluation tasks before development and use multiple randomized runs.

The nested groups test incremental contributions, but do not by themselves identify every interaction. Additional ablations should remove individual operators from G3 and G4. A strong non-SI baseline using retrieval, program synthesis, or evolutionary search should also be included where feasible.

Measure:

- Qualified gap-resolution rate and cost per successful repair.
- Held-out task performance and regression on previously solved tasks.
- Diversity of behaviorally distinct qualified methods, not raw candidate counts.
- Donor reuse and cross-context transfer success.
- Invalid integration and contamination rates.
- Multi-round net competence after accounting for maintenance and learning cost.

The central hypothesis is supported only if the richer operator ecology yields useful, reproducible gains under comparable constraints. Null results, negative results, and cases where G0 is preferable are important research outcomes.

## 12. From implicit LLM intelligence to active growth

A Word-Encoding LLM may already exhibit implicit analogical transfer, recombination, and method generation. The EFI hypothesis is that some of these capabilities can be made more persistent, inspectable, and reusable through active structural learning.

A proposed Word-Encoding plus CCC-Encoding architecture would translate practice traces into candidate CCC, Link, SOS, Event, and Method assets, organize them, and make them available for later inheritance and composition. Qualified structural assets could in turn inform language-mediated reasoning and generation.

This does not require abandoning the Transformer, and CCC-Encoding need not initially be implemented as a separate neural language model. An external structured engine is a legitimate first MVP. Whether a learned CCC encoder adds value beyond retrieval, structured memory, or tool-assisted reasoning is an open comparative question.

See [EXT-001](../extensions/EXT-001-Post-Transformer-Dual-Encoding-and-Recursive-Intelligence-Evolution.md).

## 13. The irrigation analogy

A natural-flow irrigation system relies heavily on the availability and distribution of upstream water. An engineered irrigation system adds reservoirs, channels, pumps, measurement, and allocation mechanisms. A recursively improving irrigation system would additionally learn how to redesign its infrastructure from operational experience.

In the intelligence analogy, language data and external observations supply resources; CCC and method registries preserve assets; NCII transfers fragments; FIUs organize flows; residuals expose shortages; and qualification controls whether new infrastructure is useful.

Mutation resembles modifying an existing channel or gate. Generative intelligence growth also permits new reservoirs, alternative routes, connections between previously separate networks, and improved methods for designing those systems.

The analogy is not a literal account of current LLM training, which already includes substantial engineering, nor evidence that dual encoding guarantees superior productivity or resilience. Its purpose is to distinguish scaling resource supply from scaling the capacity to organize, reuse, and regenerate resources.

## 14. Learning the mechanisms of growth

The deeper transition occurs when the growth operators themselves become objects of learning. A system may discover not only a useful search method but also a better way to select donor fragments, design probes, allocate validation resources, or identify productive residuals.

Such meta-level changes require a separate qualification boundary. An operator that improves its own internal score without improving independent task performance is not evidence of better learning. Changes to evaluation criteria must not silently redefine success.

Recursive method learning is therefore an architectural possibility with empirical obligations, not a guarantee of unlimited self-improvement. Resource limits, environmental constraints, safety requirements, and human governance remain relevant at every level.

## 15. Relationship to evolutionary freedom

Evolutionary freedom in EFI concerns the capacity of a collective intelligence system to discover, create, qualify, and inherit new possibilities beyond its current methods. It does not mean freedom from physical constraints, computational limits, or accountability.

Mutation can expand possibilities. Selective inheritance and composition may expand them differently. Learning the mechanisms of generation may change the future space of reachable methods. The research question is how these mechanisms interact and under what conditions their interaction creates sustainable growth.

This is a bounded but potentially open-ended research horizon, not a claim of metaphysical free will, consciousness, or physically infinite intelligence.

## 16. Claims, evidence boundaries, and failure conditions

| Claim | Status | What would challenge it? |
|---|---|---|
| Mutation can be organized within a broader operator ecology | Conceptual architecture | An alternative taxonomy that better predicts or controls growth |
| Fine-grained inheritance can improve effective generation | EFI-C05; testable hypothesis | No gain over whole-method transfer or mutation under matched budgets |
| Recursive learning can improve growth operators | EFI-C06; testable hypothesis | Persistent failure to generalize beyond operator-training tasks |
| Broader growth mechanisms may support evolutionary freedom | EFI-C07; theoretical perspective | Demonstrated limitations within a precisely specified model of reachability |
| Active structural learning may complement LLM scaling | EFI-C08/C09; open hypotheses | No reproducible benefit beyond strong memory, retrieval, and synthesis baselines |

The historical account is a synthesis of the EFI research discussions, not an independent audit of the entire SI repository series. Proposed interfaces and experiments require implementation and validation. Formal bibliographic identifiers and version-specific cross-repository references should be checked before release.

## 17. Open residuals and relay opportunities

The next research steps include determining when local mutation is sufficient, developing donor compatibility metrics, measuring the marginal value of partial inheritance, controlling combinatorial proliferation, and testing whether generation traces support transferable learning operators.

Researchers need not adopt the entire SI framework. A contribution may implement one operator, supply a counterexample, compare against an evolutionary algorithm, improve qualification, or identify a simpler architecture that achieves the same result. Relevant neighboring fields include evolutionary computation, genetic programming, program synthesis, transfer learning, continual learning, and open-ended evolution. A systematic comparison remains future work; this paper does not claim priority over those fields.

## 18. Conclusion

The historical transition from mutation-centered gap bridging to generative intelligence growth is a transition from a restricted starting question to a richer engineering question: how can available intelligence participate in producing qualified intelligence that did not previously exist in the recipient context?

Mutation remains useful. Inheritance supplies additional possibilities. Seeds organize generative potential. Pipelines compose it. Residuals direct it. Qualification governs it. Recursive method learning may improve the mechanisms through which it occurs.

> The freedom of intelligence growth does not lie in generating variations without limit. It lies in discovering more ways to create, qualify, inherit, and improve useful possibilities under real constraints.

The long-term horizon is not simply the evolution of methods, but the evolution of the mechanisms through which methods evolve.

## Related EFI texts

- [EFI-001 — Overview](EFI-001-Evolutionary-Freedom-of-Intelligence-Overview.md)
- [EFI-003 — Historical Structural Coverage](EFI-003-Historical-Structural-Coverage-of-SI.md)
- [EFI-004 — Functional and Growth Closures](EFI-004-Intelligence-Functional-and-Growth-Closures.md)
- [EFI-005 — NCII and Intelligence Seed Proliferation](EFI-005-NCII-and-Intelligence-Seed-Proliferation.md)
- [EFI-007 — Growing Intelligence Cantilever](EFI-007-Growing-Intelligence-Cantilever.md)
- [EFI-008 — Pipeline and Recursive Method Learning](EFI-008-Pipeline-and-Recursive-Method-Learning.md)
- [EFI-009 — Learning the Mechanisms of Intelligence Evolution](EFI-009-Learning-the-Mechanisms-of-Intelligence-Evolution.md)
- [EX-001 — From Mutation to Intelligence Proliferation](../examples/EX-001-From-Mutation-to-Intelligence-Proliferation.md)
- [SPEC-005 — Controlled Growth and Evolutionary Governance](../specs/SPEC-005-Controlled-Growth-and-Evolutionary-Governance.md)
- [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md)
- [Relay Invitation](../RELAY-INVITATION.md)

*Repository links follow the planned v0.1.0 structure; some targets and figures may not yet exist during drafting.*
