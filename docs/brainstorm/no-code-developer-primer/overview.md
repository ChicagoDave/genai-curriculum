# Brainstorm: A primer for new developers in a no-code world

**Status**: EXPLORING
**Owner**: David Cornelson
**Started**: 2026-12-19
**Working name**: `no-code-developer-primer`, for the owner to replace
**Built on**: the college curriculum brainstorm in [`../cs-curriculum-genai-era/`](../cs-curriculum-genai-era/overview.md), which this folder does not edit

One-line vision, in the owner's words (2026-12-19): **"a primer for new developers to adjust to a no-code world where they need to accelerate their understanding of architecture and deeper technical concerns normally absorbed over an extended career."**

## Brainstorm Progress

- [ ] **Problem & Vision** — What problem does this solve? Who has this problem? What does success look like? (vision restated 2026-12-19; the reader described below)
- [ ] **Core Concepts** — Key entities, terms, and relationships in the domain (the lesson walk below re-examines the nineteen roster candidates one at a time)
- [ ] **User Activities** — What do users actually do? Workflows, interactions, jobs-to-be-done
- [ ] **Structural Patterns** — How are things organized? Hierarchies, categories, lifecycles, states
- [ ] **Competitive Landscape** — What exists today? Where do they fall short? What's the differentiation?
- [ ] **Tech Stack** — Languages, frameworks, infrastructure, data stores, protocols → `techstack.md`
- [ ] **Architecture** — Layers, boundaries, hosting model, data ownership, integration points → `techstack.md`
- [ ] **Role Assessments** — Evaluate the design from stakeholder perspectives → `{role}-assessment.md` per role
- [ ] **Thought Exercises** — Stress-test with concrete scenarios: "What does this look like for [specific use case]?"
- [ ] **Revenue & Business Model** — How does this make money? Pricing, tiers, monetization strategy
- [ ] **MVP Scope** — What ships first? What's explicitly out of scope? What's the minimal working loop?
- [ ] **Open Questions** — Unresolved decisions, unknowns, things to research

## Problem & Vision

### What changed (2026-12-19)

The earlier work designed a college degree. The owner replaced that vision on 2026-12-19. The product is now a primer, and its reader is a new developer, not a student in a degree program.

The owner also asked for every lesson to be walked again, in his words: "the landscape may have changed even when I started this." The earlier work began on 2026-09-24.

### The reader

Stated by the owner on 2026-12-19, during the walk of lesson 1:

- The developer still receives requirements from the business.
- The developer needs to understand every element of software construction.
- The developer may be executing a plan that a more experienced person defined.
- The developer still needs to respond when the AI goes off the rails.

```mermaid
flowchart LR
    B["The business"] -- "requirements" --> D["New developer"]
    S["A more experienced person"] -. "a plan, sometimes" .-> D
    D -- "directs" --> A["AI agent"]
    A -- "builds" --> W["The software"]
    A -. "goes off the rails" .-> D
    D -- "notices and responds" --> A
```

_Caption: the reader's position. Requirements come from the business, a plan may come from someone more experienced, and the agent does the building. The developer has to understand the construction well enough to notice when the agent has gone wrong and to respond._

### Not yet established

- Whether "every element of software construction" includes the code the agent writes, and at what level the developer looks at it. The college design had the graduate read classes and interfaces but not inner code. This belongs to lesson 18 and bears on every lesson.
- What form the primer takes. The lesson-by-lesson build of the clinic appointment desk was approved as a format on 2026-12-18, before the vision changed, and has not been confirmed since.

## The lesson walk

Each of the nineteen candidates on the college roster is walked again against the new vision, in roster order. The college dive for each lesson is the starting material.

**Proposed by the session, not yet confirmed by the owner**: each lesson is walked with the same four questions, drawn from the owner's description of the reader.

1. What is this element of software construction, and what must the developer understand about it?
2. What does the agent going off the rails look like in this element?
3. How does the developer notice?
4. How does the developer respond?

| # | Lesson | College dive | Walk status |
|---|---|---|---|
| 1 | Workflows, requirements and scenarios | [dive](../cs-curriculum-genai-era/expectations/workflows-requirements-scenarios.md) | Walked 2026-12-19: stays |
| 2 | Modularization (DDD) | [dive](../cs-curriculum-genai-era/expectations/modularization.md) | Walked 2026-12-19: stays, as understanding a boundary well enough to hold the agent to it |
| 3 | Testing (TDD) | [dive](../cs-curriculum-genai-era/expectations/testing.md) | Walked 2026-12-19: stays, as writing the behavior statement and judging the agent's tests |
| 4, 5 | Security and authorization | [dive](../cs-curriculum-genai-era/expectations/security-and-authorization.md) | Walked 2026-12-19: stays, and now also covers the security of the agent's own work |
| 6 | UX/UI standards | [dive](../cs-curriculum-genai-era/expectations/ux-ui-standards.md) | Walked 2026-12-19: stays; the developer decides the states and the words |
| 7 | Data validation | [dive](../cs-curriculum-genai-era/expectations/data-validation.md) | In progress (2026-12-19) |
| 8 | Data persistence and change | [dive](../cs-curriculum-genai-era/expectations/data-persistence-and-change.md) | Not walked |
| 9 | Integration contracts | [dive](../cs-curriculum-genai-era/expectations/integration-contracts.md) | Not walked |
| 10 | Operability | [dive](../cs-curriculum-genai-era/expectations/operability.md) | Not walked |
| 11 | Resilience | [dive](../cs-curriculum-genai-era/expectations/resilience.md) | Not walked |
| 12 | Performance and scale | [dive](../cs-curriculum-genai-era/expectations/performance-and-scale.md) | Not walked |
| 13 | Privacy and compliance | [dive](../cs-curriculum-genai-era/expectations/privacy-and-compliance.md) | Not walked |
| 14 | Accessibility | [dive](../cs-curriculum-genai-era/expectations/accessibility.md) | Not walked |
| 15 | Change management | [dive](../cs-curriculum-genai-era/expectations/change-management.md) | Not walked |
| 16 | Cost | [dive](../cs-curriculum-genai-era/expectations/cost.md) | Not walked |
| 17 | Logic | [dive](../cs-curriculum-genai-era/expectations/logic.md) | Not walked |
| 18 | Reading code | [dive](../cs-curriculum-genai-era/expectations/reading-code.md) | Not walked |
| 19 | Option evaluation | [dive](../cs-curriculum-genai-era/expectations/option-evaluation.md) | Not walked |

### Lesson 1: Workflows, requirements and scenarios

**Walk started**: 2026-12-19

**Owner's ruling (2026-12-19)**: the lesson stays. In his words: "The developer still receives requirements from the business, but they need to understand every element of software construction. They may be executing a plan defined by a more experienced person, but they still need to respond when the AI goes off the rails."

**What carries over from the college dive.**

- The business describes a scenario, and the software is judged by whether the business recognizes that scenario in what runs.
- Whatever the requirements leave unsaid, the agent fills with a guess.
- Refinement runs as a cycle: the agent builds, the guesses are caught, and each catch becomes a question.

**What no longer applies.** The year-long time box, the professor playing the stakeholder, the cohort, and the measure of what a student asks unprompted by year four.

**What is new.** A plan written by a more experienced person may sit between the requirements and the developer. The college dive had no such plan: its graduate refined the business's story directly.

**Proposed by the session, not yet confirmed by the owner**: what going off the rails looks like in this lesson. The agent builds something that is not what the business described. It invents a requirement nobody stated, changes or drops one that was stated, or works outside the plan.

**Owner's ruling on the response (2026-12-19, answering Q-1)**: when the agent's miss traces to a gap in the requirements or in the plan, the developer takes the gap back to whoever owns it. In his words: "take it back to whoever owns it." The developer does not settle a gap in the business's requirements or in the more experienced person's plan alone.

**Walk closed**: 2026-12-19. Whether the proposed description of going off the rails stands is still the owner's to confirm.

### Lesson 2: Modularization (DDD)

**Walked**: 2026-12-19

**Owner's ruling (2026-12-19)**: the lesson stays, at a stated depth. Asked whether the primer teaches the developer to draw boundaries or to hold the agent to a boundary somebody else drew, he answered: "understand a boundary well enough to hold the agent to it."

**What carries over from the college dive.**

- The developer reads what was handed to them before anything else: what is already decided, what is open, and whether they are executing someone else's decisions.
- A boundary answers a complexity signal: more than one language for the same thing, more than one owner, more than one rate of change, or more than one reason to fail. The developer needs these signals to understand why a boundary is where it is.
- DDD's vocabulary names the parts: bounded context, ubiquitous language, aggregate, invariant.
- Something that is not complex is built as one thing.

**What no longer applies.** The year-long time box, the professor setting the stack, role cycling between executor and originator slices, and drawing boundaries as the thing the lesson teaches.

**Proposed by the session, not yet confirmed by the owner.**

- What going off the rails looks like in this lesson. The agent adds layers, services or abstractions nobody asked for. Or it ignores a boundary the plan drew: it reaches across the boundary, puts logic on the wrong side, or duplicates a concept under a new name.
- When the work seems to need a boundary nobody drew, that is a gap in the plan, and under lesson 1's ruling it goes back to the plan's owner.

### Lesson 3: Testing (TDD)

**Walked**: 2026-12-19

**Owner's ruling (2026-12-19)**: the lesson stays, with the developer's work changed. Asked whether the developer still writes the test or writes the behavior statement and judges the agent's tests, he answered: "write the behavior statement and judge the agent's tests."

**What carries over from the college dive.**

- Testing is a responsibility the developer imposes on themselves.
- The behavior statement (DOES, WHEN, BECAUSE, REJECTS WHEN) is the developer's own artifact.
- A failing test is the verdict on the agent's build.
- A requirement with no verdict is raised as a scope request with whoever decides scope. If the request is declined, the developer builds what was decided, records what is untested, and keeps the standard next time.

**What changes.** The college work had the developer write the test, and held that a test written by the agent is not a verdict on code written by the agent. Under this ruling the agent writes the test and the developer judges it against the behavior statement. The developer's judgment is what makes the agent's test a verdict.

**What no longer applies.** The year-long time box, the cohort's product owner and professor roles, and slices scripted so that scope is declined on purpose.

**Proposed by the session, not yet confirmed by the owner.**

- What going off the rails looks like in this lesson. The agent writes a test that cannot fail, asserts on a mock instead of the real state, weakens or skips a failing test to get a pass, or reports a pass it never ran.
- Judging a test means reading it. That gives Q-2 a first partial answer: the developer reads at least the assertions in the agent's tests.

### Lessons 4 and 5: Security and authorization

**Walked**: 2026-12-19

**Owner's ruling (2026-12-19)**: the lesson stays and widens. Asked whether the primer covers only the security of the software the agent builds or also the security of the agent's own work, he answered: "also the security of the agent's own work."

**What carries over from the college dive.**

- The concepts: authentication, authorization, role-based security and IAM policy.
- Authorization is stated by the business in the scenario, written into the behavior statement's REJECTS WHEN, and made a verdict by a test.
- Security is stated in the organization's recorded decisions, which cite the OWASP Top Ten. The developer recognizes an obligation they did not write.
- For each OWASP category the system is exposed to, the developer states what resolves it: a rule the harness enforces, a test, or a structural check.
- The identity source is one of corporate sign-on, social sign-on or custom, and each has a cost.

**What is new.** The agent's own work is a security subject. The owner's ruling adds it; the college dive did not have it. The session named four parts of it when asking the question, and the owner has not yet confirmed the list: what the agent is allowed to touch, the secrets it can see, the packages it pulls in, and instructions hidden in content it reads.

**What no longer applies.** The semester time box, the cohort deciding the identity source, and the product owner and tech lead hats.

**Proposed by the session, not yet confirmed by the owner.**

- What going off the rails looks like in the software. The agent leaves a capability without an access check, or enforces the check only on the screen. It builds a query from raw input. It hard-codes or logs a secret. It writes its own credential handling instead of using the identity source it was given.
- Following lesson 2's ruling, the identity choice and the security section of a plan are things the developer reads and holds the agent to, not things the developer writes.
- OWASP keeps a separate list for applications built on language models. Whether the primer cites it for the agent's own work has not been checked against the current list or decided.

### Lesson 6: UX/UI standards

**Walked**: 2026-12-19

**Owner's ruling (2026-12-19)**: the lesson stays, and part of it is the developer's own to decide. Asked whether the developer decides the states and the words before the agent builds or takes them back to the business as gaps, he answered: "decide the states and the words themselves."

**What carries over from the college dive.**

- Three layers with three sources. Information architecture comes from the business as wireframes. Graphic design comes from the organization as a design system. App design is where the two meet.
- The developer styles nothing. They state which tokens, components and controls the build must use, and check the result against them.
- The states beyond the happy path (empty, loading, error, partial permission) and the labels and error text go into the behavior statement before the agent builds.
- A deviation from the design system is requested from its owner, not made.

**What this ruling settles about ownership.** Lesson 1 sends a gap in the requirements or the plan back to its owner. The states and the words are not such a gap: they are the developer's to decide. This is the first lesson in the walk where the developer decides something nobody handed them.

**What no longer applies.** The quarter time box, the professor supplying the design system, and the cohort's shared reading step.

**Proposed by the session, not yet confirmed by the owner.**

- What going off the rails looks like in this lesson. The agent uses a color or spacing outside the tokens, hand-builds a control the toolkit already has, adds a screen or field no workflow needs, invents an empty or error state nobody stated, or writes an error message the user cannot act on.

## Open Questions

- **Q-1** — When the agent's miss traces to a gap in the requirements or in the more experienced person's plan, and not to the agent, does the new developer settle the gap or take it back to whoever owns it? Owner: David Cornelson. Status: Answered. Asked: 2026-12-19 (lesson 1). Answer: The developer takes it back to whoever owns it (2026-12-19).
- **Q-2** — Does "every element of software construction" include the code the agent writes, and at what level does the developer look at it? Owner: David Cornelson. Status: Open. Asked: 2026-12-19 (raised by lesson 1; to be walked at lesson 18). Answer: —.
- **Q-3** — What form does the primer take? Owner: David Cornelson. Status: Open. Asked: 2026-12-19. Answer: —.
