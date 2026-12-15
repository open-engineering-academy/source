---
title: "The Position of the Pico in the Open Engineering Landscape"
description: "Positioning the Persistent Compute Object as a persistent, event-driven runtime realization of an Open Engineering Assembly, including its architectural, educational and material implications."
type: memo
status: proposed
date: 2026-12-15
version: 1.0.0
project: Open Engineering Ecosystem
scope: ecosystem
domains:
  - Open Engineering Ecosystem
  - Open Engineering Academy
  - Open Engineering Assembly
  - Open Engineering Pico
tags:
  - ontology
  - architecture
  - pico
  - persistent-compute-objects
  - bricks
  - capsules
  - assemblies
  - products
  - instances
  - runtime
  - material-conventions
  - education
  - digital-twins
  - economies-of-scope
---

# Memo 28: The Position of the Pico in the Open Engineering Landscape

## 1. Executive Summary

Open Engineering Ecosystem adopts a composition-oriented
approach to engineering.

Rather than repeatedly building products from scratch,
products are assembled from reusable building blocks.

The established composition hierarchy consists of:

- Bricks.
- Capsules.
- Assemblies.
- Products.

This memo proposes the position of the Persistent Compute
Object, commonly referred to as a Pico, within that hierarchy.

The central proposition is:

> A Pico is a persistent, event-driven runtime realization
> of an Open Engineering Assembly.

A Pico is not a fifth composition level.

Instead, it represents a particular way of bringing an
Assembly definition into operation.

Where an Assembly defines an entity through its composition
of capabilities, a Pico can provide that entity with an
independent runtime identity, persistent state, executable
behaviour and communication relationships.

This distinction introduces an additional dimension to the
Open Engineering landscape: the transition from definition
to runtime realization.

---

## 2. Participating Open Engineering Domains

This memo concerns four complementary domains.

| Domain | Responsibility |
|---|---|
| Open Engineering Ecosystem | Establish the overarching ontology and architectural principles |
| Open Engineering Academy | Teach and demonstrate the composition and realization concepts |
| Open Engineering Assembly | Define composition, resolution and instantiation contracts |
| Open Engineering Pico | Implement Pico-specific runtime integration |

The four domains should share a common understanding of
the position of the Pico.

They should not independently introduce conflicting
definitions or duplicate implementations.

---

## 3. The Existing Composition Landscape

The Open Engineering composition hierarchy consists of
four principal levels.

```mermaid
flowchart BT
    B[Brick]
    C[Capsule]
    A[Assembly]
    P[Product]

    B -->|Composed into| C
    C -->|Composed into| A
    A -->|Composed into| P
```

### 3.1 Brick

A Brick is a reusable building block.

Examples include:

- A function.
- A rule.
- A data definition.
- An event contract.
- A character attribute.
- A musical note.
- A hardware component.
- A visual element.

A Brick represents a unit of reuse at an appropriate
level of granularity.

### 3.2 Capsule

A Capsule is a composition of Bricks that collectively
provides a coherent capability.

Examples include:

- Evidence Management.
- Identity Management.
- Memory Management.
- Speech Recognition.
- Communication.
- Investigation.
- Musical Score.
- Hardware Control.

A Capsule encapsulates related responsibilities behind
an explicit contract.

### 3.3 Assembly

An Assembly is a composition of Capsules that collectively
defines a coherent entity, subsystem or functional unit.

Examples include:

- Detective.
- Character.
- Organization.
- Opportunity.
- Robot.
- Software System.
- Musical Track.

An Assembly describes how capabilities are combined to
fulfil a particular purpose.

### 3.4 Product

A Product is a composition of Assemblies that collectively
delivers a complete solution or experience.

Examples include:

- Code Smell Detective.
- Agility Game.
- PixStars.
- Animatronix.
- Music Album.
- Open Engineering Architecture.
- EU Digital Wallet.

A Product may include one or more Assemblies and their
relationships.

---

## 4. Introducing the Pico

A Persistent Compute Object is a computational entity
capable of maintaining identity, persistent state and
event-driven behaviour.

Picos execute rulesets written in Kinetic Rules Language
(KRL) through the Pico Engine.

A Pico can possess:

- An independent runtime identity.
- Installed rulesets.
- Persistent entity state.
- Event-driven behaviour.
- Query interfaces.
- Communication channels.
- Relationships with other Picos.
- An independently managed lifecycle.

These characteristics make Picos particularly suitable
for representing persistent domain entities.

Examples include:

- A detective conducting an investigation.
- A character participating in a narrative.
- An organization maintaining opportunities.
- A robot responding to observations.
- A software system maintaining operational information.

The Pico provides a runtime representation of such an
entity rather than introducing an additional composition
level.

---

## 5. Ontological Position of the Pico

The proposed mapping is:

| Open Engineering concept | Pico interpretation |
|---|---|
| Brick | Reusable KRL rule, function, condition or contract |
| Capsule | Installable KRL ruleset |
| Assembly | Reusable Pico definition |
| Product | Pico-based system |
| Pico | Runtime instance of an Assembly |
| Binding | Runtime communication relationship |
| Engine | Pico Engine |
| Adapter | Integration with the Pico runtime |

```mermaid
flowchart TD
    P[Product Definition]
    A[Assembly Definition]
    C[Capsule Definition]
    B[Brick Definition]

    P -->|Contains| A
    A -->|Contains| C
    C -->|Contains| B

    A -->|Instantiated as| PI[Pico Instance]

    PI --> ID[Runtime Identity]
    PI --> S[Persistent State]
    PI --> R[Installed Rulesets]
    PI --> CH[Communication Channels]
```

The Pico occupies the runtime realization of the
Assembly level.

It does not replace the Assembly definition.

### 5.1 Why a Pico Is Not a Brick

A Pico can contain multiple capabilities, rulesets and
behavioural constructs.

It therefore represents a composition rather than an
atomic building block.

### 5.2 Why a Pico Is Not a Capsule

A Pico can have multiple rulesets installed.

Each ruleset may represent a coherent capability and
therefore correspond to a Capsule.

The Pico combines those capabilities into a persistent
entity.

### 5.3 Why a Pico Is Not Necessarily a Product

Multiple Picos can collaborate to deliver a complete
Product.

For example, the Code Smell Detective Product could
consist of Detective, Evidence, Verdict and
Recommendation Picos.

A small Product may contain only one Pico, but the
distinction between the Product and its participating
entity remains useful.

### 5.4 Why a Pico Is Not a Fifth Composition Level

The four composition levels describe structural
relationships.

A Pico describes a particular runtime realization.

Introducing Pico as a fifth composition level would
confuse composition with execution.

The proposed ontology therefore retains the existing
four composition levels.

---

## 6. Two Dimensions of the Open Engineering Landscape

The introduction of Picos makes it useful to distinguish
two complementary dimensions.

### 6.1 Composition Dimension

The composition dimension describes how reusable
artifacts are combined.

```mermaid
flowchart LR
    B[Brick]
    C[Capsule]
    A[Assembly]
    P[Product]

    B --> C
    C --> A
    A --> P
```

### 6.2 Realization Dimension

The realization dimension describes how definitions
become operational instances.

```mermaid
flowchart LR
    D[Definition]
    R[Resolved Composition]
    I[Runtime Instance]
    O[Operation]

    D --> R
    R --> I
    I --> O
```

### 6.3 Combined Landscape

```mermaid
flowchart TB
    subgraph Definitions
        B[Brick Definition]
        C[Capsule Definition]
        A[Assembly Definition]
        P[Product Definition]

        B --> C
        C --> A
        A --> P
    end

    subgraph Realizations
        BR[Executable Behaviour]
        CR[Installed Capability]
        AR[Pico Instance]
        PR[Running Product]

        BR --> CR
        CR --> AR
        AR --> PR
    end

    B -. Realization .-> BR
    C -. Realization .-> CR
    A -. Instantiation .-> AR
    P -. Deployment .-> PR
```

This distinction is not limited to Pico technology.

Other execution environments may provide different
realizations of the same Open Engineering composition
levels.

---

## 7. Definition versus Instance

An Assembly definition describes a reusable composition.

A Pico instance represents a particular realization of
such a composition.

| Property | Assembly definition | Pico instance |
|---|---|---|
| Composition | Declared | Installed |
| Identity | Definition identity | Runtime identity |
| State | State definition | Persistent state |
| Behaviour | Specified | Executed |
| Communication | Contracts | Runtime channels |
| Configuration | Parameter definitions | Parameter values |
| Lifecycle | Versioned | Independently managed |
| Nature | Blueprint | Operational entity |

### 7.1 Multiple Instances

A single Assembly definition can be instantiated
multiple times.

```mermaid
flowchart TD
    A[Organization Assembly Definition]

    A --> P1[Organization Pico A]
    A --> P2[Organization Pico B]
    A --> P3[Organization Pico C]

    P1 --> S1[Independent State A]
    P2 --> S2[Independent State B]
    P3 --> S3[Independent State C]
```

Each Pico instance may share the same Assembly definition
and installed capability implementations while maintaining
its own identity, state and relationships.

This is a foundational capability for reusable digital
twins.

### 7.2 Analogy with TypeScript

For educational purposes, the distinction can be compared
with the difference between a class and its instances.

```typescript
class Organization {
  constructor(
    public readonly name: string
  ) {}
}

const organizationA = new Organization("ASML");
const organizationB = new Organization("Enexis");
```

Both objects originate from the same class definition.

However, they have independent identities and state.

Similarly, multiple Picos can originate from the same
Assembly definition.

The analogy is conceptual rather than exact.

Unlike ordinary JavaScript objects, Picos provide
persistent, event-driven runtime behaviour and
communication mechanisms through their execution
environment.

An Assembly is also not required to be implemented as
a class.

---

## 8. Composition and Runtime Realization Are Orthogonal

An important architectural principle is that the
composition of an entity should remain distinguishable
from the technology used to execute it.

```mermaid
flowchart TD
    A[Assembly Definition]

    A --> P[Pico Runtime Realization]
    A --> T[TypeScript Runtime Realization]
    A --> S[Simulation Realization]
    A --> PH[Physical Realization]
```

For example, a Detective Assembly could potentially
have several realizations.

| Realization | Purpose |
|---|---|
| Pico | Persistent, event-driven detective entity |
| TypeScript object | Application-level representation |
| Simulation | Behavioural experimentation |
| Babylon.js character | Interactive visual representation |
| Physical demonstrator | Educational representation |

These realizations may require different implementations
of the Assembly's capability contracts.

Their equivalence must be established through appropriate
contract and acceptance tests.

The same definition does not automatically guarantee
identical behaviour across execution environments.

### 8.1 Runtime Independence

The Assembly definition should remain independent of
Pico-specific implementation details where practical.

Pico-specific concerns belong in runtime realization
specifications, adapters and deployment configuration.

### 8.2 Selective Adoption

Not every Assembly needs to become a Pico.

A Pico is particularly relevant when an entity benefits
from:

- Persistent identity.
- Independent state.
- Event-driven behaviour.
- Communication with other entities.
- An independently managed lifecycle.

A stateless utility, simple visual composition or
short-lived computation may not require a Pico.

---

## 9. Positioning the Pico within Open Engineering Assembly

Open Engineering Assembly should remain responsible for
technology-independent composition and resolution.

Its responsibilities include:

- Resolving referenced Capsules.
- Validating composition.
- Resolving dependencies.
- Validating compatibility.
- Producing resolved definitions.
- Generating lockfiles.
- Supporting runtime realization contracts.

Open Engineering Assembly should not become responsible
for implementing the Pico Engine.

### 9.1 Proposed Responsibility Separation

```mermaid
flowchart TD
    A[Assembly Definition]
    AE[Open Engineering Assembly Engine]
    RA[Resolved Assembly]
    RC[Runtime Realization Contract]
    PA[Pico Adapter]
    PE[Pico Engine]
    PI[Pico Instance]

    A --> AE
    AE --> RA
    RA --> RC
    RC --> PA
    PA --> PE
    PE --> PI
```

### 9.2 Proposed Assembly Definition

```yaml
apiVersion: openengineering.org/v1
kind: Assembly

metadata:
  name: organization
  version: 1.0.0

spec:
  capsules:
    - ref: identity@1.0.0
    - ref: memory@1.0.0
    - ref: communication@1.0.0
    - ref: opportunity-management@1.0.0
```

This definition does not require the Pico runtime.

### 9.3 Proposed Runtime Realization Definition

```yaml
apiVersion: openengineering.org/v1
kind: RuntimeRealization

metadata:
  name: organization-pico
  version: 1.0.0

spec:
  assemblyRef: organization@1.0.0

  runtime:
    type: pico

  capabilities:
    - capsuleRef: identity@1.0.0
      implementationRef: pico-identity@1.0.0

    - capsuleRef: memory@1.0.0
      implementationRef: pico-memory@1.0.0

    - capsuleRef: communication@1.0.0
      implementationRef: pico-communication@1.0.0

    - capsuleRef: opportunity-management@1.0.0
      implementationRef: pico-opportunity-management@1.0.0
```

The proposed RuntimeRealization resource explicitly
separates the reusable Assembly definition from its
Pico-specific implementation.

RuntimeRealization is a candidate resource kind.

Its introduction must be evaluated against existing
Open Engineering contracts and the Rule of Existing
Gravity.

### 9.4 Proposed Instance Configuration

```yaml
apiVersion: openengineering.org/v1
kind: AssemblyInstance

metadata:
  name: organization-asml

spec:
  realizationRef: organization-pico@1.0.0

  configuration:
    organizationName: ASML
```

A second instance could reuse the same realization.

```yaml
apiVersion: openengineering.org/v1
kind: AssemblyInstance

metadata:
  name: organization-enexis

spec:
  realizationRef: organization-pico@1.0.0

  configuration:
    organizationName: Enexis
```

The runtime adapter would resolve these definitions into
independent Pico instances.

These examples are illustrative and are not intended
to describe actual organizational information.

---

## 10. Positioning the Pico within Open Engineering Pico

Open Engineering Pico should provide the implementation
required to realize eligible Open Engineering Assemblies
as Picos.

Its responsibilities include:

- Pico runtime integration.
- KRL capability implementation.
- Ruleset composition.
- Ruleset installation.
- Pico instance provisioning.
- Runtime identity resolution.
- Communication channel configuration.
- Persistent state lifecycle management.
- Runtime inspection.
- Desired-state reconciliation.
- Integration with Wrangler where supported.

### 10.1 Pico Engine

The existing Pico Engine should be adopted rather than
reimplemented.

### 10.2 KRL Composition Engine

A specialized KRL Composition Engine could translate
compatible Brick compositions into complete rulesets.

Its responsibilities may include:

- Structural validation.
- Dependency resolution.
- Naming conflict detection.
- State ownership validation.
- Ruleset generation.
- Compilation and testing.

Existing KRL tooling should be evaluated before
introducing custom composition mechanisms.

### 10.3 Pico Adapter

The Pico Adapter should translate Open Engineering
runtime realization contracts into operations supported
by the Pico Engine and Wrangler.

```mermaid
flowchart LR
    A[Open Engineering Assembly]
    PA[Pico Adapter]
    W[Wrangler]
    PE[Pico Engine]

    A --> PA
    PA --> W
    W --> PE
```

The exact interaction between the Adapter, Wrangler
and Pico Engine must be validated against the selected
runtime version.

---

## 11. Positioning the Pico within Open Engineering Ecosystem

Open Engineering Ecosystem should establish the
technology-independent ontology.

The proposed ontology distinguishes:

### Composition Concepts

- Brick.
- Capsule.
- Assembly.
- Product.
- Binding.

### Production Concepts

- Factory.
- Artifact.
- Release.
- Version.
- Lockfile.

### Realization Concepts

- Runtime.
- Runtime Realization.
- Instance.
- Configuration.
- Deployment.
- Lifecycle.

### Execution Concepts

- Engine.
- Adapter.
- Event.
- Query.
- State.
- Communication Channel.

Pico belongs to the realization and execution dimensions
of the ontology.

It represents a specific kind of persistent computational
instance.

```mermaid
flowchart TD
    OE[Open Engineering Ecosystem]

    OE --> C[Composition]
    OE --> P[Production]
    OE --> R[Realization]
    OE --> E[Execution]

    C --> B[Brick]
    C --> CA[Capsule]
    C --> A[Assembly]
    C --> PR[Product]

    P --> F[Factory]
    P --> AR[Artifact]
    P --> RE[Release]

    R --> RD[Runtime Realization]
    R --> I[Instance]
    I --> PI[Pico]

    E --> EN[Engine]
    E --> AD[Adapter]
    E --> BI[Communication Binding]

    A -. Realized as .-> PI
    EN -. Executes .-> PI
```

This allows additional runtime technologies to be
introduced without changing the fundamental composition
hierarchy.

---

## 12. Positioning the Pico within Open Engineering Academy

Open Engineering Academy should teach the distinction
between:

- Composition.
- Production.
- Instantiation.
- Execution.
- Communication.
- Persistence.

These concepts are related but should not be treated
as interchangeable.

### 12.1 Learning Objectives

After completing the learning module, a participant
should be able to:

1. Explain the four Open Engineering composition levels.

2. Distinguish an Assembly definition from an instance.

3. Explain the role of a Factory.

4. Explain the role of an Engine.

5. Explain the role of a runtime Adapter.

6. Position a Pico within the composition landscape.

7. Explain why a Pico is not a fifth composition level.

8. Demonstrate multiple instances of the same Assembly.

9. Explain independent identity and persistent state.

10. Demonstrate communication between Pico instances.

11. Explain the relationship between reuse and
    economies of scope.

### 12.2 Teaching Narrative

The educational narrative should progress from
something tangible to something computational.

First, the participant assembles physical Bricks,
Capsules, Assemblies and Products.

Next, the participant learns that the resulting
composition represents a definition.

Finally, the participant activates a runtime
representation of that definition.

The participant then observes how independently
instantiated entities maintain state and communicate.

### 12.3 Suggested Learning Modules

| Module | Subject |
|---|---|
| 1 | Bricks, Capsules, Assemblies and Products |
| 2 | Factories and reusable artifacts |
| 3 | Definitions versus instances |
| 4 | Engines and runtime realization |
| 5 | Introduction to Persistent Compute Objects |
| 6 | KRL rules and rulesets |
| 7 | Communication and Bindings |
| 8 | Hello Pico by Assembly |
| 9 | Multiple independent Pico instances |
| 10 | Digital twins and cross-Product reuse |

---

## 13. Open Engineering Material Conventions

The Pico can be introduced into the existing physical
demonstrator without introducing a new composition
object.

The established Material Conventions are retained.

| Material | Meaning |
|---|---|
| Acrylic | Domain composition |
| Wood | Knowledge |
| Metal | Computational infrastructure |
| Copper | Bindings |
| Liquid | Data |

The established physical representations are:

| Concept | Physical representation |
|---|---|
| Brick | Transparent acrylic building brick |
| Capsule | Transparent acrylic sphere |
| Assembly | Transparent rack of Capsules |
| Product | Collection of Assembly racks |
| Factory | Cookie cutter |
| Engine | Servo |

### 13.1 Physical Representation of a Pico

A Pico could be represented as an acrylic Assembly
placed on a metal execution platform.

The execution platform represents the computational
infrastructure.

A green indicator light could indicate that the
Assembly has been instantiated and is operational.

Copper connections represent communication Bindings
between independently operating entities.

Liquid represents events, messages and persistent
information.

Wooden elements represent associated knowledge,
documentation and specifications.

### 13.2 Proposed Physical Demonstrator

```text
              ACRYLIC ASSEMBLY
       +---------------------------+
       |                           |
       |    ( O ) ( O ) ( O )      |
       |                           |
       |      Ruleset Capsules     |
       +---------------------------+
                    |
                    | Runtime realization
                    v
       +---------------------------+
       |    METAL EXECUTION BASE   |
       |                           |
       |    [Servo]      [LED]     |
       |                           |
       |        Pico Engine        |
       +---------------------------+
                    |
                    +------ Copper Binding
```

The servo represents an Engine in accordance with
the established Material Conventions.

The metal execution platform and green indicator
light are proposed additions to the physical
demonstrator.

They do not introduce a new composition level.

The execution platform is a metaphor: a single
physical or virtual Pico Engine may execute multiple
Picos. Each Pico does not require its own dedicated
hardware platform.

### 13.3 Physical and Computational Mapping

| Physical representation | Computational interpretation |
|---|---|
| Acrylic Brick | Reusable behavioural construct |
| Acrylic Capsule | KRL ruleset capability |
| Acrylic Assembly rack | Assembly definition |
| Metal execution platform | Runtime infrastructure |
| Servo | Engine |
| Green indicator light | Operational status |
| Copper connection | Communication Binding |
| Liquid | State and event data |
| Activated Assembly representation | Pico instance |
| Collection of activated Assemblies | Running Product |

---

## 14. Academy Demonstration — Bringing an Assembly to Life

The following demonstration could be developed for
Open Engineering Academy.

### Step 1 — Introduce a Brick

Present a transparent acrylic Brick.

Explain that the Brick represents a reusable unit
of behaviour.

Example:

Register Evidence.

### Step 2 — Compose a Capsule

Place several Bricks inside a transparent acrylic
Capsule.

Explain that the Capsule represents a coherent
capability.

Example:

Evidence Management.

### Step 3 — Compose an Assembly

Place several Capsules into a transparent acrylic
rack.

Example:

- Identity.
- Memory.
- Evidence Management.
- Communication.

Explain that the rack represents the definition
of a Detective Assembly.

### Step 4 — Introduce the Engine

Present the metal execution platform and servo.

Explain that the Engine executes behaviour but
does not define the domain composition.

### Step 5 — Instantiate the Assembly

Place the Assembly representation onto the execution
platform.

Activate the indicator light.

Explain that the Assembly definition now has an
operational runtime representation.

This runtime representation is the Detective Pico.

### Step 6 — Introduce a Second Instance

Present a second representation of the same
Detective Assembly definition.

Activate it independently.

Explain that both instances originate from the
same reusable definition.

However, each possesses its own identity and
persistent state.

### Step 7 — Establish Communication

Connect the two activated Assembly representations
through a copper Binding.

Explain that independently operating entities can
communicate through explicitly defined contracts.

### Step 8 — Compose a Product

Combine several activated Assembly representations.

Example:

- Detective Pico.
- Evidence Pico.
- Verdict Pico.
- Recommendation Pico.

Explain that these entities collaborate to deliver
the Code Smell Detective Product.

### Step 9 — Demonstrate Reuse

Introduce another Product that uses an existing
Assembly or Capsule definition.

Explain that reuse does not require transferring
the persistent state of an existing instance.

A new instance can be created from the same
reusable definition.

### Step 10 — Demonstrate Persistence

Use the computational Hello Pico example to:

1. Send an event to a Pico.
2. Update its persistent state.
3. Restart the runtime.
4. Retrieve the retained state.

The physical demonstrator illustrates the concept.

The computational demonstration verifies the
actual runtime behaviour.

---

## 15. Example — Code Smell Detective

The Code Smell Detective Product could be composed
of multiple Pico-based entities.

```mermaid
flowchart TD
    subgraph Product[Code Smell Detective Product]
        D[Detective Pico]
        E[Evidence Pico]
        V[Verdict Pico]
        R[Recommendation Pico]
        N[Narrator Pico]

        D -->|Evidence collected| E
        E -->|Evidence available| V
        V -->|Verdict established| R
        R -->|Recommendation available| N
    end
```

### Composition Mapping

| Level | Example |
|---|---|
| Brick | Register Evidence Rule |
| Capsule | Evidence Management |
| Assembly | Evidence Entity |
| Pico | Evidence Entity Instance |
| Product | Code Smell Detective |

Each Pico may have independent responsibilities
and persistent state.

The proposed entity boundaries are illustrative.

The final granularity should be determined through
domain analysis and operational validation.

---

## 16. Example — Agility Game Digital Twins

Agility Game provides an interesting application
of the proposed distinction between reusable
Assembly definitions and persistent Pico instances.

### 16.1 Reusable Assembly Definitions

- Organization Assembly.
- Space Assembly.
- Player Assembly.
- Opportunity Assembly.
- Project Assembly.
- Knowledge Assembly.

### 16.2 Independent Product Instances

The same Assembly definitions could be reused to
assemble separate Agility Game Products for
different organizations.

```mermaid
flowchart TD
    subgraph Definitions[Reusable Assembly Definitions]
        O[Organization Assembly]
        S[Space Assembly]
        P[Player Assembly]
        OP[Opportunity Assembly]
    end

    subgraph A[ASML Agility Game]
        OA[Organization Pico A]
        SA[Space Pico A]
        PA[Player Pico A]
        OPA[Opportunity Pico A]
    end

    subgraph B[Enexis Agility Game]
        OB[Organization Pico B]
        SB[Space Pico B]
        PB[Player Pico B]
        OPB[Opportunity Pico B]
    end

    O --> OA
    O --> OB

    S --> SA
    S --> SB

    P --> PA
    P --> PB

    OP --> OPA
    OP --> OPB
```

Both Products could reuse the same Assembly
definitions while maintaining independent
organizational information and relationships.

### 16.3 Digital Twin Isolation

The runtime implementation must ensure appropriate
isolation between organizational Product instances.

Independent Pico identities alone do not guarantee
complete tenant isolation.

Additional security, authorization, storage and
operational controls may be required.

### 16.4 Benefits

The proposed approach could support:

- Reusable organizational models.
- Independent organizational instances.
- Persistent opportunity management.
- Knowledge management.
- Event-driven notifications.
- Incremental capability expansion.
- Reusable Product assembly.
- Reduced duplication.

The ASML and Enexis examples are illustrative
architectural scenarios, not descriptions of their
actual internal systems.

---

## 17. Example — PixStars

A Character Assembly could define the capabilities
required by a narrative character.

Candidate Capsules include:

- Identity.
- Memory.
- Personality.
- Motivation.
- Relationships.
- Communication.
- Narrative State.

A Character Pico could provide a persistent runtime
representation of that character.

```mermaid
flowchart TD
    C[Character Assembly]

    C --> A[Axel Pico]
    C --> W[Walt Pico]
    C --> L[A.I. Lamp Pico]

    A <-->|Narrative Events| W
    W <-->|Narrative Events| L
    L <-->|Narrative Events| A
```

The characters could share generic capabilities
while maintaining independent narrative state.

This could support interactive storytelling,
persistent character relationships and narrative
simulations.

---

## 18. Example — Animatronix

A Robot Assembly could define the capabilities
required by an animatronic entity.

Candidate Capsules include:

- Identity.
- Memory.
- Observation.
- Decision.
- Communication.
- Motion Coordination.
- Hardware Integration.

A Robot Pico could provide persistent behavioural
coordination.

```mermaid
flowchart TD
    S[Sensor]
    SP[Sensor Pico]
    RP[Robot Pico]
    AP[Actuator Pico]
    HC[Hardware Controller]
    A[Physical Actuator]

    S --> SP
    SP -->|Observation| RP
    RP -->|Requested action| AP
    AP --> HC
    HC --> A
```

The Pico coordinates persistent behaviour.

Dedicated hardware controllers remain responsible
for timing-critical and safety-critical physical
operations.

The Pico Engine should not be assumed to provide
hard real-time control guarantees.

---

## 19. Factories, Engines and Instances

The distinction between Factories and Engines
becomes particularly important when explaining
the Pico.

### 19.1 Factory

A Factory produces reusable artifacts.

Examples include:

- Brick artifacts.
- Capsule artifacts.
- Assembly definitions.
- Product definitions.
- Generated KRL rulesets.

### 19.2 Assembly Engine

The Assembly Engine resolves and validates
compositions.

It determines which artifacts are required to
realize a particular definition.

### 19.3 Runtime Adapter

The Runtime Adapter translates a resolved
composition into technology-specific runtime
operations.

### 19.4 Pico Engine

The Pico Engine executes Pico behaviour and
provides the associated runtime infrastructure.

### 19.5 Pico Instance

The Pico instance is the operational entity
executed through that infrastructure.

```mermaid
flowchart LR
    F[Factory]
    A[Reusable Artifact]
    AE[Assembly Engine]
    RC[Resolved Composition]
    PA[Pico Adapter]
    PE[Pico Engine]
    PI[Pico Instance]

    F --> A
    A --> AE
    AE --> RC
    RC --> PA
    PA --> PE
    PE --> PI
```

A Factory is not an Engine.

An Engine is not an Assembly.

A Pico is not a Factory or Engine.

Each has a distinct architectural responsibility.

---

## 20. Economies of Scope

The proposed distinction introduces two complementary
forms of reuse.

### 20.1 Composition Reuse

Existing Bricks, Capsules and Assemblies can be
reused when composing new Products.

### 20.2 Instantiation Reuse

An existing Assembly definition can be instantiated
multiple times without recreating its implementation.

```mermaid
flowchart TD
    C1[Identity Capsule]
    C2[Memory Capsule]
    C3[Communication Capsule]

    C1 --> A1[Organization Assembly]
    C2 --> A1
    C3 --> A1

    C1 --> A2[Character Assembly]
    C2 --> A2
    C3 --> A2

    A1 --> P1[Organization Pico A]
    A1 --> P2[Organization Pico B]
    A1 --> P3[Organization Pico C]

    A2 --> P4[Character Pico A]
    A2 --> P5[Character Pico B]
```

### 20.3 Illustrative Example

Suppose an Organization Assembly requires six
Capsules.

Suppose that ten organizations require independent
runtime representations.

Without reusable definitions, ten separate entity
implementations might be developed.

With reusable composition and instantiation:

| Metric | Quantity |
|---|---:|
| Unique Capsule definitions | 6 |
| Unique Assembly definitions | 1 |
| Runtime Pico instances | 10 |

The implementation is reused.

The runtime state is independent.

This does not eliminate the cost of operating
ten instances, but it can reduce the need for
duplicate implementations.

### 20.4 Efficiency Dimensions

Open Engineering Efficiency could distinguish:

- Artifact reuse.
- Capability reuse.
- Assembly reuse.
- Runtime realization reuse.
- Instance provisioning effort.
- Runtime operational costs.
- Cross-Product integration effort.

The resulting measurements should distinguish
actual engineering savings from theoretical
reuse potential.

---

## 21. Repository Responsibilities

### 21.1 Open Engineering Ecosystem

Repository:

https://github.com/open-engineering-ecosystem

Responsibilities:

- Establish the overarching ontology.
- Define composition concepts.
- Define realization concepts.
- Establish terminology.
- Record ecosystem-wide architectural decisions.

### 21.2 Open Engineering Academy

Repository:

https://github.com/open-engineering-academy

Responsibilities:

- Develop learning modules.
- Develop physical demonstrators.
- Explain definitions versus instances.
- Teach composition and runtime realization.
- Develop practical Pico exercises.
- Demonstrate economies of scope.

### 21.3 Open Engineering Assemblies

Repository:

https://github.com/open-engineering-assemblies

Responsibilities:

- Define Assembly concepts.
- Define Assembly specifications.
- Define composition contracts.
- Evaluate runtime realization contracts.
- Establish technology-independent schemas.

### 21.4 Open Engineering Assembly

Repository:

https://github.com/open-engineering-assembly

Responsibilities:

- Implement Assembly resolution.
- Implement dependency validation.
- Implement composition validation.
- Implement lockfile generation.
- Support runtime realization interfaces.
- Remain independent of concrete runtime
  implementations where practical.

### 21.5 Open Engineering Picos

Repository:

https://github.com/open-engineering-picos

Responsibilities:

- Define Pico-specific concepts.
- Define Pico realization specifications.
- Define Pico-specific contracts.
- Define compatibility requirements.

### 21.6 Open Engineering Pico

Repository:

https://github.com/open-engineering-pico

Responsibilities:

- Implement Pico runtime integration.
- Implement Pico Adapters.
- Implement KRL composition capabilities where
  required.
- Provision Pico instances.
- Manage Pico runtime lifecycles.
- Validate runtime compatibility.

### 21.7 Open Engineering Rules

Repository:

https://github.com/open-engineering-rules/source

Responsibilities:

- Define rules and ruleset contracts.
- Define behavioural specifications.
- Establish rule composition conventions.

### 21.8 Open Engineering Rule

Repository:

https://github.com/open-engineering-rule/source

Responsibilities:

- Implement reusable rules.
- Implement reusable rulesets.
- Provide versioned behavioural artifacts.

These repository responsibilities are proposals
that must be reconciled with existing repository
contents and established contracts.

---

## 22. Rule of Existing Gravity

Before introducing additional concepts, repositories,
Factories, Engines or Adapters, the existing Open
Engineering landscape must be investigated.

In particular, determine whether existing components
already provide:

- Runtime realization contracts.
- Instance lifecycle contracts.
- Deployment definitions.
- Dependency resolution.
- Adapter interfaces.
- Artifact validation.
- Desired-state reconciliation.
- Persistent state abstractions.

The proposed RuntimeRealization and AssemblyInstance
resource kinds should not be introduced if equivalent
concepts already exist.

Prefer:

1. Reuse.
2. Adaptation.
3. Extension.
4. New implementation only when necessary.

The objective is to increase reuse without
unnecessarily increasing architectural complexity.

---

## 23. Minimum Viable Product

The proposed architecture should be validated through
a small practical example.

### 23.1 Hello Pico by Assembly

| Concept | MVP component |
|---|---|
| Brick | Greeting Rule |
| Capsule | Greeting Ruleset |
| Assembly | Greeter |
| Product | Hello Pico |
| Runtime Realization | Greeter Pico |
| Instance A | Greeter A |
| Instance B | Greeter B |
| Engine | Pico Engine |
| Adapter | Pico Adapter |
| Binding | Greeting Event Contract |

```mermaid
flowchart TD
    B[Greeting Rule Brick]
    C[Greeting Ruleset Capsule]
    A[Greeter Assembly]
    R[Greeter Pico Realization]

    B --> C
    C --> A
    A --> R

    R --> P1[Greeter Pico A]
    R --> P2[Greeter Pico B]

    P1 --> S1[Greeting Count A]
    P2 --> S2[Greeting Count B]
```

### 23.2 Demonstration Scenario

1. Define the Greeting Rule Brick.

2. Compose the Greeting Ruleset Capsule.

3. Define the Greeter Assembly.

4. Define its Pico runtime realization.

5. Instantiate Greeter Pico A.

6. Instantiate Greeter Pico B.

7. Send three greeting events to Greeter Pico A.

8. Send one greeting event to Greeter Pico B.

9. Query both Pico instances.

10. Verify that their greeting counts are independent.

11. Restart the runtime.

12. Verify that their persistent state is retained.

13. Establish an authorized communication Binding
    between the instances.

14. Demonstrate event-driven communication.

### 23.3 Expected Result

| Instance | Shared definition | Greeting count |
|---|---|---:|
| Greeter Pico A | Greeter Assembly | 3 |
| Greeter Pico B | Greeter Assembly | 1 |

The expected result demonstrates:

- Reusable composition.
- Independent instantiation.
- Independent runtime identity.
- Independent persistent state.
- Event-driven behaviour.

These are proposed acceptance criteria, not results
from an already executed implementation.

### 23.4 Academy Deliverables

The MVP should produce:

- A learning module.
- A physical demonstrator.
- An architecture diagram.
- A working computational example.
- Reusable manifests.
- Automated acceptance tests.
- A recorded demonstration.
- An explanation of the underlying concepts.

---

## 24. Proposed Implementation Roadmap

### Phase 0 — Ontology Audit

Responsible domain:

Open Engineering Ecosystem.

Activities:

- Audit existing composition terminology.
- Audit existing realization terminology.
- Identify overlapping concepts.
- Establish the position of the Pico.
- Record the architectural decision.

### Phase 1 — Assembly Contracts

Responsible domains:

Open Engineering Assemblies and Open Engineering Assembly.

Activities:

- Review existing Assembly contracts.
- Establish definition-versus-instance semantics.
- Evaluate runtime realization interfaces.
- Establish compatibility requirements.

### Phase 2 — Pico Integration

Responsible domain:

Open Engineering Pico.

Activities:

- Establish the Pico Engine environment.
- Verify Wrangler capabilities.
- Implement minimal runtime integration.
- Implement Hello Pico by Assembly.
- Validate independent instances and persistence.

### Phase 3 — Educational Demonstrator

Responsible domain:

Open Engineering Academy.

Activities:

- Extend the acrylic demonstrator.
- Introduce the metal execution platform.
- Introduce the runtime status indicator.
- Demonstrate copper communication Bindings.
- Develop practical exercises.

### Phase 4 — Domain Adoption

Participating domains:

- Code Smell Detective.
- Agility Game.
- PixStars.
- Animatronix.
- Open Engineering Architecture.

Activities:

- Select suitable persistent domain entities.
- Reuse existing Assembly definitions.
- Introduce Pico realizations where appropriate.
- Measure implementation and operational effort.

### Phase 5 — Efficiency Evaluation

Responsible domain:

Open Engineering Efficiency.

Activities:

- Measure artifact reuse.
- Measure Assembly reuse.
- Measure instance provisioning effort.
- Measure integration effort.
- Measure runtime operational costs.
- Evaluate achieved economies of scope.

---

## 25. Proposed Architectural Decisions

| ADR | Proposed decision |
|---|---|
| ADR-001 | Retain the four composition levels |
| ADR-002 | Distinguish composition from realization |
| ADR-003 | Position Pico as an Assembly runtime instance |
| ADR-004 | Keep Assembly definitions technology-independent where practical |
| ADR-005 | Support multiple runtime realizations |
| ADR-006 | Adopt the existing Pico Engine |
| ADR-007 | Integrate through a Pico Adapter |
| ADR-008 | Distinguish reusable definitions from persistent state |
| ADR-009 | Reuse existing Core Factories and Engines |
| ADR-010 | Extend the Academy physical demonstrator |
| ADR-011 | Validate the ontology through Hello Pico by Assembly |
| ADR-012 | Measure composition and instantiation reuse independently |

These decisions remain proposed until reviewed
and accepted.

---

## 26. Risks and Considerations

| Risk | Mitigation |
|---|---|
| Treating Pico as a fifth composition level | Maintain separate composition and realization dimensions |
| Coupling Assembly definitions to KRL | Introduce explicit realization contracts |
| Assuming every Assembly requires a Pico | Evaluate runtime requirements individually |
| Duplicating existing contracts | Apply the Rule of Existing Gravity |
| Confusing Factory and Engine responsibilities | Establish explicit responsibility boundaries |
| Confusing persistent state with reusable artifacts | Separate definitions from instances |
| Excessive numbers of Picos | Evaluate appropriate entity boundaries |
| State loss during upgrades | Introduce migration and recovery policies |
| Unauthorized communication | Apply channel authorization and access controls |
| Assuming complete tenant isolation | Validate isolation independently |
| Overstating efficiency gains | Measure actual engineering and operational effort |
| Misleading physical metaphors | Explain the limits of each analogy |

---

## 27. Proposed Glossary

### Brick

A reusable building block at an appropriate level
of granularity.

### Capsule

A composition of Bricks providing a coherent
capability.

### Assembly

A composition of Capsules defining a coherent
entity, subsystem or functional unit.

### Product

A composition of Assemblies delivering a complete
solution or experience.

### Binding

An explicitly defined relationship connecting
independently composed entities or components.

### Factory

A component responsible for producing reusable
artifacts.

### Engine

A component responsible for executing a defined
computational capability.

### Runtime

An execution environment providing the services
required to operate computational instances.

### Runtime Realization

A technology-specific implementation of a reusable
definition.

### Instance

An individual realization of a reusable definition,
potentially possessing independent identity,
configuration, state and lifecycle.

### Pico

A Persistent Compute Object providing a persistent,
event-driven computational entity.

Within the proposed Open Engineering ontology,
a Pico is positioned as a runtime instance of an
Assembly realized through the Pico Engine.

### Pico Engine

The execution environment responsible for operating
Picos and their installed KRL rulesets.

### Pico Adapter

An integration component translating Open
Engineering realization contracts into operations
supported by the Pico runtime.

### Digital Twin

A digital representation of an entity or system,
maintained for a defined purpose and potentially
updated through observations or events.

A Pico can support the implementation of a digital
twin, but a Pico is not automatically a digital
twin.

---

## 28. Validation Requirements

The proposed ontology must be validated against:

- Existing Open Engineering definitions.
- Existing Assembly contracts.
- Existing Factory and Engine implementations.
- Existing Adapter contracts.
- KRL language capabilities.
- Pico Engine capabilities.
- Wrangler capabilities.
- Persistent state semantics.
- Runtime lifecycle behaviour.
- Communication and security requirements.

The YAML resource kinds and repository
responsibilities introduced in this memo are
illustrative architectural proposals.

They have not yet been validated against the
current Open Engineering repository contents.

The Pico runtime examples have not yet been
executed as part of this proposal.

The proposed physical execution platform and
status indicator are educational design proposals.

They should be evaluated through the Academy
demonstrator before being adopted as established
Material Conventions.

---

## 29. Conclusion

The introduction of the Pico does not require
a change to the fundamental Open Engineering
composition hierarchy.

Instead, it makes an important distinction
explicit:

> Composition describes what an entity consists of.
>
> Realization describes how that entity operates.

Bricks, Capsules, Assemblies and Products describe
reusable compositions.

Factories produce their artifacts.

Assembly Engines resolve their compositions.

Runtime Adapters connect those compositions to
execution environments.

Picos provide one possible persistent, event-driven
runtime realization of Assembly definitions.

This allows the same Assembly definition to be
instantiated multiple times, potentially across
different Products, while maintaining independent
runtime identities and persistent state.

For Open Engineering Ecosystem, this establishes
a coherent ontological position.

For Open Engineering Assembly, this introduces
an explicit distinction between composition and
instantiation.

For Open Engineering Pico, this establishes
a clear runtime integration responsibility.

For Open Engineering Academy, this provides
a tangible way to teach the transition from
reusable definitions to operational entities.

The recommended next step is to validate the
proposed architecture through Hello Pico by
Assembly and its accompanying physical
demonstrator.

---

## 30. The Open Engineering Composition Narrative

> A Brick is a building block.
>
> A Capsule is a capability.
>
> An Assembly is a composition of capabilities.
>
> A Product is a composition of Assemblies.
>
> A Factory produces reusable artifacts.
>
> An Engine executes computational capabilities.
>
> A Binding connects independently operating entities.
>
> A Pico brings an Assembly to life.

---

## 31. References

### 31.1 Primary Open Engineering Domains

- [Open Engineering Ecosystem](https://github.com/open-engineering-ecosystem)

- [Open Engineering Academy](https://github.com/open-engineering-academy)

- [Open Engineering Assemblies](https://github.com/open-engineering-assemblies)

- [Open Engineering Assembly](https://github.com/open-engineering-assembly)

- [Open Engineering Picos](https://github.com/open-engineering-picos)

- [Open Engineering Pico](https://github.com/open-engineering-pico)

- [Open Engineering Pico — Source](https://github.com/open-engineering-pico/source)

### 31.2 Supporting Open Engineering Domains

- [Open Engineering Brick](https://github.com/open-engineering-brick)

- [Open Engineering Capsule](https://github.com/open-engineering-capsule)

- [Open Engineering Product](https://github.com/open-engineering-product)

- [Open Engineering Factory](https://github.com/open-engineering-factory)

- [Open Engineering Engine](https://github.com/open-engineering-engine)

- [Open Engineering Rules](https://github.com/open-engineering-rules/source)

- [Open Engineering Rule](https://github.com/open-engineering-rule/source)

- [Open Engineering Conventions](https://github.com/open-engineering-conventions)

- [Open Engineering Pico Conventions](https://github.com/open-engineering-conventions/pico-conventions)

- [Open Engineering Efficiency](https://github.com/open-engineering-efficiency)

- [Open Engineering Architecture](https://github.com/open-engineering-architecture)

- [Open Engineering Artificial Intelligence](https://github.com/open-engineering-ai)

- [Open Engineering Narrator](https://github.com/open-engineering-narrator)

### 31.3 Pico and KRL

- [Pico — Vrije Universiteit Brussel](https://pico.vub.ac.be/)

- [Picolab — GitHub Organization](https://github.com/Picolab)

- [Pico Engine — Source Repository](https://github.com/Picolab/pico-engine)

- [KRL Compiler](https://github.com/Picolab/krl-compiler)

- [Picolabs Documentation](https://picolabs.atlassian.net/wiki/spaces/docs/overview)

- [Persistent Compute Objects](https://picolabs.atlassian.net/wiki/spaces/docs/pages/1189992/Persistent+Compute+Objects)

- [KRL Grammar](https://picolabs.atlassian.net/wiki/spaces/docs/pages/223117313/Grammar)

### 31.4 Candidate Product Domains

- [Agility Games](https://github.com/agility-games)

- [PixStars Brick](https://github.com/pixstars-brick/source)

- [PixStars Capsule](https://github.com/pixstars-capsule/source)

- [Animatronix Ecosystem](https://github.com/animatronix-ecosystem)

- [Snowy Owl Ecosystem](https://github.com/snowy-owl-ecosystem)

- [A.I. Lamp Ecosystem](https://github.com/a-i-lamp-ecosystem)

- [Life Ecosystem](https://github.com/life-ecosystem)

### 31.5 Composition and Object Modelling

- [TypeScript — Classes](https://www.typescriptlang.org/docs/handbook/2/classes.html)

- [Martin Fowler — Inversion of Control Containers and the Dependency Injection Pattern](https://martinfowler.com/articles/injection.html)

- [Martin Fowler — Domain Model](https://martinfowler.com/eaaCatalog/domainModel.html)

- [Domain-Driven Design Reference](https://www.domainlanguage.com/ddd/reference/)

### 31.6 Event-Driven Architecture

- [Enterprise Integration Patterns](https://www.enterpriseintegrationpatterns.com/)

- [Martin Fowler — What do you mean by Event-Driven?](https://martinfowler.com/articles/201701-event-driven.html)

- [Martin Fowler — Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html)

- [CloudEvents](https://cloudevents.io/)

- [AsyncAPI](https://www.asyncapi.com/)

### 31.7 Architecture and Runtime Technologies

- [Architecture Decision Records](https://adr.github.io/)

- [LikeC4](https://likec4.dev/)

- [Kubernetes — Objects](https://kubernetes.io/docs/concepts/overview/working-with-objects/)

- [Crossplane](https://www.crossplane.io/)

- [FluxCD](https://fluxcd.io/)

- [JSON Schema](https://json-schema.org/)

- [Semantic Versioning](https://semver.org/)

- [OpenTelemetry](https://opentelemetry.io/)

### 31.8 Educational Foundations

- [Constructionism — Seymour Papert and Idit Harel](https://www.papert.org/articles/SituatingConstructionism.html)

- [The LEGO Foundation — Learning Through Play](https://learningthroughplay.com/)

- [MIT OpenCourseWare](https://ocw.mit.edu/)

---

## 32. Document Distribution

This memo is intended to be shared across the
following Open Engineering domains.

| Domain | Purpose of distribution |
|---|---|
| Open Engineering Ecosystem | Ontological alignment |
| Open Engineering Academy | Educational alignment |
| Open Engineering Assembly | Architectural alignment |
| Open Engineering Pico | Implementation alignment |

To avoid documentation drift, Open Engineering
Ecosystem should preferably maintain the canonical
version.

The other domains should reference that canonical
version or maintain explicitly versioned copies.

Domain-specific implementation documents and learning
materials may extend this memo without redefining
its fundamental terminology.

---

## 33. Document History

| Version | Date | Description |
|---|---|---|
| 1.0.0 | 2026-12-15 | Initial proposal positioning the Pico within the Open Engineering composition and realization landscape |

---

*Open Engineering — Assemble capabilities.
Instantiate entities. Connect behaviour.*

*Open Engineering Academy — Learn by assembling.*

*Open Engineering Assembly — Compose once.
Realize many times.*

*Open Engineering Pico — Bring Assemblies to life.*
