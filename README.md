# Design Patterns in the Agentic Era v1 Notes

Source: https://design-for-the-agent-era.vercel.app/archive/v1
(26-week path, 5 days/week, 3-4 hours/day. Books: Dive Into Design Patterns, Head First Design Patterns 2nd ed., GoF, DDIA 2nd ed.)

## Progress

### Phase 1: Foundations (Weeks 1-4)

#### Ch. 1 Foundations: OOP for React Developers — [/foundations](https://design-for-the-agent-era.vercel.app/archive/v1/foundations)
- [ ] Week 1: OOP mechanics in TypeScript and Python
  - [ ] 1. Why objects at all?
  - [ ] 2. Objects and classes
  - [ ] 3. Encapsulation: `private` is a feature
  - [ ] 4. Interfaces: Props types for behavior
  - [ ] 5. The Python side: protocols and ABCs
  - [ ] 6. Inheritance mechanics
- [ ] Week 2: Polymorphism, composition, and the FP bridge
  - [ ] 7. Polymorphism: the payoff
  - [ ] 8. Program to an interface = dependency injection
  - [ ] 9. The FP ↔ OOP Rosetta stone

**Notes**


#### Ch. 2 Design Principles — [/principles](https://design-for-the-agent-era.vercel.app/archive/v1/principles)
- [ ] Week 3: Design principles
  - [ ] 1. Encapsulate what varies
  - [ ] 2. Composition over inheritance
  - [ ] 3. SOLID, one principle at a time
    - [ ] S: Single Responsibility
    - [ ] O: Open/Closed
    - [ ] L: Liskov Substitution
    - [ ] I: Interface Segregation
    - [ ] D: Dependency Inversion
  - [ ] 4. Just enough UML to read the books
- [ ] 5. The judgment layer: when NOT to design

**Notes**


#### Project 1: Taskline CLI (pattern-free baseline) — [/projects#project-1](https://design-for-the-agent-era.vercel.app/archive/v1/projects#project-1)
- [ ] Week 4: Mini-project 1 (TS first, then Python port)

**Notes**


### Phase 2: Creational Patterns (Weeks 5-7)

#### Ch. 3 Creational Patterns — [/creational](https://design-for-the-agent-era.vercel.app/archive/v1/creational)
- [ ] Week 5: Factory Method & Abstract Factory
  - [ ] 1. Factory Method
  - [ ] 2. Abstract Factory
- [ ] Week 6: Builder & Prototype
  - [ ] 3. Builder
  - [ ] 4. Prototype
- [ ] Week 7: Singleton, creational review
  - [ ] 5. Singleton
  - [ ] Creational review
  - [ ] Start Project 2: Componentry — [/projects#project-2](https://design-for-the-agent-era.vercel.app/archive/v1/projects#project-2)

**Notes**


### Phase 3: Structural Patterns (Weeks 8-11)

#### Ch. 4 Structural Patterns — [/structural](https://design-for-the-agent-era.vercel.app/archive/v1/structural)
- [ ] Week 8: Adapter & Facade
  - [ ] 1. Adapter
  - [ ] 2. Facade
- [ ] Week 9: Decorator & Composite
  - [ ] 3. Decorator
  - [ ] 4. Composite
- [ ] Week 10: Bridge & Proxy
  - [ ] 5. Bridge
  - [ ] 6. Proxy
- [ ] Week 11: Flyweight, structural review, project
  - [ ] 7. Flyweight
  - [ ] 8. The four wrappers, side by side
  - [ ] Structural review
  - [ ] Project 2 work

**Notes**


### Phase 4: Behavioral Patterns (Weeks 12-17)

#### Ch. 5 Behavioral Patterns — [/behavioral](https://design-for-the-agent-era.vercel.app/archive/v1/behavioral)
- [ ] Week 12: Strategy & Template Method
  - [ ] 1. Strategy
  - [ ] 2. Template Method
- [ ] Week 13: Observer & Command
  - [ ] 3. Observer
  - [ ] 4. Command
  - [ ] Start Project 3: Patternboard — [/projects#project-3](https://design-for-the-agent-era.vercel.app/archive/v1/projects#project-3)
- [ ] Week 14: State & Iterator
  - [ ] 5. State
  - [ ] 6. Iterator
- [ ] Week 15: Chain of Responsibility & Mediator
  - [ ] 7. Chain of Responsibility
  - [ ] 8. Mediator
- [ ] Week 16: Memento & Visitor
  - [ ] 9. Memento
  - [ ] 10. Visitor
- [ ] Week 17: Behavioral review & compound patterns

**Notes**


### Phase 5: Design in the Large, DDIA (Weeks 18-22)

#### Ch. 6 Design in the Large — [/data-intensive](https://design-for-the-agent-era.vercel.app/archive/v1/data-intensive)
- [ ] Week 18: 1. Reliable, scalable, maintainable (DDIA ch. 1-2)
- [ ] Week 19: 2. Data models & query languages (DDIA ch. 3)
- [ ] Week 20: 3. Storage engines & encoding (DDIA ch. 4-5)
- [ ] Week 21: 4. Replication & partitioning (DDIA ch. 6-7)
- [ ] Week 22: Transactions, consistency, wrap-up
  - [ ] 5. Transactions & the trouble with distributed systems (DDIA ch. 8-9)
  - [ ] 6. Where the patterns reappear at scale

**Notes**


### Phase 6: Capstone & Consolidation (Weeks 23-26)

#### Ch. 7 The Project Track — [/projects](https://design-for-the-agent-era.vercel.app/archive/v1/projects)
- [ ] 1. How the track works (the rules)
- [ ] 2. Project 1: Taskline, a task-tracking CLI (build Week 4, refactor Weeks 5-12)
  - [ ] The spec
  - [ ] The refactor calendar
  - [ ] Done means
- [ ] 3. Project 2: Componentry, a headless report renderer (Weeks 7-12)
  - [ ] The spec
  - [ ] The pattern calendar
  - [ ] Done means
- [ ] 4. Project 3: Patternboard, a collaborative board engine (build Weeks 13-17; DDIA experiments Weeks 18-22)
  - [ ] The spec
  - [ ] The pattern calendar
  - [ ] Done means
- [ ] 5. The Capstone (Weeks 23-25) — [/projects#capstone](https://design-for-the-agent-era.vercel.app/archive/v1/projects#capstone)
  - [ ] Pick one: Patternboard promoted / webhook delivery service / feature-flag service (or your own)
  - [ ] Week 23: the design doc (before code)
  - [ ] Weeks 24-25: build, then judge
- [ ] Week 26: Consolidation
- [ ] After Week 26

**Notes**


### Reference — [/reference](https://design-for-the-agent-era.vercel.app/archive/v1/reference)
- [ ] 1. Choosing a pattern by symptom
- [ ] 2. The 23-pattern cheat sheet (creational 5, structural 7, behavioral 10 + Interpreter)
- [ ] 3. Principles at a glance
- [ ] 4. Glossary
- [ ] 5. [The further-reading shelf](https://design-for-the-agent-era.vercel.app/archive/v1/reference#further-reading)

**Notes**

