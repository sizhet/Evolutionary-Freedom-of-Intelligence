# EFI Research Relay

**Evolutionary Freedom of Intelligence (EFI)**  
*From Structural Coverage and Intelligence Proliferation to Open-Ended Method Evolution*  
**Version:** v0.1.0 | **Research inception:** 2026-12-12  
**Status:** Open research entry point; proposed contribution conventions

**Inspire · Explain · Encourage · Relay**

[Repository overview](../README.md) · [Start here](../START-HERE.md) · [Relay invitation](../RELAY-INVITATION.md) · [Future directions](../FUTURE-DIRECTIONS.md)

![Collective learning and evolutionary freedom](../figures/Fig-016-Collective-Learning-and-Evolutionary-Freedom.png)

*Conceptual illustration of collective intelligence evolution. It is not evidence of unlimited growth or demonstrated performance.*

## 1. Purpose of this directory

This directory is the landing place for incremental research contributions to EFI. The initial edition provides a conceptual synthesis, proposed engineering contracts, illustrative examples, and a program of comparative experiments. It does not establish a completed theory or a validated recursively evolving intelligence system.

A Relay Piece may inherit a small part of that foundation, test it, improve it, or replace it. It may also expose a limitation that requires a different research direction. A useful contribution need not endorse the entire Structural Intelligence (SI) framework.

The root [RELAY-INVITATION.md](../RELAY-INVITATION.md) explains why and where to participate. This document explains how to organize a contribution so that subsequent researchers can inspect, reproduce, compare, qualify, and inherit it.

## 2. What may become a Relay Piece?

A contribution may be a conceptual clarification, a counterexample, a structural representation, a donor fragment, a method, a qualification procedure, an implementation, an experiment, a negative result, a replication, or an alternative architecture.

The smallest useful relay may consist of one document and a reproducible example. A larger relay may include its own papers, specifications, figures, code, and evidence registry. Size is not a measure of research value.

A contribution becomes a candidate intelligence asset when its content, provenance, intended use, limitations, and evidence status are sufficiently explicit. Its acceptance into this directory does not establish its correctness or applicability in another context.

## 3. Research entry points

The following routes correspond to the research invitation. They are entry points rather than assigned projects or reserved identifiers.

| Route | Research opportunity | Starting assets |
|---|---|---|
| R-A | Challenge structural coverage and lifecycle closure | [Coverage matrix](../research/SI-STRUCTURAL-COVERAGE-MATRIX.md), [SPEC-001](../specs/SPEC-001-Intelligence-Lifecycle-and-Coverage-Framework.md) |
| R-B | Compare mutation, selective inheritance and seed proliferation | [EX-001](../examples/EX-001-From-Mutation-to-Intelligence-Proliferation.md), [EX-002](../examples/EX-002-NCII-Based-Growing-Intelligence-Cantilever.md) |
| R-C | Learn how to produce methods and improve learning mechanisms | [EX-003](../examples/EX-003-Recursive-Method-Learning-Pipeline.md), [SPEC-003](../specs/SPEC-003-Recursive-Method-Evolution-and-Qualification.md) |
| R-D | Build bidirectional Event Language translation | [EXT-002](../extensions/EXT-002-Event-Language-and-Bidirectional-Intelligence-Translation.md), [EX-004](../examples/EX-004-Word-to-CCC-and-Event-Intelligence-Conversion.md) |
| R-E | Investigate dual encoding and active structural discovery | [EXT-001](../extensions/EXT-001-Post-Transformer-Dual-Encoding-and-Recursive-Intelligence-Evolution.md), [EX-005](../examples/EX-005-Three-Stage-Dual-Encoding-MVP.md) |
| R-F | Test intergenerational and collective intelligence inheritance | [EXT-005](../extensions/EXT-005-Human-Freedom-and-Intergenerational-Intelligence.md), [EX-006](../examples/EX-006-Intergenerational-Intelligence-and-Collective-Learning.md) |
| R-G | Engineer controlled growth and independent qualification | [SPEC-005](../specs/SPEC-005-Controlled-Growth-and-Evolutionary-Governance.md), [Implementation](../implementation/README.md) |
| R-H | Learn and improve the research relay process itself | [EFI-014](../papers/EFI-014-Collective-Learning-and-the-Future-of-Intelligence-Evolution.md), [Future directions](../FUTURE-DIRECTIONS.md) |

## 4. Incremental Relay Piece organization

For a substantial contribution, the recommended modular convention is:

```text
relay/
├── README.md
└── RP-NNN-Short-Research-Title/
    ├── README.md
    ├── papers/
    ├── extensions/
    ├── specs/
    ├── examples/
    ├── research/
    │   ├── CLAIMS-AND-EVIDENCE.md
    │   ├── TESTABLE-HYPOTHESES.md
    │   └── OPEN-RESIDUALS-AND-RELAY.md
    ├── figures/
    └── implementation/
```

Create only the directories that are useful. A minimal relay may use a README alone, with evidence attached or linked. Allocate a stable RP identifier after checking existing contributions; do not treat NNN as an assigned number. Preserve identifiers when revising a contribution, and distinguish revisions from independent branches. External repositories and independently archived research are equally welcome, provided their versions and relationships are explicit.

## 5. Minimum Relay Piece README

A proposed starting template is:

```markdown
# RP-NNN — Research Title

## Motivation and localized residual
## Inherited assets and applicability conditions
## Proposed delta or alternative
## Method and comparison protocol
## Evidence, limitations and qualification status
## Reproduction instructions
## Dependencies, version and provenance
## Next residual and relay invitation
```

A theoretical contribution may substitute an argument and counterexample for an experimental protocol. An implementation contribution should identify its environment, dependencies, inputs, commands, expected outputs, and known failure cases. Distinguish actual outputs from illustrative examples.

## 6. Minimum research relay protocol

1. Localize a residual, question, or opportunity.
2. Identify relevant donor assets, competing approaches, and applicability conditions.
3. Construct a candidate delta, counterexample, or alternative.
4. Examine it through appropriate argument, comparison, experiment, or replication.
5. Record evidence, costs, limitations, and qualification status.
6. Publish a versioned contribution or retain an independent branch.
7. Let receiving researchers requalify the contribution in their own contexts.
8. Expose the next residual rather than hiding unresolved questions.

These steps are iterative, not a mandatory linear workflow. A failed experiment may return directly to localization; an independent discovery may enter without an EFI donor. The protocol itself is a candidate method subject to improvement.

## 7. Relay metadata and intelligence lineage

The following YAML is an illustrative record, not a finalized schema or an existing contribution.

```yaml
relay_id: RP-NNN
version: 0.1.0
base_version: EFI-v0.1.0
route: R-B
title: Candidate research contribution
status: proposed
contributors: []
residual_refs: []
claim_refs: []
donors: []
inheritance_conditions: []
candidate_delta: null
comparison_protocol: null
evidence_refs: []
qualification_scope: null
limitations: []
parent_relays: []
related_branches: []
next_residuals: []
license: null
```

Record donor references at the smallest practical granularity: a specific section, method fragment, interface, dataset version, or experiment. Preserve attribution and licensing. A null field means unknown or not yet supplied, not permission to reuse an asset. A receiver should be able to determine what was inherited, what was changed, why it changed, and under which conditions the change may be useful.

## 8. Qualification and evidence

Use the [claims registry](../research/CLAIMS-AND-EVIDENCE.md), [hypotheses](../research/TESTABLE-HYPOTHESES.md), and [governance specification](../specs/SPEC-005-Controlled-Growth-and-Evolutionary-Governance.md) as starting references. The following local workflow labels are proposed for relay organization; they do not replace the repository's evidence classifications.

| Status | Meaning |
|---|---|
| Proposed | A question, concept, or candidate mechanism has been recorded. |
| Examined | An argument, review, or preliminary test has been documented. |
| Qualified | Evidence supports a specified claim under declared conditions. |
| Rejected | A candidate fails a stated criterion; the reason is preserved. |
| Deferred | Evidence or resources are insufficient for a decision. |
| Superseded | A later version replaces the contribution for a stated scope. |

Qualification must remain scoped. A successful toy experiment does not establish cross-domain generality. A rejected candidate may still contain useful donor fragments. Preserve contradictory evidence and disclose conflicts of interest, evaluation changes, and resource limitations. A contributor's proposal is not a substitute for independent evaluation.

## 9. Comparative experiments and reproducibility

EFI proposes five comparison families. Consult the [validation roadmap](../research/MVP-VALIDATION-ROADMAP.md) and [baselines](../research/BASELINES-AND-RELATED-WORK.md) for their research context.

| Family | Question |
|---|---|
| G0–G4 | Does selective inheritance and controlled proliferation improve useful method growth? |
| B0–B4 | Does explicit or learned structural encoding improve over strong language-based baselines? |
| C0–C3 | Can learning the method-production and learning mechanisms improve future competence? |
| I0–I4 | What is gained by inheriting progressively richer intelligence assets? |
| CL0–CL4 | Can collective organization improve the ability to grow intelligence? |

Keep tasks, initial assets, evaluator access, and resource accounting comparable. Report training, inference, retrieval, storage, validation, and human effort where relevant. Separate development from held-out evaluation and guard against donor-lineage leakage. Report negative results and uncertainty, not only favorable examples. Asset counts and candidate diversity are not substitutes for net task competence.

## 10. Independent branches and competing architectures

Research freedom requires room for disagreement. A relay may reject CCC encoding, propose a different structural language, replace a qualification mechanism, or demonstrate that a simpler baseline is sufficient. Such results should remain discoverable rather than being forced into a single architecture.

A branch should identify its point of departure, incompatible assumptions, comparable evaluation conditions, and any migration or interoperability constraints. Integration is optional. A successful independent branch may become a donor to EFI later, subject to qualification and permissions.

## 11. From collective access to collective evolutionary capability

EFI distinguishes three prospective levels of collective learning:

- **Collective Access:** sharing information, observations, and results.
- **Collective Competence:** inheriting, adapting, and reusing qualified structures and methods.
- **Collective Evolutionary Capability:** inheriting and improving the mechanisms through which intelligence grows.

The third level motivates a further research question: can a research community learn better ways to localize residuals, identify donors, generate methods, qualify contributions, and distribute useful deltas? Compare alternative relay protocols using reproducibility, transfer success, time to useful contribution, cost, and preservation of dissent. Do not assume that greater coordination necessarily improves discovery.

![Intelligence growth engineering](../figures/Fig-017-From-Natural-Irrigation-to-Recursive-Intelligence-Engineering.png)

*The irrigation analogy motivates deliberate intelligence infrastructure and its possible improvement. It is not a quantitative prediction of yield.*

## 12. Suggested first relays

A practical starting contribution is to reproduce a fixed-method bounded-search baseline from EX-005, preserve its Event records, and test one inherited method fragment against it. Record both success and failure, including the cost of qualification.

Other small contributions include a counterexample to lifecycle coverage, a round-trip Event translation test, a donor compatibility test, a false-exclusion audit, or an experiment comparing fixed and learned retrieval. Each can be valuable without implementing the entire dual-encoding architecture.

The longer-term MI-SESI and RDI capstones may inherit qualified mechanisms from these experiments. Market experiments should begin with historical replay rather than live trading; observation-driven experiments should use authorized or synthetic data. Neither capstone is a prerequisite for the first relay.

## 13. Relay registry

No numbered Relay Piece is registered by this initial README. The routes above are invitations, not completed or commissioned work.

| Relay ID | Title | Version | Status | Entry point |
|---|---|---|---|---|
| — | Awaiting first registered contribution | — | — | — |

When adding a contribution, update this registry and, where appropriate, the root [CONTENTS.md](../CONTENTS.md), [CHANGELOG.md](../CHANGELOG.md), and relevant research registries. Preserve links to superseded versions and independent branches. Verify relative links and figure captions before publication.

## 14. Contribution, attribution and publication

Use the repository's available collaboration channels or publish an independent, versioned research asset with a reference back to the relevant EFI version. Cite the original contributors and the specific inherited assets. Follow applicable licenses and obtain permission for restricted data or code. Do not include secrets, private records, or unauthorized materials in experimental archives.

The repository's [CITATION.cff](../CITATION.cff) and [LICENSE](../LICENSE) should be consulted before redistribution. A separate DOI may be appropriate for a substantial independent relay; no DOI is assigned by this document. The contribution conventions here are proposals, not an assertion that maintainers have approved a submission or committed to reviewing it.

## 15. Leave the next door open

A research relay is not complete merely because it produces an answer. It becomes more useful when it preserves the path by which the answer was obtained, the conditions under which it holds, and the questions that remain.

The inheritance of intelligence may become the inheritance of the capacity to grow intelligence. The research relay itself may become one of the mechanisms through which that capacity is learned.

Start with a residual. Inherit selectively. Compare alternatives. Preserve evidence. Share the qualified delta. Leave the next residual visible.

**Inspire · Explain · Encourage · Relay.**
