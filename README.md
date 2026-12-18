# Design Patterns in the Agentic Era v1 Notes

Source: https://design-for-the-agent-era.vercel.app/archive/v1
(26-week path, 5 days/week, 3-4 hours/day.)

Books: **DIDP** = Dive Into Design Patterns, **HF** = Head First Design Patterns 2nd ed., **GoF** = Design Patterns (Gang of Four), **DDIA** = Designing Data-Intensive Applications 2nd ed.

Legend: plain boxes are site sections; 📖 boxes are suggested readings.

## Progress

### Phase 1: Foundations (Weeks 1-4)

#### Ch. 1 Foundations: OOP for React Developers — [/foundations](https://design-for-the-agent-era.vercel.app/archive/v1/foundations)
- [ ] Week 1: OOP mechanics in TypeScript and Python
  - [ ] 📖 DIDP: "Basics of OOP"
  - [ ] 📖 HF: Intro ("Who is this book for") + ch. 1 (first pass)
  - [ ] 1. Why objects at all?
  - [ ] 2. Objects and classes
  - [ ] 3. Encapsulation: `private` is a feature
  - [ ] 4. Interfaces: Props types for behavior
  - [ ] 5. The Python side: protocols and ABCs
  - [ ] 6. Inheritance mechanics
- [ ] Week 2: Polymorphism, composition, and the FP bridge
  - [ ] 📖 GoF: ch. 1 §1.1–1.6 (Introduction)
  - [ ] 7. Polymorphism: the payoff
  - [ ] 8. Program to an interface = dependency injection
  - [ ] 9. The FP ↔ OOP Rosetta stone

**Notes**


#### Ch. 2 Design Principles — [/principles](https://design-for-the-agent-era.vercel.app/archive/v1/principles)
- [ ] Week 3: Design principles
  - [ ] 📖 DIDP: "Software Design Principles" + "SOLID Principles"
  - [ ] 📖 HF: principle callouts in ch. 1–3
  - [ ] 📖 GoF: ch. 1 §1.6; skim ch. 2 (Lexi case study)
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
- [ ] Week 4: Mini-project 1 (TS first, then Python port); catch-up / re-read week

**Notes**


### Phase 2: Creational Patterns (Weeks 5-7)

#### Ch. 3 Creational Patterns — [/creational](https://design-for-the-agent-era.vercel.app/archive/v1/creational)
- [ ] Week 5: Factory Method & Abstract Factory
  - [ ] 1. Factory Method
    - [ ] 📖 HF ch. 4
    - [ ] 📖 DIDP: Factory Method
    - [ ] 📖 GoF p. 107
  - [ ] 2. Abstract Factory
    - [ ] 📖 HF ch. 4 (second half)
    - [ ] 📖 DIDP: Abstract Factory
    - [ ] 📖 GoF p. 87
- [ ] Week 6: Builder & Prototype
  - [ ] 3. Builder
    - [ ] 📖 DIDP: Builder
    - [ ] 📖 GoF p. 97
  - [ ] 4. Prototype
    - [ ] 📖 DIDP: Prototype
    - [ ] 📖 GoF p. 117 (skim the registry variant)
- [ ] Week 7: Singleton, creational review
  - [ ] 5. Singleton
    - [ ] 📖 HF ch. 5 (incl. threading discussion)
    - [ ] 📖 DIDP: Singleton
    - [ ] 📖 GoF p. 127
  - [ ] 📖 HF ch. 8 (skim ahead)
  - [ ] Chapter checkpoint
  - [ ] Start Project 2: Componentry — [/projects#project-2](https://design-for-the-agent-era.vercel.app/archive/v1/projects#project-2)

**Notes**


### Phase 3: Structural Patterns (Weeks 8-11)

#### Ch. 4 Structural Patterns — [/structural](https://design-for-the-agent-era.vercel.app/archive/v1/structural)
- [ ] Week 8: Adapter & Facade
  - [ ] 1. Adapter
    - [ ] 📖 HF ch. 7 (first half)
    - [ ] 📖 DIDP: Adapter
    - [ ] 📖 GoF p. 139
  - [ ] 2. Facade
    - [ ] 📖 HF ch. 7 (second half, Principle of Least Knowledge)
    - [ ] 📖 DIDP: Facade
    - [ ] 📖 GoF p. 185
- [ ] Week 9: Decorator & Composite
  - [ ] 3. Decorator
    - [ ] 📖 HF ch. 3 (the coffee shop)
    - [ ] 📖 DIDP: Decorator
    - [ ] 📖 GoF p. 175
  - [ ] 4. Composite
    - [ ] 📖 HF ch. 9 (second half)
    - [ ] 📖 DIDP: Composite
    - [ ] 📖 GoF p. 163
- [ ] Week 10: Bridge & Proxy
  - [ ] 5. Bridge
    - [ ] 📖 DIDP: Bridge (devices/remotes)
    - [ ] 📖 GoF p. 151
  - [ ] 6. Proxy
    - [ ] 📖 HF ch. 11
    - [ ] 📖 DIDP: Proxy
    - [ ] 📖 GoF p. 207
- [ ] Week 11: Flyweight, structural review, project (book catch-up week)
  - [ ] 7. Flyweight
    - [ ] 📖 DIDP: Flyweight
    - [ ] 📖 GoF p. 195
  - [ ] 8. The four wrappers, side by side
  - [ ] Chapter checkpoint
  - [ ] Project 2 work

**Notes**


### Phase 4: Behavioral Patterns (Weeks 12-17)

#### Ch. 5 Behavioral Patterns — [/behavioral](https://design-for-the-agent-era.vercel.app/archive/v1/behavioral)
- [ ] Week 12: Strategy & Template Method
  - [ ] 1. Strategy
    - [ ] 📖 HF ch. 1 (the ducks, re-read)
    - [ ] 📖 DIDP: Strategy
    - [ ] 📖 GoF p. 315
  - [ ] 2. Template Method
    - [ ] 📖 HF ch. 8
    - [ ] 📖 DIDP: Template Method
    - [ ] 📖 GoF p. 325
- [ ] Week 13: Observer & Command
  - [ ] 3. Observer
    - [ ] 📖 HF ch. 2
    - [ ] 📖 DIDP: Observer
    - [ ] 📖 GoF p. 293
  - [ ] 4. Command
    - [ ] 📖 HF ch. 6 (the remote control)
    - [ ] 📖 DIDP: Command
    - [ ] 📖 GoF p. 233
  - [ ] Start Project 3: Patternboard — [/projects#project-3](https://design-for-the-agent-era.vercel.app/archive/v1/projects#project-3)
- [ ] Week 14: State & Iterator
  - [ ] 5. State
    - [ ] 📖 HF ch. 10 (the gumball machine)
    - [ ] 📖 DIDP: State
    - [ ] 📖 GoF p. 305
  - [ ] 6. Iterator
    - [ ] 📖 HF ch. 9 (first half)
    - [ ] 📖 DIDP: Iterator
    - [ ] 📖 GoF p. 257
- [ ] Week 15: Chain of Responsibility & Mediator
  - [ ] 7. Chain of Responsibility
    - [ ] 📖 DIDP: Chain of Responsibility
    - [ ] 📖 GoF p. 223
  - [ ] 8. Mediator
    - [ ] 📖 DIDP: Mediator
    - [ ] 📖 GoF p. 273
- [ ] Week 16: Memento & Visitor
  - [ ] 9. Memento
    - [ ] 📖 DIDP: Memento
    - [ ] 📖 GoF p. 283
  - [ ] 10. Visitor
    - [ ] 📖 DIDP: Visitor (read it twice)
    - [ ] 📖 GoF p. 331
- [ ] Week 17: Behavioral review & compound patterns
  - [ ] 📖 HF ch. 12 (Compound Patterns)
  - [ ] 📖 HF ch. 13 (Better Living with Patterns)
  - [ ] Chapter checkpoint

**Notes**


### Phase 5: Design in the Large, DDIA (Weeks 18-22)

#### Ch. 6 Design in the Large — [/data-intensive](https://design-for-the-agent-era.vercel.app/archive/v1/data-intensive)
- [ ] Week 18: 1. Reliable, scalable, maintainable
  - [ ] 📖 DDIA ch. 1 (trade-offs)
  - [ ] 📖 DDIA ch. 2 (nonfunctional requirements; percentiles)
- [ ] Week 19: 2. Data models & query languages
  - [ ] 📖 DDIA ch. 3
- [ ] Week 20: 3. Storage engines & encoding
  - [ ] 📖 DDIA ch. 4 (Bitcask/SSTable/LSM progression)
  - [ ] 📖 DDIA ch. 5 (encoding)
- [ ] Week 21: 4. Replication & partitioning
  - [ ] 📖 DDIA ch. 6 (don't skip multi-leader conflicts)
  - [ ] 📖 DDIA ch. 7
- [ ] Week 22: Transactions, consistency, wrap-up
  - [ ] 5. Transactions & the trouble with distributed systems
    - [ ] 📖 DDIA ch. 8
    - [ ] 📖 DDIA ch. 9
    - [ ] 📖 Skim DDIA ch. 10–13
  - [ ] 6. Where the patterns reappear at scale
  - [ ] Chapter checkpoint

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
- [ ] Week 26: Consolidation (your choice from the shelf below)
- [ ] After Week 26

**Notes**


### Reference — [/reference](https://design-for-the-agent-era.vercel.app/archive/v1/reference)
- [ ] 1. Choosing a pattern by symptom
- [ ] 2. The 23-pattern cheat sheet (creational 5, structural 7, behavioral 10 + Interpreter)
- [ ] 3. Principles at a glance
- [ ] 4. Glossary
- [ ] 5. [The further-reading shelf](https://design-for-the-agent-era.vercel.app/archive/v1/reference#further-reading)
  - [ ] 📖 A Philosophy of Software Design (John Ousterhout)
  - [ ] 📖 Refactoring, 2nd ed. (Martin Fowler, JavaScript edition)
  - [ ] 📖 Working Effectively with Legacy Code (Michael Feathers)
  - [ ] 📖 Game Programming Patterns (Robert Nystrom, free online)
  - [ ] 📖 Learning Domain-Driven Design (Vlad Khononov), then Domain-Driven Design (Eric Evans)
  - [ ] 📖 Patterns of Enterprise Application Architecture (Martin Fowler)
  - [ ] 📖 Grokking Simplicity (Eric Normand)
  - [ ] 📖 Effective TypeScript, 2nd ed. (Dan Vanderkam)
  - [ ] 📖 Fluent Python, 2nd ed. (Luciano Ramalho)
  - [ ] 📖 Understanding Distributed Systems (Roberto Vitillo)
  - [ ] 📖 refactoring.guru and patterns.dev

**Notes**

