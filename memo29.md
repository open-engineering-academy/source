---
title: "From Conversation to Composition: The Open Engineering Learning Loop"
subtitle: "Adopting and Extending the Grill–Execute–Clear Methodology"
author: Willem van Heemstra
date: 2026-12-17
status: proposed
type: memo
domain: Open Engineering Academy
repository: https://github.com/open-engineering-academy
tags:
  - artificial-intelligence
  - software-engineering
  - education
  - agent
  - learning
  - methodology
  - composition
  - reuse
  - decision-making
  - knowledge-management
  - likec4
---

# Memo 29: From Conversation to Composition

## 1. Executive Summary

Open Engineering Academy shall investigate adopting the
Grill–Execute–Clear loop introduced by Matt Pocock in the
AI Hero AI Coding Crash Course.

Reference:

https://www.aihero.dev/workshops/ai-coding-crash-course/the-grill-execute-clear-loop-fac85414

The methodology encourages software engineers to engage in
structured conversations with artificial intelligence agents
before allowing those agents to implement solutions.

Instead of immediately generating code, the agent interviews
the engineer to establish a shared understanding of the
requirements, constraints, architecture, and outstanding
engineering decisions.

Open Engineering Academy proposes extending this methodology
with two additional phases:

- Reuse
- Preserve

The resulting methodology is:

**Grill → Reuse → Execute → Preserve → Clear**

This methodology is referred to as the:

**Open Engineering Learning Loop**

Its purpose is to improve both the capabilities of the human
engineer and the reusable engineering assets available within
the Open Engineering Ecosystem.

> Do not merely learn from what the AI produces.
> Learn from what the AI asks.

## 2. Motivation

Artificial intelligence coding agents increasingly demonstrate
the ability to investigate existing software, identify patterns,
reason about architectural alternatives, and implement solutions.

However, allowing an agent to immediately implement a solution
introduces several risks:

- Misunderstood requirements.
- Implicit architectural assumptions.
- Unnecessary implementation complexity.
- Duplication of existing capabilities.
- Insufficient human understanding.
- Loss of engineering knowledge when conversations end.
- Excessive dependence on individual AI agents.
- Repeated discovery of previously established solutions.

Open Engineering Academy shall teach students to participate
actively in the engineering process rather than merely
consume its outcomes.

The conversation between the human and the AI agent becomes
an educational instrument.

The resulting engineering artifacts become reusable assets.

## 3. Inspiration: Grill–Execute–Clear

The original AI Hero methodology consists of three phases.

| Phase | Purpose |
|---|---|
| Grill | Establish shared understanding through questioning |
| Execute | Implement the agreed solution |
| Clear | Reset the working context for subsequent work |

The grilling phase is particularly relevant to education.

An AI agent interviews the engineer, identifies unresolved
questions, and explores dependencies between decisions.

This exposes the student to engineering considerations that
might otherwise remain implicit.

The agent becomes both:

- An engineering collaborator.
- A Socratic tutor.

Open Engineering Academy shall build upon this principle
without requiring a particular AI model, vendor, or coding
agent.

## 4. The Open Engineering Learning Loop

The proposed Open Engineering adaptation introduces five phases.

```mermaid
flowchart TD
    G["1. Grill"]
    R["2. Reuse"]
    E["3. Execute"]
    P["4. Preserve"]
    C["5. Clear"]

    G --> R
    R --> E
    E --> P
    P --> C
    C --> G

    R -. "New questions" .-> G
    E -. "Unresolved decisions" .-> G

    K[("Persistent Engineering Knowledge")]
    P --> K
    K --> G
    K --> R
```

The loop distinguishes temporary working context from
persistent engineering knowledge.

> Working context is temporary.
> Engineering knowledge is persistent and reusable.

### 4.1. Grill

The agent interviews the student before implementation.

The objectives are to:

- Establish the intended outcome.
- Identify functional requirements.
- Identify non-functional requirements.
- Discover constraints.
- Identify architectural decisions.
- Expose assumptions.
- Identify dependencies between decisions.
- Establish acceptance criteria.
- Resolve ambiguity.

The agent should investigate available documentation and
source code before asking questions that can already be
answered from existing evidence.

Questions should be presented in a manageable sequence.

Where appropriate, the agent shall explain:

- Why a question matters.
- Which alternatives exist.
- Which alternative it recommends.
- What consequences follow from each alternative.

The student remains responsible for approving significant
engineering decisions.

#### Outputs

- Requirements.
- Decision tree or decision dependency graph.
- Constraints.
- Acceptance criteria.
- Identified knowledge gaps.
- Approved engineering specification.

### 4.2. Reuse

Before creating new engineering components, the agent and
student shall investigate what already exists.

This phase implements the Open Engineering principle known
as the **Rule of Existing Gravity**.

The investigation shall include:

- Bricks.
- Capsules.
- Assemblies.
- Products.
- Engines.
- Factories.
- Adapters.
- Specifications.
- Architecture Decision Records.
- Existing Academy courses and labs.

The preferred order of consideration is:

1. Reuse an existing component.
2. Configure an existing component.
3. Compose existing components.
4. Extend an existing component.
5. Create a new component when justified.

Reuse must not be forced when an existing component is
unsuitable, insecure, incompatible, or more expensive to
adapt than an appropriate alternative.

Discovery of an existing component may reveal additional
questions that require returning to the Grill phase.

#### Outputs

- Component inventory.
- Reuse assessment.
- Selected components and versions.
- Compatibility assessment.
- Identified capability gaps.
- Justification for new components.

### 4.3. Execute

The agent and student implement the agreed solution.

In accordance with Open Engineering, the preferred approach
is assembly rather than handcrafted implementation.

Implementation shall make optimal use of existing:

- Bricks.
- Capsules.
- Assemblies.
- Factories.
- Engines.
- Adapters.

The student shall remain involved throughout implementation.

The agent shall explain significant engineering actions
and identify deviations from the approved specification.

Material changes to requirements or architectural decisions
shall trigger renewed discussion rather than silent changes.

Verification shall include appropriate:

- Unit tests.
- Integration tests.
- Acceptance tests.
- Architecture validation.
- Security checks.
- Documentation checks.

#### Outputs

- Working implementation.
- Configuration.
- Test results.
- Architecture models.
- Verification evidence.
- Identified deviations.
- Implementation documentation.

### 4.4. Preserve

Before clearing the working context, valuable engineering
knowledge shall be extracted and persisted.

This is a fundamental extension to the original methodology.

The conversation itself must not be the only location in
which engineering knowledge exists.

Knowledge shall be preserved in suitable artifacts,
including:

- Specifications.
- Architecture Decision Records.
- Architecture models.
- Decision graphs.
- Memos.
- Test evidence.
- Reusable components.
- Lessons learned.
- Dictionary entries.
- Agent skills.
- Engineering conventions.

Artifacts shall be stored in appropriate repositories
within the Open Engineering Ecosystem.

Where possible, existing Engines and Factories shall be
used to generate and maintain these artifacts.

Only relevant, validated knowledge should be preserved.

Sensitive information, credentials, unnecessary personal
information, and unverified assumptions must not be
published as reusable engineering knowledge.

#### Outputs

- Persistent engineering knowledge.
- Version-controlled artifacts.
- Reusable engineering components.
- Updated documentation.
- Updated architecture models.
- A continuation manifest.

### 4.5. Clear

Once the necessary knowledge has been preserved, the
temporary working context may be cleared.

This may involve:

- Starting a new agent session.
- Clearing the conversation context.
- Switching to another AI model.
- Switching to another coding agent.
- Transferring work to another engineer.
- Starting the next engineering iteration.

Clearing the context shall not delete persistent
engineering artifacts.

The next session shall be able to reconstruct the relevant
engineering context from those artifacts.

#### Outputs

- Clean working context.
- References to persistent engineering knowledge.
- A reproducible starting point for the next iteration.

## 5. Relationship to the Existing Academy Methodology

Open Engineering Academy has previously established a
seven-phase engineering methodology for its labs.

The Open Engineering Learning Loop shall complement that
methodology rather than replace it.

The distinction is:

| Methodology | Responsibility |
|---|---|
| Seven-phase lab methodology | Structures the educational engineering process |
| Open Engineering Learning Loop | Structures collaboration between humans and AI agents |

The Learning Loop may be applied multiple times within a
single lab.

For example, separate iterations may be required for:

- Requirements.
- Architecture.
- Component selection.
- Implementation.
- Verification.
- Refactoring.

Existing courses shall not be made unnecessarily verbose
by repeating the complete methodology in every lesson.

Instead, the methodology shall be introduced once and
referenced by applicable labs.

The depth of the grilling process should be proportional
to the complexity and risk of the engineering task.

## 6. Relationship to Open Engineering Language

Open Engineering Language establishes an analogy between
natural language and Open Engineering structures.

| Natural Language | Open Engineering |
|---|---|
| Word | Brick |
| Sentence | Capsule |
| Paragraph | Assembly |
| Chapter | Product |

A conversation between an engineer and an AI agent can
therefore be regarded as a process of discovering the
vocabulary and composition of an intended product.

During the Grill phase, the participants establish what
they intend to express.

During the Reuse phase, they discover which vocabulary
and compositions already exist.

During the Execute phase, they assemble the intended
engineering product.

During the Preserve phase, they contribute newly acquired
knowledge to the ecosystem.

During the Clear phase, they conclude the temporary
conversation while retaining its useful outcomes.

```mermaid
flowchart LR
    W["Word / Brick"]
    S["Sentence / Capsule"]
    A["Paragraph / Assembly"]
    P["Chapter / Product"]

    W --> S
    S --> A
    A --> P
```

This analogy is educational rather than a strict formal
equivalence between linguistic and software structures.

References:

- https://github.com/open-engineering-language
- https://github.com/open-engineering-dictionary
- https://github.com/open-engineering-metaphor
- https://github.com/open-engineering-ontology
- https://github.com/open-engineering-elements

## 7. Relationship to Open Engineering Dictionary

Effective engineering conversations require shared
terminology.

Open Engineering Dictionary shall provide the vocabulary
used during the Learning Loop.

When an agent encounters an unfamiliar or ambiguous term,
it should:

1. Consult the existing dictionary.
2. Identify the applicable definition.
3. Establish whether the definition fits the current context.
4. Ask the student for clarification when necessary.
5. Propose a new or revised dictionary entry when justified.

A proposed dictionary entry shall be reviewed before it
becomes an authoritative definition.

This enables different students, engineers, agents, and
AI models to communicate using consistent terminology.

The Dictionary becomes a shared semantic resource for
human-to-human, human-to-agent, and agent-to-agent
communication.

Reference:

https://github.com/open-engineering-dictionary

## 8. Relationship to Open Engineering Ontology

Engineering conversations generate information that can
be represented as structured knowledge.

The following concepts are proposed for evaluation
against the existing Open Engineering Ontology:

| Concept | Responsibility |
|---|---|
| Question | Identifies an unresolved issue |
| Answer | Provides a response to a question |
| Decision | Records an engineering choice |
| Alternative | Represents a possible choice |
| Requirement | Describes an expected outcome |
| Constraint | Restricts possible solutions |
| Evidence | Supports an engineering conclusion |
| Recommendation | Proposes an engineering action |
| Component | References a reusable engineering asset |
| Learning Outcome | Records acquired understanding |

These are candidate concepts.

Existing ontology elements shall be reused wherever they
already provide equivalent semantics.

New ontology elements shall only be introduced when
existing elements cannot adequately represent the concept.

### 8.1. Relationships

Candidate relationships include:

- A Question clarifies a Requirement.
- An Answer addresses a Question.
- A Decision resolves a Question.
- A Decision selects an Alternative.
- A Decision depends on another Decision.
- A Decision is constrained by a Constraint.
- Evidence supports a Decision.
- A Component satisfies a Requirement.
- A Learning Outcome results from an Investigation.

These relationships enable the engineering conversation
to become navigable and inspectable.

Reference:

https://github.com/open-engineering-ontology

## 9. Architecture Visualization with LikeC4

Open Engineering Academy shall investigate visualizing
the Learning Loop using LikeC4.

The architecture model should represent both the resulting
system and the engineering process that produced it.

### 9.1. Candidate Views

| View | Purpose |
|---|---|
| Learning Loop View | Visualizes the five phases |
| Decision View | Visualizes questions and decisions |
| Decision Dependency View | Visualizes dependencies between decisions |
| Reuse View | Visualizes selected engineering components |
| Implementation View | Visualizes the resulting architecture |
| Evidence View | Connects decisions to verification evidence |
| Knowledge View | Visualizes preserved engineering artifacts |

A decision graph may be more appropriate than a strict
decision tree because engineering decisions can have
multiple dependencies.

LikeC4 should be evaluated as a visualization mechanism
for these relationships.

It need not become the authoritative storage mechanism
for every engineering artifact.

Structured source artifacts may remain authoritative,
with LikeC4 views generated from those artifacts.

### 9.2. Traceability

Students should be able to navigate from:

- A requirement to its associated decisions.
- A decision to its alternatives.
- A decision to its supporting evidence.
- A decision to the selected components.
- A component to its implementation.
- An implementation to its tests.
- A test to its verification evidence.

This enables students to investigate not only what was
implemented, but why it was implemented that way.

References:

- https://likec4.dev/
- https://github.com/likec4/likec4
- https://github.com/open-engineering-architecture

## 10. Proposed Academy Course

### 10.1. Course Title

**AI-Assisted Engineering: From Conversation to Composition**

### 10.2. Course Objective

Teach students to collaborate with artificial intelligence
agents through structured engineering conversations,
reusable component discovery, deliberate implementation,
verification, and persistent knowledge management.

### 10.3. Target Audience

- Software engineers.
- Software engineering students.
- Platform engineers.
- Software architects.
- AI-assisted developers.
- Engineers adopting Open Engineering.

### 10.4. Prerequisites

Students should possess:

- Basic software engineering knowledge.
- Basic Git and GitHub knowledge.
- Familiarity with Markdown.
- Access to an AI coding agent.
- Familiarity with Open Engineering structures.

Existing Academy courses should be referenced rather
than duplicated.

### 10.5. Learning Objectives

Upon completion, students should be able to:

1. Conduct structured engineering conversations with AI.
2. Identify implicit requirements and assumptions.
3. Understand dependencies between engineering decisions.
4. Evaluate alternative solutions.
5. Discover and reuse existing engineering components.
6. Assemble software products from reusable capabilities.
7. Verify implementations against acceptance criteria.
8. Preserve engineering knowledge independently of AI context.
9. Continue work using a different agent or AI model.
10. Explain the reasoning behind an implemented solution.

## 11. Proposed Labs

| Lab | Title | Learning Objective |
|---|---|---|
| 01 | The Engineering Interview | Discover hidden requirements |
| 02 | Decision Dependencies | Understand engineering decisions |
| 03 | Discover and Reuse | Apply the Rule of Existing Gravity |
| 04 | From Specification to Assembly | Implement an agreed solution |
| 05 | Verification and Evidence | Validate engineering outcomes |
| 06 | Preserve Engineering Knowledge | Create persistent artifacts |
| 07 | Clear and Continue | Resume work from preserved knowledge |
| 08 | Compare Engineering Approaches | Evaluate learning, reuse, and efficiency |

Each lab shall follow the existing Academy lab methodology.

The Open Engineering Learning Loop shall be applied where
appropriate within that methodology.

## 12. Reference Lab: The Servo Pico

### 12.1. Scenario

A student wishes to create a Pico representing a physical
AX-12A servo.

The Pico shall enable an external application to instruct
the servo to perform a nodding movement.

This scenario builds upon existing Open Engineering
Academy Pico and robotics-related course material.

It also relates to the PixStars project, in which a
physical lamp represents an animated character.

### 12.2. Initial Instruction

The student provides the following instruction:

> I want to create a Pico that represents an AX-12A servo
> and allows an external application to instruct it to nod.

The agent shall not immediately implement the solution.

Instead, it shall initiate the Grill phase.

### 12.3. Example Engineering Conversation

**Agent:**

Should the Pico represent the desired position, the
observed physical position, or both?

**Student:**

Both. We need to distinguish the requested position
from the actual position.

**Agent:**

How should the Pico represent a discrepancy between
the desired and observed positions?

Should we investigate whether an existing reconciliation
Capsule provides this capability?

**Student:**

Yes. We should investigate existing Capsules before
implementing a new reconciliation mechanism.

**Agent:**

Should the nodding movement be represented as an
individual servo command or as a reusable behavioral
sequence?

**Student:**

As a reusable behavioral sequence.

**Agent:**

What should happen if the physical servo is unavailable
when the movement is requested?

The conversation continues until the necessary decisions
have been resolved.

These questions are illustrative and do not constitute
an approved Pico specification.

### 12.4. Reuse Investigation

The student and agent investigate existing capabilities
related to:

- Pico identity.
- Persistent state.
- Desired state.
- Observed state.
- State reconciliation.
- Servo communication.
- Behavioral sequences.
- Event handling.
- Error handling.
- Observability.

The existence of these capabilities as reusable Capsules
must be verified.

The lab shall not assume that all candidate components
already exist.

### 12.5. Execution

The student and agent assemble the Pico using suitable
existing components and implement missing capabilities
where justified.

Verification should begin with a simulated or mocked
servo adapter.

Physical hardware execution shall require appropriate
validation of movement limits, electrical connections,
mechanical constraints, and safe operating conditions.

### 12.6. Preservation

The student preserves:

- The approved specification.
- The decision graph.
- The reuse assessment.
- The architecture model.
- The Pico configuration.
- The behavioral sequence.
- Test evidence.
- Lessons learned.
- References to reusable components.

### 12.7. Continuation

The student starts a new AI agent session.

The new session receives references to the preserved
engineering artifacts rather than the entire original
conversation.

The student verifies that the new agent can understand
the existing solution and implement a subsequent
approved enhancement.

This demonstrates the distinction between temporary
AI context and persistent engineering knowledge.

### 12.8. Related Courses and Domains

Where applicable, the lab shall reuse existing Academy
material concerning:

- Pico.
- Crossplane.
- Minikube.
- Manifold.
- Home Assistant.
- Robotics.
- Software architecture.
- Artificial intelligence.

These integrations should only be introduced where they
serve the learning objectives of the lab.

References:

- https://github.com/open-engineering-academy
- https://github.com/open-engineering-pico
- https://github.com/open-engineering-robotics
- https://github.com/open-engineering-assembly

## 13. Portable Agent Skill

Open Engineering Agent shall investigate implementing a
portable agent skill for the Learning Loop.

The proposed skill name is:

`open-engineering-learning-loop`

An additional focused interviewing skill may be named:

`grill-me`

The skills should be independent of any particular:

- AI model.
- AI model provider.
- Coding agent.
- Integrated development environment.
- Operating system.

Agent-specific adapters may be introduced where necessary.

### 13.1. Proposed Skill Instructions

```markdown
# Open Engineering Learning Loop

Before implementing a solution:

1. Investigate existing documentation and source code.
2. Identify unresolved engineering questions.
3. Interview the engineer about those questions.
4. Explain significant alternatives and recommendations.
5. Resolve dependencies between decisions.
6. Establish acceptance criteria.
7. Obtain approval for material engineering decisions.

Before creating new components:

1. Investigate existing Open Engineering components.
2. Prefer suitable reuse, configuration, and composition.
3. Justify the creation of new components.

During implementation:

1. Follow the approved specification.
2. Assemble existing capabilities where appropriate.
3. Verify the resulting implementation.
4. Report material deviations.
5. Return to the engineer when new decisions are required.

Before clearing context:

1. Preserve requirements and decisions.
2. Preserve architecture and verification evidence.
3. Record reusable components.
4. Record outstanding questions.
5. Produce a continuation manifest.
6. Verify that preserved artifacts are sufficient
   to continue the engineering work.

Do not silently replace human engineering decisions.

Do not treat unverified assumptions as established facts.

Do not preserve credentials or sensitive information.

The objective is to improve both the engineer and
the Open Engineering Ecosystem.
```

### 13.2. Candidate Agent Environments

The skill may be evaluated with:

- OpenCode.
- Claude Code.
- Codex.
- Local AI models.
- Other compatible coding agents.

Compatibility must be validated independently for each
environment.

The skill definition should remain portable even when
installation and invocation mechanisms differ.

References:

- https://github.com/open-engineering-agent
- https://github.com/open-engineering-ai
- https://opencode.ai/
- https://agentskills.io/

## 14. Persistent Engineering Artifacts

The following repository structure is proposed for
an Academy lab implementing the Learning Loop.

```text
lab/
├── README.md
├── specification.md
├── decisions/
│   ├── decision-graph.yaml
│   └── adr/
├── reuse/
│   ├── inventory.yaml
│   └── assessment.md
├── architecture/
│   ├── specification.c4
│   ├── model.c4
│   └── views.c4
├── implementation/
├── tests/
├── evidence/
├── learning/
│   └── lessons-learned.md
└── continuation.yaml
```

This structure is illustrative.

Existing Open Engineering repository conventions,
schemas, and artifact definitions shall take precedence.

### 14.1. Continuation Manifest

The continuation manifest provides an entry point for
a subsequent engineering session.

Example:

```yaml
schemaVersion: "0.1.0"

iteration:
  id: servo-pico-001
  status: verified

objective: >
  Assemble a Pico representing an AX-12A servo.

artifacts:
  specification: specification.md
  decisions: decisions/decision-graph.yaml
  reuseAssessment: reuse/assessment.md
  architecture: architecture/model.c4
  evidence: evidence/
  lessonsLearned: learning/lessons-learned.md

verification:
  status: passed
  scope: simulated-servo

outstandingQuestions: []

nextIteration:
  objective: >
    Investigate physical servo integration.
```

The manifest shall reference authoritative artifacts
rather than duplicate their contents.

The example values are illustrative and do not represent
an executed or verified lab.

## 15. Relationship to Open Engineering Structures

The Learning Loop itself may be implemented using the
Open Engineering composition methodology.

### 15.1. Candidate Bricks

- Question Brick.
- Answer Brick.
- Decision Brick.
- Alternative Brick.
- Requirement Brick.
- Constraint Brick.
- Evidence Brick.
- Recommendation Brick.
- Component Reference Brick.
- Learning Outcome Brick.

### 15.2. Candidate Capsules

- Interview Capsule.
- Decision Management Capsule.
- Component Discovery Capsule.
- Reuse Assessment Capsule.
- Specification Capsule.
- Verification Capsule.
- Knowledge Preservation Capsule.
- Context Continuation Capsule.

### 15.3. Candidate Assemblies

- Engineering Interview Assembly.
- Engineering Decision Assembly.
- Component Reuse Assembly.
- Engineering Execution Assembly.
- Knowledge Preservation Assembly.
- Engineering Learning Assembly.

### 15.4. Candidate Products

- Open Engineering Academy Lab Product.
- AI-Assisted Engineering Course Product.
- Engineering Learning Environment Product.

These candidates shall be evaluated against existing
Bricks, Capsules, Assemblies, and Products.

The Rule of Existing Gravity applies to the implementation
of the Learning Loop itself.

The methodology must demonstrate the principles it teaches.

## 16. Relationship to Open Engineering Engines and Factories

Existing Engines and Factories may support the Learning
Loop by automating repetitive activities.

| Phase | Candidate Automated Capability |
|---|---|
| Grill | Question and decision extraction |
| Reuse | Component discovery and compatibility assessment |
| Execute | Component assembly and implementation |
| Preserve | Artifact extraction and documentation generation |
| Clear | Context reconstruction and continuation preparation |

Potential supporting capabilities include:

- Extraction Engines.
- Documentation Engines.
- Architecture Engines.
- Creative Engines.
- Validation Engines.
- Brick Factories.
- Capsule Factories.
- Assembly Factories.
- Product Factories.

Existing capabilities shall be investigated before new
Engines or Factories are introduced.

References:

- https://github.com/open-engineering-engine
- https://github.com/open-engineering-factory
- https://github.com/open-engineering-assembly

## 17. Measuring Learning and Efficiency

The Learning Loop is expected to contribute to two
complementary forms of improvement.

### 17.1. Human Learning

The student develops:

- Requirements analysis skills.
- Architectural reasoning.
- Engineering vocabulary.
- Decision-making skills.
- Component discovery skills.
- Verification skills.
- Knowledge management skills.

### 17.2. Ecosystem Learning

The ecosystem accumulates:

- Reusable Bricks.
- Reusable Capsules.
- Reusable Assemblies.
- Reusable Products.
- Engineering decisions.
- Specifications.
- Architecture models.
- Evidence.
- Agent skills.
- Engineering conventions.

```mermaid
flowchart TD
    L["Open Engineering Learning Loop"]

    L --> H["Human Learning"]
    L --> K["Ecosystem Learning"]

    H --> S["Improved Engineering Skills"]
    K --> R["Reusable Engineering Assets"]

    S --> E["Improved Engineering Efficiency"]
    R --> E

    E --> L
```

### 17.3. Candidate Metrics

| Metric | Purpose |
|---|---|
| Time to approved specification | Measures discovery efficiency |
| Unresolved questions at execution | Measures specification readiness |
| Reused component ratio | Measures component reuse |
| Newly created components | Measures ecosystem expansion |
| Implementation time | Measures execution effort |
| Rework time | Measures consequences of earlier decisions |
| Acceptance test success | Measures implementation correctness |
| Knowledge preservation completeness | Measures artifact availability |
| Context reconstruction time | Measures continuity |
| Student explanation quality | Measures engineering understanding |
| Independent transfer task success | Measures acquired engineering capability |

Metrics shall not be interpreted in isolation.

For example, fewer questions do not necessarily indicate
better engineering, and more reused components do not
necessarily indicate a better architecture.

### 17.4. Comparative Experiment

Academy students may implement comparable engineering
tasks using three approaches:

1. Immediate AI-assisted implementation.
2. Grill–Execute–Clear.
3. Grill–Reuse–Execute–Preserve–Clear.

The experiment should compare:

- Total engineering effort.
- Implementation quality.
- Rework.
- Reuse.
- Knowledge preservation.
- Student understanding.
- Ability to continue in a new session.

Comparable tasks, model capabilities, acceptance criteria,
and available components should be used.

Where possible, task ordering should be varied to reduce
the influence of prior learning.

Efficiency improvements are hypotheses to be evaluated,
not established results.

Reference:

https://github.com/open-engineering-efficiency

## 18. Responsibilities Across Open Engineering

| Domain | Proposed Responsibility |
|---|---|
| Open Engineering Academy | Education, courses, and labs |
| Open Engineering Agent | Portable agent skills |
| Open Engineering Conventions | Engineering methodology conventions |
| Open Engineering Artificial Intelligence | AI model and agent capabilities |
| Open Engineering Language | Composition semantics |
| Open Engineering Dictionary | Shared engineering vocabulary |
| Open Engineering Ontology | Knowledge concepts and relationships |
| Open Engineering Elements | Reusable modeling elements |
| Open Engineering Metaphor | Educational analogies |
| Open Engineering Architecture | Architecture and decision visualization |
| Open Engineering Assembly | Component composition |
| Open Engineering Engine | Automated engineering capabilities |
| Open Engineering Factory | Reusable artifact production |
| Open Engineering Efficiency | Measurement and evaluation |
| Open Engineering Pico | Reference implementation scenario |
| Open Engineering Ecosystem | Cross-domain coordination |

These responsibilities are proposed integration boundaries.

They do not imply that the associated capabilities have
already been implemented.

## 19. Implementation Roadmap

### Phase 1 — Establish the Convention

- Review the original AI Hero methodology.
- Establish the Open Engineering Learning Loop.
- Document its relationship to existing Academy labs.
- Define minimum required engineering artifacts.
- Establish human approval boundaries.

### Phase 2 — Develop the Agent Skill

- Investigate the original interviewing skill.
- Develop a portable Open Engineering skill.
- Integrate component discovery.
- Integrate knowledge preservation.
- Validate the skill with representative AI agents.

### Phase 3 — Implement the Reference Lab

- Develop the Servo Pico reference lab.
- Reuse existing Academy course material.
- Implement decision visualization.
- Implement verification and evidence collection.
- Implement context continuation.

### Phase 4 — Evaluate

- Conduct comparative engineering experiments.
- Evaluate student understanding.
- Evaluate component reuse.
- Evaluate implementation quality.
- Evaluate context reconstruction.
- Refine the methodology based on evidence.

### Phase 5 — Academy-Wide Adoption

- Reference the methodology from applicable labs.
- Avoid duplicating methodology documentation.
- Introduce additional reference scenarios.
- Integrate existing Engines and Factories.
- Share validated improvements across the ecosystem.

## 20. Definition of Done

The initial implementation shall be considered complete
when:

- The Learning Loop is documented.
- Its relationship to the existing lab methodology is clear.
- A portable agent skill is available.
- At least one reference lab is implemented.
- Existing components are investigated before new ones
  are introduced.
- Engineering decisions are explicitly documented.
- Decision relationships can be visualized.
- Implementation outcomes are verified.
- Relevant knowledge is preserved in version control.
- A new agent session can continue from preserved artifacts.
- Students can explain the engineering decisions.
- Comparative evaluation results are documented.
- Findings and reusable artifacts are made available to
  the appropriate Open Engineering domains.

## 21. Guiding Principles

### 21.1. Conversation Before Implementation

Establish shared understanding before committing to
significant implementation decisions.

### 21.2. Reuse Before Creation

Investigate existing capabilities before introducing
new ones.

### 21.3. Assembly Before Handcrafting

Prefer composing suitable reusable engineering
components over duplicating implementations.

### 21.4. Evidence Before Acceptance

Verify engineering outcomes before declaring success.

### 21.5. Preservation Before Clearing

Extract valuable engineering knowledge before
discarding temporary working context.

### 21.6. Understanding Before Automation

Automation should support the student's understanding,
not substitute for it.

### 21.7. Human Authority Over Engineering Decisions

The human engineer remains accountable for significant
engineering decisions.

### 21.8. Persistent Knowledge Over Persistent Conversations

Engineering continuity should depend on explicit,
version-controlled artifacts rather than the continued
availability of a particular AI conversation.

## 22. Conclusion

The Grill–Execute–Clear methodology provides a valuable
foundation for teaching deliberate AI-assisted engineering.

By extending it with Reuse and Preserve, Open Engineering
Academy can align this methodology with the broader
principles of Open Engineering.

The resulting Learning Loop transforms conversations
into specifications, specifications into compositions,
compositions into verified products, and engineering
experience into persistent reusable knowledge.

Every iteration provides an opportunity for two
participants to improve:

- The human engineer.
- The Open Engineering Ecosystem.

The Academy therefore becomes more than an environment
in which students learn to create software.

It becomes an environment in which humans and artificial
intelligence collaboratively expand a shared body of
engineering knowledge and reusable capabilities.

> The conversation is temporary.
>
> The understanding is transferable.
>
> The knowledge is persistent.
>
> The components are reusable.
>
> The ecosystem grows.

## 23. References

### 23.1. Primary Inspiration

- Matt Pocock, AI Hero — The Grill–Execute–Clear Loop
  https://www.aihero.dev/workshops/ai-coding-crash-course/the-grill-execute-clear-loop-fac85414

- AI Hero
  https://www.aihero.dev/

### 23.2. Educational Foundations

- Socratic Questioning
  https://en.wikipedia.org/wiki/Socratic_questioning

- Cognitive Apprenticeship
  https://en.wikipedia.org/wiki/Cognitive_apprenticeship

- Seymour Papert and Constructionism
  https://en.wikipedia.org/wiki/Constructionism_(learning_theory)

- Scott H. Young — How to Learn Creative Skills
  https://www.scotthyoung.com/blog/2026/07/16/how-to-learn-creative-skills/

### 23.3. Engineering Methodologies and Standards

- Architecture Decision Records
  https://adr.github.io/

- Architecture Decision Records — Michael Nygard
  https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions

- LikeC4
  https://likec4.dev/

- LikeC4 Source Repository
  https://github.com/likec4/likec4

- C4 Model
  https://c4model.com/

- Agent Skills
  https://agentskills.io/

- OpenCode
  https://opencode.ai/

### 23.4. Open Engineering Domains

- Open Engineering Academy
  https://github.com/open-engineering-academy

- Open Engineering Ecosystem
  https://github.com/open-engineering-ecosystem

- Open Engineering Agent
  https://github.com/open-engineering-agent

- Open Engineering Conventions
  https://github.com/open-engineering-conventions

- Open Engineering Artificial Intelligence
  https://github.com/open-engineering-ai

- Open Engineering Language
  https://github.com/open-engineering-language

- Open Engineering Dictionary
  https://github.com/open-engineering-dictionary

- Open Engineering Ontology
  https://github.com/open-engineering-ontology

- Open Engineering Elements
  https://github.com/open-engineering-elements

- Open Engineering Metaphor
  https://github.com/open-engineering-metaphor

- Open Engineering Architecture
  https://github.com/open-engineering-architecture

- Open Engineering Assembly
  https://github.com/open-engineering-assembly

- Open Engineering Assemblies
  https://github.com/open-engineering-assemblies

- Open Engineering Engine
  https://github.com/open-engineering-engine

- Open Engineering Factory
  https://github.com/open-engineering-factory

- Open Engineering Efficiency
  https://github.com/open-engineering-efficiency

- Open Engineering Pico
  https://github.com/open-engineering-pico

### 23.5. Reference Implementation Technologies

- Crossplane
  https://www.crossplane.io/

- Minikube
  https://minikube.sigs.k8s.io/

- Home Assistant
  https://www.home-assistant.io/

- ROBOTIS AX-12A
  https://emanual.robotis.com/docs/en/dxl/ax/ax-12a/

---

*Open Engineering Academy — Learning through Engineering,
Engineering through Composition.*
