# EFI-002 — Information, Links, and Transformation

## A Foundational Abstraction for Structural Intelligence and Open-Ended Method Evolution

**Series:** Evolutionary Freedom of Intelligence (EFI)  
**Version:** v0.1.0  
**Date:** 2026-12-12  
**Status:** Conceptual framework and open research proposal  
**Relay principles:** Inspire · Explain · Encourage · Relay

![Information, links, and recursive transformation](../figures/Fig-002-Information-Links-and-Transformation.png)

*Figure 2. Information and links provide a representational substrate; transformations operate on that substrate and may themselves become represented, inherited, and learned objects. Conceptual illustration, not a validated universal architecture.*

## Abstract

A striking feature of human collective intelligence is its ability to communicate, coordinate, and organize. These activities suggest a simple but productive abstraction: information and links. Digital computing, structural intelligence, and large language models can all be examined through this lens, although their representations and execution mechanisms differ substantially. This paper adds transformation as an operational dimension without requiring it to be a third irreducible representational primitive. A transformation can itself be described through information and links, making methods, method-generation mechanisms, and learning mechanisms eligible for recursive representation and evolution. We explore how CCC, SOS, differential trees, encoding, localization, Calling Graphs, Flow Intelligence Units, Node CCC Intelligence Inheritance, and residual-driven method learning contribute to this perspective. The objective is not to prove that intelligence has been exhaustively characterized, but to explain why a sufficiently expressive and operationally grounded structural substrate may support increasingly open-ended intelligence growth.

**Keywords:** information, links, transformation, CCC, SOS, structural intelligence, method learning, recursive representation, evolutionary freedom

## 1. Motivation: A Simple Abstraction Behind a Rich World

The EFI discussion emerged from a retrospective examination of Structural Intelligence (SI) after the development of Node CCC Intelligence Inheritance (NCII). An external observation about human communication, coordination, and organization prompted a broader question: what common substrate supports these apparently different intelligent activities?

Communication transfers information. Coordination establishes and modifies relationships among actors, resources, intentions, and actions. Organization maintains and evolves those relationships across time. These observations motivate an abstraction centered on information and links.

This is not a claim that biological intelligence is merely a database, nor that human cognition can be reduced to a static graph. It is a proposal about how intelligent assets may be represented and organized in digital systems.

The value of the abstraction is not its simplicity alone. It is the possibility of expressing increasingly sophisticated intelligence without requiring an entirely new representational foundation at every level.

## 2. Information and Links

### 2.1 Information

Information denotes distinguishable content available to a computational or intelligent process. It may include observations, concepts, numerical values, constraints, states, events, methods, uncertainty, and evidence.

In SI, CCC provides a family of structured information units through which content can be expressed, compared, localized, and organized. A CCC is not necessarily a single scalar or a word. Its representation may contain multiple attributes, perspectives, and qualifications.

Information must be interpreted relative to its context. The same numerical value may denote a temperature, a confidence estimate, or a price. Its meaning depends on type, unit, subject, perspective, and applicable conditions.

### 2.2 Links

Links express relationships among information objects. They may represent membership, similarity, dependency, temporal order, invocation, constraint, inheritance, or other domain-specific relations.

A link may carry direction, conditions, confidence, provenance, validity intervals, and evidence. It need not be binary: a relation involving several participants can be represented as a typed relation object with participant links.

A link asserting that a method worked under a condition is different from a link asserting that the method always works. Preserving this distinction is essential for reliable inheritance.

### 2.3 Recursive roles

Information and links are roles rather than permanently disjoint classes. A link may become an information object when its reliability, history, or applicability is studied. A method may be represented as an object while its internal dependencies are represented as links.

This recursive role flexibility allows the system to organize not only domain knowledge but also knowledge about its own organization.

## 3. Transformation: From Representation to Operation

Information and links alone describe a representational substrate. Intelligence also involves operations: observing, comparing, locating, selecting, generating, executing, validating, and learning.

We use **Transformation** to denote an operation that maps an input state, context, or collection of assets into an output, potentially with effects on the environment.

A transformation may be deterministic, stochastic, interactive, or learned. It may be implemented by a numerical algorithm, SQL query, graph traversal, executable program, LLM invocation, or composite FIU.

The important distinction is between a description of a transformation and its actual execution. A graph describing a controller does not itself control a machine unless an execution mechanism interprets it. A method description does not establish that the method works.

Thus, EFI distinguishes two complementary views:

| View | Components | Question |
|---|---|---|
| Representational | Information and links | What can be expressed and organized? |
| Operational | Transformation and execution | What can be done, under which conditions, and with what consequences? |

Transformation is an operational dimension, not necessarily an independent representational primitive. Its description can be represented using information and links, while its execution requires computational resources, semantics, and an appropriate runtime.

## 4. A Minimal Conceptual Model

Let a structural asset state be represented by:

$$S_t=(I_t,L_t)$$

where $I_t$ is a collection of information objects and $L_t$ is a collection of typed relationships. This notation abstracts away implementation details and does not require a particular graph database or encoding.

A transformation may be described by:

$$ (y_t,\Delta S_t,e_t)=T_m(S_t,x_t,c_t) $$

Here, $m$ identifies a method, $x_t$ is an input, $c_t$ is the execution context, $y_t$ is an output, $\Delta S_t$ is a proposed structural update, and $e_t$ is execution evidence.

The proposed update is not automatically accepted:

$$ S_{t+1}=\operatorname{QualifyMerge}(S_t,\Delta S_t,e_t) $$

Qualification may accept, reject, defer, or conditionally admit an update. External effects must be governed separately; rejecting a structural update cannot necessarily undo an action already taken in the world.

A method descriptor may itself be included in $I_t$, with its dependencies, applicability, provenance, and composition relationships included in $L_t$. This permits a method to become an input to another transformation.

These equations are conceptual interfaces, not claims of convergence, universal expressiveness, or guaranteed improvement.

## 5. One Abstraction, Different Computational Realizations

| System | Information | Links | Transformation |
|---|---|---|---|
| Conventional software | Values, records, objects | References, dependencies, control relations | Executable instructions |
| Relational computing | Rows, attributes, schemas | Keys, joins, constraints | Queries and updates |
| Knowledge graphs | Entities, attributes, relation objects | Typed edges | Traversal, inference, updates |
| Word-Encoding LLM | Tokens and distributed representations | Learned statistical associations and context-dependent interactions | Neural computation and decoding |
| SI | CCC, SOS, events, method assets | Typed structural, calling, inheritance and comparison relations | Localization, qualification, execution and method learning |
| Collective learning | Shared knowledge, experience, methods | Communication, collaboration and inheritance | Interpretation, experimentation and reorganization |

The table is a comparative lens, not a claim that these systems are equivalent. In particular, attention weights are not automatically semantic links, and an embedding does not by itself establish a valid relation or causal explanation.

## 6. How SI Enriches the Substrate

The SI research series has progressively explored complementary capabilities:

- **CCC and SOS:** structured expression of content and subject-related organization.
- **Differential trees:** organization through distinctions and multiple granularities.
- **CCC-Encoding:** learned or designed representations supporting comparison and localization.
- **Localization and Per-Node Intelligence:** finding relevant assets and attaching locally applicable intelligence.
- **Two-Ways CCC:** complementary forward and reverse qualification perspectives.
- **Calling Graphs and FIU:** expression and composition of operational intelligence.
- **NCII:** selective, partial, complete, or conditional inheritance of intelligence assets.
- **Residual and Directional Intelligence:** identification of gaps and directions for further exploration.
- **Generative Method Seeds and Method Learning:** construction, testing, and evolution of candidate methods.

These capabilities suggest broad architectural coverage across representation, organization, execution, qualification, inheritance, and growth. They do not establish exhaustive coverage or demonstrate that all interfaces have been implemented together.

The companion paper EFI-003 develops the historical coverage perspective; EFI-004 develops the functional and growth closures.

## 7. Worked Example: From an Observation to a Learning Asset

Consider a small numerical solver operating under different input conditions. The example is illustrative and does not report an experiment.

A solver method M performs adequately on well-conditioned instances but becomes unreliable on poorly conditioned instances. A candidate method M-prime introduces a preprocessing step.

| Asset | Representation |
|---|---|
| Subject | Solver and task family, with an explicit SOS context |
| Observation | Input condition estimate, error, runtime, and execution trace |
| Link | M applies under a specified condition range, supported by observations |
| Residual | Error exceeds a declared tolerance on a new instance |
| Candidate transformation | Preprocess input, invoke M, assess output |
| Evidence | Independent test results, including failures and cost |
| Proposed inheritance | Reuse the preprocessing component in another compatible solver |

The learning process proceeds as follows:

1. Record the observation and its context rather than only a natural-language success statement.
2. Localize related methods and prior residuals using available structural and metric representations.
3. Identify candidate donor components through NCII, preserving compatibility conditions and provenance.
4. Compose a candidate method through a Calling Path or FIU.
5. Evaluate it on held-out instances and compare it with the original method under a common budget.
6. Admit only qualified assets, recording failures and unresolved conditions as residuals.
7. Examine whether the method-generation process itself could be improved, for example by learning when preprocessing candidates are worth testing.

The last step changes the object of learning. The system is no longer only learning a solver method; it is potentially learning a method for generating solver methods.

## 8. Recursive Representation and Method Evolution

Suppose a method-generation mechanism G produces candidate methods from existing assets and residuals. If G has an explicit descriptor, its configuration, selection rules, dependencies, and observed performance may also be represented.

A higher-level learning process can propose a modification to G. That modification is itself a candidate transformation, requiring qualification before deployment.

This gives a hierarchy of learning objects:

| Level | Learning object |
|---|---|
| L0 | Domain information and relationships |
| L1 | Methods for solving tasks |
| L2 | Methods for generating or composing methods |
| L3 | Methods for improving method learning |
| L4 | Mechanisms for organizing and governing intelligence evolution |

The levels are conceptual and may overlap. No claim is made that every system needs five layers or that recursion must continue indefinitely.

The important possibility is that an operational constraint at one level may become a learning object at another level. This is one source of the intellectual liberation associated with method learning.

However, recursive representation does not imply recursive improvement. A system may learn poor abstractions, accumulate errors, or optimize misleading proxies. Independent evaluation and protected governance boundaries remain necessary.

## 9. Word Encoding, CCC Encoding, and Event Language

Word-Encoding LLMs offer powerful distributed representations and generative capabilities. CCC-Encoding is proposed as a complementary approach emphasizing structural objects and their downstream computational roles.

A dual-encoding architecture could translate a practical observation into a structured Event containing subject, context, action, state change, evidence, and residual. The reverse translation could make qualified structural assets accessible to language-based reasoning and communication.

Neither direction should be assumed lossless. Ambiguous language may admit several candidate structures; structural compression may discard useful context. A translation should therefore preserve provenance, uncertainty, and access to original evidence where feasible.

The research opportunity extends beyond learning an encoding for a fixed schema. A system might actively propose new CCC types, link types, perspectives, or event structures when existing representations fail to support downstream tasks.

Such schema evolution requires compatibility testing, versioning, and reversible migration. A newly invented relation is not a validated relation merely because a model can name it.

EXT-001, EXT-002, and EXT-003 develop these research directions in greater detail.

## 10. The Irrigation Analogy Revisited

A natural irrigation system makes use of available rainfall and existing waterways. An engineered irrigation system adds storage, distribution, measurement, and active control. A recursively improving irrigation system would additionally learn how to improve its own infrastructure.

The analogy suggests three distinct opportunities for AI: learning from available information, organizing acquired intelligence into reusable structural assets, and learning how to improve the mechanisms that produce and organize those assets.

Existing LLMs already incorporate substantial engineering, feedback, and tool use. The analogy is therefore about a possible additional organizational dimension, not a literal classification of current AI as passive or a prediction of guaranteed productivity gains.

## 11. Boundaries and Counterexamples

A productive abstraction must also expose what it does not explain.

| Risk or limitation | Implication |
|---|---|
| Representational triviality | Encoding arbitrary objects as information and links does not establish useful compression or computational advantage. |
| Missing semantics | A structural relation may be syntactically valid but semantically false. |
| Continuous dynamics | Numerical integration, physical interaction, and uncertainty require operational models, not merely static edges. |
| Resource limits | Finite memory, computation, and observation constrain feasible growth. |
| Structural overgrowth | More nodes and links may increase search cost without improving intelligence. |
| Recursive contamination | Incorrect inherited assets may propagate across generations. |
| Governance | Learning mechanisms must not silently redefine their own acceptance criteria or authorization boundaries. |

EFI does not assert that information and links exhaust the nature of intelligence, that consciousness follows from graph organization, or that digital representations eliminate the need for embodiment and environmental interaction.

## 12. Testable Research Directions

The following proposed tests operationalize the conceptual claims without pretending to prove the abstraction universally.

| Test | Comparison | Observable outcomes |
|---|---|---|
| T-002-A: Structural expression | Text-only experience records vs. typed information/link records | Retrieval accuracy, ambiguity, maintenance cost |
| T-002-B: Transformation reuse | Monolithic methods vs. explicit composable method descriptors | Transfer success, execution cost, failure rate |
| T-002-C: Recursive learning | Fixed candidate generator vs. qualified learned generator | Held-out task performance and learning cost across rounds |
| T-002-D: Encoding translation | Text retrieval vs. explicit CCC assets vs. learned CCC encoding | Localization quality, translation loss, downstream task success |

Experiments should use matched task sets, comparable resource budgets, independent evaluation, and negative results. Improvements should be measured against strong baselines, including text memory and conventional program composition where relevant.

A failure to outperform a simpler baseline would be informative: it may identify where explicit structure adds overhead without sufficient benefit.

## 13. Relationship to EFI Claims

- **EFI-C01:** Information and links provide a foundational abstraction for digital intelligence. Status: conceptual proposition; usefulness and scope remain open to comparison.
- **EFI-C02:** Transformation may recursively become an object of representation and learning. Status: architectural proposition; operational benefits require validation.
- **EFI-C03:** SI offers broad lifecycle coverage. Status: preliminary research judgment, not a completeness theorem.
- **EFI-C06:** Recursive method learning may improve learning mechanisms themselves. Status: testable hypothesis, not an established result.
- **EFI-C09:** Dual encoding and active structural learning may provide a post-Transformer development route. Status: engineering research hypothesis.

## 14. Open Relay Invitation

Researchers need not adopt the complete SI vocabulary to explore this abstraction. A relational database researcher may investigate typed transformations and provenance. A program synthesis researcher may study learned abstractions and reusable methods. An LLM researcher may investigate active structural discovery. A cognitive scientist may challenge the adequacy of the abstraction for situated intelligence.

Useful contributions include alternative representations, counterexamples, translation protocols, executable prototypes, comparative measurements, and demonstrations of where explicit structure is unnecessary.

The objective is to discover which forms of representation and organization actually improve the ability of intelligence to grow, not to defend a preferred vocabulary.

## 15. Conclusion

Information and links offer a simple lens through which diverse digital intelligence systems can be compared. Transformation supplies the operational dimension that connects representation to computation, action, and learning.

When transformations themselves become represented objects, methods can become assets; method assets can become donors; and learning mechanisms can become candidates for further learning.

This is not a proof of unlimited intelligence. It is an invitation to investigate how a relatively stable representational foundation can support changing, increasingly capable operational structures.

> The richness of intelligence need not arise from an endlessly expanding inventory of foundational primitives. It may also arise from the increasingly rich organization, transformation, inheritance, and recursive evolution of those primitives.

Structural coverage is not the end of research. It is potential infrastructure for open-ended intelligence growth.

## Companion Reading

- [EFI-001 — Overview](EFI-001-Evolutionary-Freedom-of-Intelligence-Overview.md)
- [EFI-003 — Historical Structural Coverage of SI](EFI-003-Historical-Structural-Coverage-of-SI.md)
- [EFI-004 — Intelligence Functional and Growth Closures](EFI-004-Intelligence-Functional-and-Growth-Closures.md)
- [EFI-009 — Learning the Mechanisms of Intelligence Evolution](EFI-009-Learning-the-Mechanisms-of-Intelligence-Evolution.md)
- [EXT-001 — Post-Transformer Dual Encoding](../extensions/EXT-001-Post-Transformer-Dual-Encoding-and-Recursive-Intelligence-Evolution.md)
- [SPEC-001 — Intelligence Lifecycle and Coverage Framework](../specs/SPEC-001-Intelligence-Lifecycle-and-Coverage-Framework.md)
- [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md)

### Predecessor research navigation

- [Method Evolution and Transfer](https://github.com/sizhet/Method-Evolution-and-Transfer)
- [Dynamic Growing Method Learning and Iterative Localization](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization)
- [Language-Mediated Structural Intelligence](https://github.com/sizhet/Language-Mediated-Structural-Intelligence)
- [Metric Space CCC Words Encoding and Applications](https://github.com/sizhet/Metric-Space-CCC-Words-Encoding-and-Applications)
- [Comparative Intelligence of CCC Encoding and Word Encoding](https://github.com/sizhet/Comparative-Intelligence-of-CCC-Encoding-and-Word-Encoding)
- [Residual and Directional Intelligence](https://github.com/sizhet/Residual-and-Directional-Intelligence)

*Editorial note: This text is part of the planned EFI v0.1.0 relay. Companion files and the figure are planned repository assets; predecessor repository versions and formal DOI citations require verification before release. No empirical results are claimed.*
