---
title: "System Design by Assembly — Integrating DesignGurus into Open Engineering Academy"
date: 2026-12-19
status: proposed
type: memo
domain: Open Engineering Academy
repository: https://github.com/open-engineering-academy
tags:
  - education
  - designgurus
  - system-design
  - architecture
  - design-patterns
  - bricks
  - capsules
  - assemblies
  - products
  - learning-kits
  - likec4
  - reuse
---

# Memo 30: System Design by Assembly

## 1. Executive Summary

Open Engineering Academy shall investigate the adoption of DesignGurus as an external educational knowledge provider for software engineering, system design, architectural thinking and pattern-based problem-solving.

- Website: https://www.designgurus.io/

Rather than recreating established educational content, Open Engineering Academy shall complement existing educational resources with its own methodology for understanding, implementing, assembling, documenting and reusing engineering capabilities.

This follows the Open Engineering Rule of Existing Gravity:

> Where a suitable capability already exists, gravitate towards it rather than recreate it.

DesignGurus provides educational knowledge.

Open Engineering Academy transforms educational knowledge into practical engineering capabilities.

Open Engineering Ecosystem provides the environment in which these capabilities can persist, evolve and be reused.

The proposed first course is:

**System Design by Assembly**

## 2. Vision

Traditional software engineering education frequently results in isolated exercises whose implementations are discarded after completion.

Open Engineering Academy proposes an alternative.

Every suitable learning exercise should have the potential to contribute a reusable engineering asset to the wider Open Engineering Ecosystem.

Students should not exclusively learn how to build software.

They should learn how to:

- Recognize engineering patterns.
- Understand existing capabilities.
- Discover reusable components.
- Evaluate architectural alternatives.
- Assemble solutions.
- Verify their behavior.
- Document architectural decisions.
- Contribute reusable capabilities back to the ecosystem.

The educational principle is:

> Learn the pattern. Understand the capability. Assemble the solution. Contribute it back.

## 3. Relationship with DesignGurus

DesignGurus provides educational resources covering subjects such as:

- System design fundamentals.
- Distributed systems.
- Advanced system design.
- Coding and algorithmic patterns.
- Object-oriented design.
- Engineering problem-solving.
- Technical communication.

These subjects align with the objectives of Open Engineering Academy.

The relationship shall initially be that of an external educational reference provider, not a formal commercial partnership.

| Responsibility | DesignGurus | Open Engineering Academy |
|---|---|---|
| Explain engineering concepts | Yes | Complementary |
| Introduce established patterns | Yes | Complementary |
| Teach system design | Yes | Assembly-oriented |
| Implement original practical labs | External curriculum | Yes |
| Model architectures with LikeC4 | Not assumed | Yes |
| Apply Open Engineering conventions | No | Yes |
| Produce reusable engineering assets | Not assumed | Yes |
| Provide physical learning kits | Not assumed | Proposed |
| Integrate with Open Engineering Ecosystem | No | Yes |

Open Engineering Academy shall reference relevant DesignGurus educational resources without reproducing proprietary course material.

## 4. Rule of Existing Gravity

The integration shall apply the Rule of Existing Gravity at multiple levels.

| Level | Reuse strategy |
|---|---|
| Knowledge | Reference established educational resources |
| Patterns | Adopt established engineering patterns |
| Software | Reuse existing implementations |
| Infrastructure | Reuse existing infrastructure capabilities |
| Education | Reuse existing Academy courses |
| Physical materials | Source existing commercially available components |
| Documentation | Reuse existing documentation conventions |

Open Engineering Academy should avoid unnecessary duplication of both educational content and engineering implementations.

## 5. Proposed Course

### 5.1 Course Identity

| Property | Value |
|---|---|
| Name | System Design by Assembly |
| Identifier | system-design-by-assembly |
| Organization | Open Engineering Academy |
| Proposed repository | https://github.com/open-engineering-academy/system-design-by-assembly |
| External knowledge provider | DesignGurus |
| Architecture modelling | LikeC4 |
| Implementation language | TypeScript, where appropriate |
| Infrastructure | Kubernetes and Crossplane, where appropriate |
| Methodology | Open Engineering seven-phase labs |
| Physical learning materials | Open Engineering Learning Kits |
| Outcomes | Reusable engineering assets |

The repository name and course structure are proposals and shall be validated against existing Academy conventions before implementation.

### 5.2 Learning Objectives

Upon completing the course, students should be able to:

1. Recognize common system design patterns.
2. Translate requirements into architectural capabilities.
3. Identify existing reusable engineering assets.
4. Distinguish Bricks, Capsules, Assemblies and Products.
5. Compose capabilities into working systems.
6. Model systems using LikeC4.
7. Evaluate architectural trade-offs.
8. Test functional and non-functional requirements.
9. Document architectural decisions.
10. Contribute reusable assets to the Open Engineering Ecosystem.

## 6. Open Engineering Composition Model

The course shall adopt the established Open Engineering composition hierarchy.

| Element | Responsibility | Illustrative example |
|---|---|---|
| Brick | Atomic engineering capability | Identifier generation |
| Capsule | Encapsulated reusable functionality | Caching capability |
| Assembly | Composition of capabilities | API Gateway |
| Product | Complete usable solution | URL Shortener |

The classification of a component shall depend on its responsibilities, boundaries, contracts and composition.

A particular technology shall not automatically be classified as a Brick, Capsule, Assembly or Product solely because of its name.

### 6.1 Relationship with Open Engineering Language

The composition model also aligns with Open Engineering Language.

| Engineering element | Language metaphor |
|---|---|
| Brick | Word |
| Capsule | Sentence |
| Assembly | Paragraph |
| Product | Chapter |

A system architecture can therefore be understood as a structured expression composed from an established engineering vocabulary.

Open Engineering Dictionary can provide definitions of the engineering elements and patterns used throughout the course.

## 7. Engineering Patterns as Reusable Assets

The course shall explore how established engineering patterns can be expressed through reusable Open Engineering capabilities.

| Pattern | Candidate composition |
|---|---|
| Identifier generation | Brick |
| Input validation | Brick |
| Hashing | Brick |
| Retry policy | Brick or Capsule |
| Rate limiting | Brick or Capsule |
| Caching | Capsule |
| Authentication | Capsule |
| Authorization | Capsule |
| Message publishing | Capsule |
| Event processing | Capsule |
| Circuit breaker | Capsule |
| Observability | Capsule or Assembly |
| API Gateway | Assembly |
| Event-driven processing pipeline | Assembly |
| Distributed application | Product |

These mappings are illustrative and shall be validated through architectural modelling.

Existing implementations shall be preferred over new implementations whenever they satisfy the required contracts.

## 8. Proposed Curriculum

### Module 1 — Thinking in Systems

Subjects:

- System boundaries.
- Requirements.
- Responsibilities.
- Relationships.
- Dependencies.
- Architectural constraints.
- Functional and non-functional requirements.

Practical outcome:

A documented system context model using LikeC4.

### Module 2 — Engineering Vocabulary

Subjects:

- Open Engineering Ontology.
- Open Engineering Elements.
- Open Engineering Dictionary.
- Open Engineering Language.
- Open Engineering Metaphor.
- Bricks, Capsules, Assemblies and Products.

Practical outcome:

A vocabulary of reusable system design capabilities.

### Module 3 — Atomic Capabilities

Subjects:

- Algorithms.
- Validation.
- Transformation.
- Serialization.
- Identifier generation.
- Error handling.

Practical outcome:

Discovery, evaluation or implementation of reusable Bricks.

### Module 4 — Encapsulated Capabilities

Subjects:

- Interfaces.
- Contracts.
- Dependency inversion.
- Adapters.
- Persistence.
- Caching.
- Authentication.
- Messaging.

Practical outcome:

Reusable Capsules with documented contracts.

### Module 5 — System Composition

Subjects:

- Service composition.
- API Gateways.
- Event-driven architectures.
- Communication patterns.
- Dependency management.
- Configuration-driven assembly.

Practical outcome:

Reusable Assemblies composed from existing capabilities.

### Module 6 — Distributed Systems

Subjects:

- Scalability.
- Availability.
- Consistency.
- Partition tolerance.
- Replication.
- Load balancing.
- Fault tolerance.
- Observability.

Practical outcome:

A distributed system architecture with documented trade-offs.

### Module 7 — Operational Systems

Subjects:

- Kubernetes.
- Crossplane.
- Infrastructure composition.
- Deployment.
- Monitoring.
- Operational feedback.
- Persistent compute objects, where applicable.

Practical outcome:

An operational Product assembled from reusable capabilities.

Existing Academy courses shall be referenced rather than duplicated.

### Module 8 — Engineering Efficiency

Subjects:

- Reuse.
- Economies of scale.
- Economies of scope.
- Assembly efficiency.
- Engineering effort.
- Asset discovery.
- Capability evolution.

Practical outcome:

An evaluation of the engineering effort required to assemble a new Product from existing assets.

## 9. Seven-Phase Academy Labs

Practical labs shall follow the existing Open Engineering Academy seven-phase learning methodology.

The methodology shall remain restricted to labs rather than being imposed on every theoretical lesson.

The existing canonical phase definitions shall be reused without introducing a competing methodology.

Each lab shall include:

- A problem statement.
- Learning objectives.
- References to external educational resources.
- Relevant existing Academy courses.
- Architectural requirements.
- Existing reusable assets.
- Implementation or assembly activities.
- Verification criteria.
- Architectural documentation.
- Evaluation of outcomes.
- Candidate contributions to the ecosystem.

LikeC4 shall be used to visualize relevant activities, architectural structures and outcomes.

## 10. Example Lab — URL Shortener

### 10.1 Objective

Assemble an operational URL shortening service using reusable engineering capabilities.

The lab shall be an original Open Engineering Academy implementation of a common system design problem.

### 10.2 Requirements

The Product shall support:

- Submission of a destination URL.
- Generation of a short identifier.
- Persistence of the identifier and destination.
- Resolution of the short identifier.
- Redirection to the destination.
- Validation of submitted URLs.
- Error handling.
- Configurable rate limiting.
- Operational observability.

Optional extensions may include:

- Expiration policies.
- Usage analytics.
- Distributed caching.
- Authentication.
- Abuse prevention.

### 10.3 Candidate Composition

```mermaid
flowchart TD
    Client[Client]

    subgraph Product[URL Shortener Product]
        Gateway[API Gateway Assembly]

        subgraph Shortening[URL Shortening Capsule]
            Validate[URL Validation Brick]
            Generate[Identifier Generation Brick]
        end

        subgraph Redirect[URL Resolution Capsule]
            Resolve[Identifier Resolution Brick]
        end

        Persistence[Persistence Capsule]
        Cache[Caching Capsule]
        RateLimit[Rate Limiting Capsule]
    end

    Client --> Gateway
    Gateway --> Shortening
    Gateway --> Redirect
    Gateway --> RateLimit
    Shortening --> Persistence
    Redirect --> Cache
    Redirect --> Persistence
```

The diagram represents a candidate architecture, not a mandatory implementation.

### 10.4 Assembly Manifest

The following YAML illustrates a possible composition manifest.

```yaml
kind: Product
name: url-shortener

assemblies:
  - ref: api-gateway

capsules:
  - ref: url-shortening
  - ref: url-resolution
  - ref: persistence
  - ref: caching
  - ref: rate-limiting

configuration:
  identifierLength: 8
  cachingEnabled: true
  rateLimitingEnabled: true
```

This example is conceptual.

The actual implementation shall use the canonical schemas established by Open Engineering Assembly and the relevant factories.

The referenced assets shall be discovered and verified before implementation. Their existence is not assumed by this memo.

### 10.5 Expected Deliverables

- LikeC4 architecture model.
- Product composition definition.
- Reusable capability references.
- Original implementation where necessary.
- Automated tests.
- Architectural Decision Records.
- Deployment instructions.
- Operational demonstration.
- Reuse assessment.
- Candidate ecosystem contributions.

## 11. Additional Candidate Labs

| Lab | Primary learning objective |
|---|---|
| URL Shortener | Capability composition |
| Rate Limiter | Resource protection |
| Notification Service | Event-driven communication |
| Distributed Cache | Performance and consistency |
| Message Processing Pipeline | Asynchronous processing |
| File Storage Service | Persistence and scalability |
| API Gateway | Service integration |
| Distributed Job Scheduler | Coordination and execution |
| Persistent Compute Object | Identity, state and lifecycle |
| Observability Platform | Operational feedback |

The Persistent Compute Object lab should reference the existing Open Engineering Academy Pico course.

Each lab shall prioritize the reuse of capabilities established in earlier labs.

## 12. Integration with Open Engineering Factories

Suitable reusable assets shall be submitted to the appropriate Open Engineering factories.

```mermaid
flowchart LR
    Knowledge[External Knowledge]
    Academy[Academy Lab]
    Discovery[Asset Discovery]
    Existing[Existing Capabilities]
    Missing[Missing Capabilities]
    Factory[Relevant Factory]
    Assembly[Product Assembly]
    Verify[Verification]
    Registry[Reusable Asset Registry]

    Knowledge --> Academy
    Academy --> Discovery
    Discovery --> Existing
    Discovery --> Missing
    Missing --> Factory
    Factory --> Assembly
    Existing --> Assembly
    Assembly --> Verify
    Verify --> Registry
    Registry --> Discovery
```

### 12.1 Factory Responsibilities

| Factory | Responsibility |
|---|---|
| Brick Factory | Produce reusable atomic capabilities |
| Capsule Factory | Produce encapsulated capabilities |
| Assembly Factory | Compose reusable capabilities |
| Product Factory | Produce complete usable solutions |

Students shall not recreate factory implementations for individual labs.

Existing factories and engines shall be reused.

### 12.2 Contribution Quality Gates

Not every student exercise should automatically become a canonical ecosystem asset.

Candidate contributions shall be evaluated for:

- Existing equivalent capabilities.
- Clear responsibilities.
- Stable contracts.
- Dependency boundaries.
- Test coverage.
- Documentation.
- Security.
- Licensing.
- Versioning.
- Reusability.
- Maintenance ownership.

Only suitable and reviewed assets shall be promoted into the shared ecosystem.

## 13. Physical Learning Kits

Open Engineering Academy should complement digital learning with physical engineering materials.

The proposed Open Engineering Learning Kits shall contain commercially sourced physical components representing the Open Engineering Material Ontology.

The Academy should not manufacture its own Bricks, Capsules or equivalent components when suitable existing products can be sourced.

This is another application of the Rule of Existing Gravity.

### 13.1 Material Representation

| Physical material | Engineering meaning |
|---|---|
| Transparent acrylic Brick | Atomic domain capability |
| Transparent acrylic Capsule | Encapsulated capability |
| Transparent acrylic rack | Assembly |
| Composition of racks | Product |
| Wood | Knowledge |
| Metal | Compute and infrastructure |
| Liquid | Data |
| Copper | Binding |

The established Open Engineering Material Conventions shall remain authoritative.

### 13.2 Learning Kit — Level 1

Name:

**System Design Learning Kit — Bricks**

Candidate contents:

- Transparent two-stud interlocking Bricks.
- Reusable capability labels.
- Engineering pattern cards.
- Printed exercise instructions.
- QR code linking to Academy resources.

Learning objective:

Understand atomic engineering capabilities and their composition.

### 13.3 Learning Kit — Level 2

Name:

**System Design Learning Kit — Capsules**

Candidate contents:

- Transparent acrylic Capsules.
- Suitable commercially available Bricks.
- Capability labels.
- Removable binding materials.
- Printed exercise instructions.
- QR code linking to Academy resources.

Learning objective:

Understand encapsulation, interfaces, responsibilities and dependencies.

### 13.4 Learning Kit — Level 3

Name:

**System Design Learning Kit — Assemblies**

Candidate contents:

- Transparent acrylic Capsules.
- Transparent racks or holders.
- Binding materials.
- Architecture exercise cards.
- Printed exercise instructions.
- QR code linking to Academy resources.

Learning objective:

Compose capabilities into complete system architectures.

### 13.5 Packaging

The learning materials may be distributed in branded Open Engineering cardboard boxes.

Existing Open Engineering packaging designs and Packly packaging services should be reused where appropriate.

- Supplier: https://www.pack.ly/

Each kit should have:

- A unique product identifier.
- A versioned bill of materials.
- A documented assembly configuration.
- Supplier references.
- Safety information.
- Appropriate packaging and product labelling.
- References to corresponding digital course materials.

Physical compatibility between sourced components shall be verified before a kit is offered for sale.

Commercial distribution shall be subject to applicable product safety, intellectual property, packaging and consumer protection requirements.

The kits shall not imply endorsement by DesignGurus or affiliation with LEGO.

## 14. Three Learning Environments

The Academy shall explore a learning experience spanning three complementary environments.

### Physical Environment

Students manipulate physical Bricks, Capsules and Assemblies to understand composition and relationships.

### Architectural Environment

Students express the same concepts through LikeC4 models, composition definitions and architectural documentation.

### Operational Environment

Students implement, assemble, deploy and operate the corresponding digital system.

```mermaid
flowchart TD
    Physical[Physical Model]
    Architecture[Architectural Model]
    Operational[Operational Product]
    Feedback[Engineering Feedback]

    Physical --> Architecture
    Architecture --> Operational
    Operational --> Feedback
    Feedback --> Architecture
    Architecture --> Physical
```

The three environments should describe the same underlying engineering concepts.

Physical components act as educational representations, not necessarily exact one-to-one representations of runtime infrastructure.

## 15. Open Engineering Efficiency

The curriculum shall demonstrate the cumulative benefits of reusable engineering assets.

Traditional isolated learning exercises frequently require students to implement similar capabilities repeatedly.

System Design by Assembly shall instead encourage students to reuse capabilities established by previous labs.

```mermaid
flowchart LR
    Learn[Learn]
    Discover[Discover]
    Assemble[Assemble]
    Verify[Verify]
    Contribute[Contribute]
    Reuse[Reuse]

    Learn --> Discover
    Discover --> Assemble
    Assemble --> Verify
    Verify --> Contribute
    Contribute --> Reuse
    Reuse --> Discover
```

This creates an educational feedback loop.

As the ecosystem expands, subsequent students may benefit from an increasingly comprehensive library of reusable capabilities.

The expected benefits include:

- Reduced implementation duplication.
- Faster experimentation.
- Improved consistency.
- Greater architectural visibility.
- Increased knowledge retention.
- Improved engineering efficiency.
- More opportunities for advanced learning.

These benefits shall be measured rather than assumed.

### 15.1 Suggested Metrics

| Metric | Purpose |
|---|---|
| Existing assets reused | Measure reuse |
| New assets introduced | Measure ecosystem expansion |
| Duplicate assets avoided | Measure reduced duplication |
| Time to first working Product | Measure assembly efficiency |
| Time to subsequent Product | Measure cumulative efficiency |
| Verification effort | Measure quality-related effort |
| Integration effort | Identify composition overhead |
| Reusable asset adoption | Measure practical ecosystem value |
| Student learning outcomes | Measure educational effectiveness |

The objective is not simply to maximize reuse.

The objective is to achieve appropriate reuse while preserving learning quality, architectural integrity and maintainability.

## 16. Knowledge Management

External educational resources should be represented as knowledge references within the Open Engineering Ecosystem.

A conceptual knowledge reference could contain:

```yaml
kind: KnowledgeReference
name: designgurus-system-design

provider:
  name: DesignGurus
  url: https://www.designgurus.io/

subjects:
  - system-design
  - distributed-systems
  - engineering-patterns

relationships:
  - type: informs
    target: system-design-by-assembly

rights:
  redistribution: not-assumed
  access: verify-per-resource
```

This example is illustrative and shall be aligned with existing Open Engineering Ontology and documentation schemas.

External knowledge references shall remain distinct from:

- Engineering capabilities.
- Executable implementations.
- Architecture models.
- Product compositions.
- Academy-owned educational materials.

## 17. Proposed Repository Structure

```text
system-design-by-assembly/
├── README.md
├── memo.md
├── course/
│   ├── introduction/
│   ├── systems-thinking/
│   ├── engineering-vocabulary/
│   ├── atomic-capabilities/
│   ├── encapsulated-capabilities/
│   ├── system-composition/
│   ├── distributed-systems/
│   ├── operational-systems/
│   └── engineering-efficiency/
├── labs/
│   ├── url-shortener/
│   ├── rate-limiter/
│   ├── notification-service/
│   └── distributed-cache/
├── architecture/
│   └── likec4/
├── compositions/
├── learning-kits/
│   ├── bricks/
│   ├── capsules/
│   └── assemblies/
├── references/
│   └── designgurus.md
├── assessments/
└── documentation/
    └── decisions/
```

The proposed structure shall be adapted to existing Academy repository conventions.

Reusable implementations should reside in their appropriate canonical repositories rather than being duplicated inside the course repository.

## 18. Implementation Roadmap

### Phase 1 — Discovery

- Review the public DesignGurus curriculum.
- Identify relevant educational resources.
- Verify access conditions and licensing.
- Identify overlapping Academy courses.
- Discover existing reusable engineering assets.
- Confirm canonical Academy conventions.

### Phase 2 — Course Foundation

- Establish the course repository.
- Define learning objectives.
- Establish the curriculum.
- Register external knowledge references.
- Introduce the Open Engineering composition model.
- Establish the LikeC4 architecture model.

### Phase 3 — Minimum Viable Course

Implement one complete original lab:

**URL Shortener by Assembly**

The lab shall demonstrate:

- External knowledge references.
- The seven-phase Academy methodology.
- Asset discovery.
- Reuse of existing capabilities.
- Product assembly.
- LikeC4 documentation.
- Automated verification.
- Evaluation of engineering effort.

### Phase 4 — Physical Learning Kit

- Establish the bill of materials.
- Identify existing commercial suppliers.
- Verify physical compatibility.
- Reuse the branded packaging design.
- Develop original exercise cards.
- Connect physical exercises to digital labs.
- Evaluate the kit with a small group of learners.

### Phase 5 — Curriculum Expansion

- Introduce additional system design labs.
- Reuse capabilities from previous labs.
- Expand the engineering vocabulary.
- Evaluate student contributions.
- Measure cumulative engineering efficiency.

### Phase 6 — Commercial Exploration

Investigate:

- Individual learning kit sales.
- Course and kit bundles.
- Corporate workshops.
- Educational institution packages.
- Demonstration kits.
- Instructor materials.
- Potential partnerships with educational providers.

No commercial partnership with DesignGurus is assumed.

## 19. Minimum Viable Course Acceptance Criteria

The initial course implementation shall be considered complete when:

- [ ] Relevant DesignGurus resources have been identified.
- [ ] External references and access conditions are documented.
- [ ] Existing Academy conventions have been verified.
- [ ] Existing Academy courses are referenced where appropriate.
- [ ] One original system design lab is fully implemented.
- [ ] The canonical seven-phase lab methodology is applied.
- [ ] The architecture is documented with LikeC4.
- [ ] Existing reusable assets are discovered and evaluated.
- [ ] The Product is assembled from documented capabilities.
- [ ] Automated verification is available.
- [ ] Deployment instructions are available.
- [ ] Engineering effort and reuse are evaluated.
- [ ] Candidate reusable contributions are documented.
- [ ] A physical learning kit prototype is specified.
- [ ] Intellectual property and licensing boundaries are respected.

## 20. Intellectual Property and Licensing

Open Engineering Academy shall respect the intellectual property rights of external educational providers.

The Academy may:

- Reference publicly accessible educational resources.
- Link to external courses.
- Recommend external learning materials.
- Develop original educational explanations.
- Implement original practical exercises.
- Apply established engineering concepts and patterns.
- Publish independently developed architecture models.

The Academy shall not assume permission to:

- Republish proprietary course content.
- Copy protected diagrams or illustrations.
- Redistribute paid educational resources.
- Reproduce proprietary course exercises verbatim.
- Bundle third-party subscriptions without authorization.
- Use third-party trademarks in a manner suggesting endorsement.

Any formal integration, redistribution agreement or commercial partnership shall require separate evaluation and authorization.

## 21. Strategic Positioning

DesignGurus shall be positioned as a candidate external educational knowledge provider.

Open Engineering Academy shall remain responsible for its own educational methodology, original practical labs and ecosystem integration.

The distinction can be summarized as follows:

> DesignGurus helps students recognize engineering patterns.
>
> Open Engineering Academy helps students transform engineering patterns into reusable engineering capabilities.
>
> Open Engineering Ecosystem enables those capabilities to persist, evolve and be assembled into new Products.

This transforms education from an isolated learning activity into a potential contributor to a continuously evolving engineering ecosystem.

## 22. References

### External Educational Resources

- [DesignGurus](https://www.designgurus.io/)
- [DesignGurus Course Catalog](https://www.designgurus.io/courses)
- [Martin Fowler — Software Architecture](https://martinfowler.com/architecture/)
- [Microsoft Azure Architecture Patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/)
- [AWS Architecture Center](https://aws.amazon.com/architecture/)
- [Google Site Reliability Engineering](https://sre.google/books/)
- [The Twelve-Factor App](https://12factor.net/)

### Open Engineering Education

- [Open Engineering Academy](https://github.com/open-engineering-academy)
- [Open Engineering Conventions](https://github.com/open-engineering-conventions)
- [Open Engineering Ecosystem](https://github.com/open-engineering-ecosystem)

### Open Engineering Knowledge and Language

- [Open Engineering Ontology](https://github.com/open-engineering-ontology)
- [Open Engineering Elements](https://github.com/open-engineering-elements)
- [Open Engineering Dictionary](https://github.com/open-engineering-dictionary)
- [Open Engineering Language](https://github.com/open-engineering-language)
- [Open Engineering Metaphor](https://github.com/open-engineering-metaphor)

### Open Engineering Composition

- [Open Engineering Assembly](https://github.com/open-engineering-assembly)
- [Open Engineering Assemblies](https://github.com/open-engineering-assemblies)
- [Open Engineering Factory](https://github.com/open-engineering-factory)
- [Brick Factory](https://github.com/open-engineering-factory/brick-factory)
- [Capsule Factory](https://github.com/open-engineering-factory/capsule-factory)
- [Assembly Factory](https://github.com/open-engineering-factory/assembly-factory)
- [Product Factory](https://github.com/open-engineering-factory/product-factory)

### Open Engineering Related Domains

- [Open Engineering Architecture](https://github.com/open-engineering-architecture)
- [Open Engineering Model](https://github.com/open-engineering-model)
- [Open Engineering Efficiency](https://github.com/open-engineering-efficiency)
- [Open Engineering Pico](https://github.com/open-engineering-pico)
- [Open Engineering Operations](https://github.com/open-engineering-operations)
- [Open Engineering Artificial Intelligence](https://github.com/open-engineering-ai)
- [Open Engineering Agent](https://github.com/open-engineering-agent)

### Architecture and Implementation Technologies

- [LikeC4](https://likec4.dev/)
- [C4 Model](https://c4model.com/)
- [TypeScript](https://www.typescriptlang.org/)
- [Kubernetes](https://kubernetes.io/)
- [Crossplane](https://www.crossplane.io/)
- [Minikube](https://minikube.sigs.k8s.io/)
- [Backstage](https://backstage.io/)
- [OpenTelemetry](https://opentelemetry.io/)

### Physical Learning Materials

- [Packly](https://www.pack.ly/)
- Existing Open Engineering Material Ontology.
- Existing Open Engineering Material Conventions.
- Existing Open Engineering branded packaging designs.

## 23. Conclusion

The adoption of DesignGurus as an external educational knowledge provider represents an opportunity to accelerate the development of Open Engineering Academy without unnecessarily duplicating established educational resources.

The proposed System Design by Assembly course combines:

- Established engineering knowledge.
- Pattern-based learning.
- Reusable engineering capabilities.
- Architectural modelling.
- Practical implementation.
- Physical learning materials.
- Operational systems.
- Cumulative engineering efficiency.

The Academy shall teach students not merely how to build individual systems, but how to participate in an ecosystem of reusable engineering capabilities.

The ultimate educational objective is:

> From learning to understanding.
> From understanding to composition.
> From composition to operation.
> From operation to contribution.
> From contribution to reuse.

Learn once. Assemble repeatedly. Improve continuously.

---
Open Engineering Academy
Part of the Open Engineering Ecosystem
