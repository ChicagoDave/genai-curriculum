# Session Plan: Turn the curriculum design into a lesson-by-lesson guide for students and new developers

**Created**: 2026-12-17
**Revised**: 2026-12-17, in place, after the owner rejected the first shape (see "Why this plan was revised")
**Plan Status**: ACTIVE
**Overall scope**: Turn the GenAI-era curriculum design into a guide that college students and recent graduates work through lesson by lesson: one system, the clinic appointment desk, built slice by slice under a stack guardrail, where each lesson is one focus area in one slice. When the design does not yet hold enough material for a slice, the owner walks that slice before its lessons are written. This plan covers a pilot, slices 1 to 3, the walk that settles the later-slice sequence, and publishing. It is extended once that sequence exists.
**Bounded contexts touched**: N/A (documentation and curriculum design work; no domain model, so DDD framing is not applied to the plan itself)
**Key domain language**: N/A for the plan. Guide vocabulary taken from the design: slice, focus area, lesson, stack guardrail, scenario, behavior statement, test as verdict, reading step, acceptance demonstration.

## Why this plan was revised

The first version of this plan, at this path and under this slug, wrote one entry page and eighteen parallel topic pages in three writing phases grouped by topic. None of it was implemented: its Phase 1 had not started and no `guide/` folder exists. The owner rejected that shape across three mocks. Their words, in order:

1. The goal: "I do want to turn what we've constructed into something easily accessed by college or recently graduated developers concerned about what they should focus on outside of writing code"
2. On an entry page plus one narrative page per expectation: "what the heck is that - we have a progressive curricullum and you're showing me two narrative pages"
3. On a stage path plus a grid of abstract Starts/Deepens chips: "that looks nothing like what we designed - where is DDD, TDD, data stores, event hub, security, etc"
4. On the stack guardrail plus a table of focus areas, with their named disciplines, by slice: "I want the dev to be able to work through each item as if it were a lesson plan"
5. Then: "and if we don't have enough material, we should plan through each slice until we do"

What changed as a result:

- The guide's spine is now the design's own progression: one system built slice by slice under the stack guardrail of college-0005. Every focus area appears thin in slice 1 and deepens in later slices.
- The unit of the guide is a lesson: one focus area in one slice, written as a lesson plan the reader works through.
- The named disciplines and the stack items appear by name.
- Work proceeds one slice at a time. A slice whose material is thin is walked with the owner before its lessons are written.
- The owner makes every design call in a walk. The session proposes and records, and never settles a curriculum design question itself.

## References consulted
- ADR index: `adr-index.sh` reported no ADR records. The repository has no `docs/adrs/`, and college-0001 keeps curriculum decisions out of ADRs.
- `docs/context/project-profile.md`: a docs-only repository with no build, test, CI or package tooling, so any tooling is a structural addition (D11). Its consistency checks (the roster matches the dives, records are numbered in sequence, links resolve) extend to the walk records and the guide.
- `docs/context/session-20261028-1424-main.md`: the most recent session summary. No open items and no plan. `PRIMER.md` is the faculty-facing five-minute version of the design.
- `PRIMER.md`: written for faculty. The guide does not edit it, and links to it for readers who want the degree design. Its "What is still open" list (the risks, the unfinished brainstorm sections, the undesigned cohort artifact forms) is what the guide's status line summarizes.
- `docs/brainstorm/cs-curriculum-genai-era/overview.md`: the guide's spine.
  - "Prove a slice, then expand" defines slice 1, and the sizing table makes each time box an expansion budget.
  - TE-1 and TE-2 are the walk method. TE-2 walks slice 3 through all nineteen candidates and leaves G-5 to G-8 open.
  - Q-7 (slice cadence) is open.
  - The scripted-obligations table names the override, the growth event and the proposed posture shift.
  - A year-one walk and a year-four walk are still listed as wanted on the progress checklist.
- `docs/brainstorm/cs-curriculum-genai-era/README.md`: the roster (nineteen candidates in eighteen dives) and the dive template. It holds the cohort system's markdown, whose file forms are "not yet designed", and the decision log that any new college- record joins.
- `docs/brainstorm/cs-curriculum-genai-era/risks.md`: all four risks are OPEN, and each bears on the guide.
  - R-1: the guide's solo stand-ins for the professor are untested.
  - R-2: "found n of N" is how planted gaps are counted.
  - R-3: a trap must not depend on one model's errors.
  - R-4: inner-code fluency is unverified, so the guide tells readers to keep learning to code.
- `docs/brainstorm/cs-curriculum-genai-era/decisions/README.md`: records carry the college- prefix, are numbered in sequence from college-0001, and a new record cites the records it amends by their prefixed ids.
- `docs/brainstorm/cs-curriculum-genai-era/decisions/college-0001-deep-dives-and-local-decision-records.md`: "the whole body of work" stays inside the brainstorm folder, and decisions are college- records, not ADRs. A top-level guide sits outside that folder (D1), and walk output belongs inside it (D2).
- `docs/brainstorm/cs-curriculum-genai-era/decisions/college-0002-cohort-role-cycling-and-professor-as-stakeholder.md`: cohorts cycle roles and the professor plays the stakeholder. The guide's solo translation replaces both and says so.
- `docs/brainstorm/cs-curriculum-genai-era/decisions/college-0003-first-slice-is-one-thing-boundaries-follow-complexity.md`: slice 1 is one thing with one invariant and no bounded context. The first boundary arrives in slice 2 or 3 at a scripted collision, and modularity skipped correctly is a passing result.
- `docs/brainstorm/cs-curriculum-genai-era/decisions/college-0004-eyes-on-the-results-is-a-cohort-review.md`: the reading step comes after the build and before the demonstration. It reads classes and interfaces against the written design and records an alignment verdict. Inner code is out of scope.
- `docs/brainstorm/cs-curriculum-genai-era/decisions/college-0005-stack-guardrail-composition.md`: what the stack guardrail holds, and the guide's shop (D5) is written from it. It holds:
  - an approved store per kind, with the other kinds left silent;
  - the transports and the API standard;
  - the design system;
  - the stand-in data lake and the company data standard;
  - the observability, resilience, compliance and accessibility standards;
  - the performance budget and the agent budget per slice;
  - optionally, the identity source.

  The guardrail is inherited and never authored, and it names no application platform.
- `docs/brainstorm/cs-curriculum-genai-era/decisions/college-0006-decision-records-carry-a-weighted-matrix.md`: a record with more than one candidate carries a weighted matrix. The business weights the rows and the developer scores the cells. An override re-totals the matrix without re-scoring, and one scripted slice has an override flip the result.
- `docs/brainstorm/cs-curriculum-genai-era/decisions/college-0007-two-kinds-of-business-decision.md`: there are two kinds of business decision. Standards are inherited through the guardrail; process decisions are drawn out of the stakeholder by asking. Each lesson says which kind it deals with.
- `docs/brainstorm/cs-curriculum-genai-era/decisions/college-0008-push-back-is-expected-never-prompted.md`: the stakeholder never prompts. An unasked question is the student's miss, and every slice has at least one gap that only a question would surface. This bears on D4: a lesson that lists its questions prompts them.
- `docs/brainstorm/cs-curriculum-genai-era/decisions/college-0009-two-cost-rows-project-and-operational.md`: every matrix has two cost rows, project and operational, each traced to its own source. Deferral is scored as a candidate.
- `docs/brainstorm/cs-curriculum-genai-era/decisions/college-0010-company-posture-scales-the-guardrail.md`: the company posture is set before any scenario and scales every standard. TE-2's set-up uses the startup posture.
- `docs/brainstorm/cs-curriculum-genai-era/decisions/college-0011-domain-chosen-for-regulation-floor-not-scaled.md`: the domain is chosen so that a regulation applies, and the regulation's floor is not scaled by posture. Which regulation is still open.
- `docs/brainstorm/cs-curriculum-genai-era/decisions/college-0012-logic-is-a-foundation-taught-through-play.md`: logic is a foundation taught in year one through play. After that it is used in every artifact and never expanded (D8).
- `docs/brainstorm/cs-curriculum-genai-era/decisions/college-0013-semester-units-stay-semesters.md`: both semester units stay semesters, and persistence pulls in at most one store kind per slice.
- `docs/brainstorm/cs-curriculum-genai-era/expectations/workflows-requirements-scenarios.md` (read in full): the root of the set. The acceptance demonstration has the business as its judge, a failed demonstration becomes the next refinement question, and DevArch is named as the developer harness.
- `docs/brainstorm/cs-curriculum-genai-era/expectations/modularization.md`: DDD. One thing first; after that, a boundary for each new complexity signal, or deliberately none.
- `docs/brainstorm/cs-curriculum-genai-era/expectations/testing.md` (read in full): TDD, self-imposed. Each requirement gets a behavior statement and a test, and declined scope is recorded as untested. The slice sequence needs a moment where scope expands and a moment where it is declined.
- `docs/brainstorm/cs-curriculum-genai-era/expectations/security-and-authorization.md`: the OWASP Top Ten and four paths (the concepts, the identity source, OWASP categories as guardrails, security in the records). Slice 1 has no identity and no second actor.
- `docs/brainstorm/cs-curriculum-genai-era/expectations/ux-ui-standards.md`: three layers. Slice 1 has one screen, built from the design system, with its states stated. Which screen it is goes unnamed.
- `docs/brainstorm/cs-curriculum-genai-era/expectations/data-validation.md`: DDD chapter 9, explicit constraints and specification. Slice 1 has no business rule, and the first named constraint arrives "likely slice 2 or 3".
- `docs/brainstorm/cs-curriculum-genai-era/expectations/data-persistence-and-change.md`: DDD aggregates, CQRS and polyglot persistence, with four purposes and nine store kinds. Slice 1 has one operational store in the shop's relational product. After that, one kind arrives per scripted slice.
- `docs/brainstorm/cs-curriculum-genai-era/expectations/integration-contracts.md`: context mapping, published language and consumer-driven contract tests. Integration enters with the first boundary; an anti-corruption layer and an evolved contract come later.
- `docs/brainstorm/cs-curriculum-genai-era/expectations/operability.md`: SRE practice, tentative. Slice 1 inherits the observability standard in full and has no process decision. The first alert and its runbook come later.
- `docs/brainstorm/cs-curriculum-genai-era/expectations/resilience.md`: stability patterns, tentative. The standard applies trivially in slice 1. The first tolerance is asked at the first boundary, and a scripted outage comes later.
- `docs/brainstorm/cs-curriculum-genai-era/expectations/performance-and-scale.md`: load testing against a budget, tentative. Slice 1 serves a small number. There is one scripted growth event, and the dive names three forms it can take: the practice merges with three others, a hospital group adopts the system, January arrives.
- `docs/brainstorm/cs-curriculum-genai-era/expectations/privacy-and-compliance.md`: the regulation itself. Slice 1 classifies the patient's name and keeps it out of the logs. Retention, de-identifying data for the lake and a staged breach come later. Which regulation is open.
- `docs/brainstorm/cs-curriculum-genai-era/expectations/accessibility.md`: WCAG or the law that adopts it, met by the design system. Slice 1's one screen is checked, and a named user who needs more than the floor comes later.
- `docs/brainstorm/cs-curriculum-genai-era/expectations/change-management.md`: from continuous delivery to formal change control, with the posture picking the point (tentative). Slice 1 lands under the startup posture. A posture shift is proposed, not decided.
- `docs/brainstorm/cs-curriculum-genai-era/expectations/cost.md`: cost is "two rows in slice 1's first matrix" and in every matrix after it. This sits against option evaluation's later entry point, which is why it is on Phase 2's agenda.
- `docs/brainstorm/cs-curriculum-genai-era/expectations/option-evaluation.md`: a weighted matrix with Harvey balls. It enters at the first record with more than one candidate, "likely the first kind choice or the identity source".
- `docs/brainstorm/cs-curriculum-genai-era/expectations/logic.md`: a foundation with no slice in year one. Its proofs are those of play: a game's rules written as constraints, and a text game narrated as intent, result and divergence.
- `docs/brainstorm/cs-curriculum-genai-era/expectations/reading-code.md`: a step in every slice, between the build and the demonstration. The three moments are aligned, misaligned and caught, and trusted wrongly.
- Product ADRs not consulted (no Scope intersection): none. The repository has no ADRs.

## Owner decisions this plan rests on

Each decision is the owner's. The plan states a recommendation and an alternative for each and settles none of them. The questions on each walk's agenda (see "Material by slice, and each walk's agenda") are curriculum design decisions too: the plan lists them with the sources that bear on them, and the session running the walk brings a recommendation and an alternative to each one when it asks.

- **D1. Where the guide lives and what it is called** (settled at plan approval).
  - Recommendation: a top-level `guide/` folder, laid out as follows:
    - `guide/README.md` is the entry page and holds the map.
    - `guide/shop.md` is the stack guardrail the reader inherits.
    - Each slice has its own folder (`guide/slice-1/` and so on), holding the slice page, the stakeholder brief, the debrief, and one file per lesson named by its dive's slug.

    The working title is "Beyond the Code", for the owner to replace. College-0001 keeps "the whole body of work" inside the brainstorm folder, and the earlier review of this plan flagged that a top-level guide sits outside it. Under this recommendation the guide counts as reader-facing material derived from the design, not as design work. The owner decides whether to record that as a college- record amending college-0001.
  - Alternative: `docs/brainstorm/cs-curriculum-genai-era/guide/`, inside the folder college-0001 names. That needs no amendment, at the cost of a longer path in the share link.
  - The paths in the phases assume the recommendation. Under the alternative they are rewritten before Phase 1 starts.
- **D2. Where walk output is recorded** (settled at plan approval).
  - Recommendation: each walk is a thought exercise appended to `overview.md` in TE-2's form, with one row per roster candidate, numbered TE-3 onward (the next free number).
    - A decision the owner confirms becomes a college- record, numbered next after college-0013, and gets a row in the brainstorm README's decision log.
    - A question the owner leaves open becomes the next Q in overview.md's Open Questions, with its owner named as Q-1 to Q-7 are.
  - Alternative: a `slices/` folder in the brainstorm, with one design file per slice. That would also give TE-2's G-5 ("the professor's script has no home") a home, which TE-2 left as a proposal for the owner.
- **D3. "Event hub"** (settled at plan approval). The owner asked where the "event hub" is. The repository never says "event hub". It says "event streams" (a store kind: college-0005 and the persistence dive) and "events on the stream" (a transport: college-0005 and the integration dive).
  - Recommendation: the guide uses the repository's two terms. If the owner confirms "event hub" means the same thing, the guide mentions it once as another name the reader may meet.
  - Alternative: "event hub" as the guide's term throughout, with the repository's terms in the source notes.
- **D4. What the guide carries in place of the professor's script** (ruled at the Phase 1 pilot review). The pilot is written to the recommendation, so that the owner rules on something concrete. Under college-0008 the stakeholder volunteers nothing, and the questions a student asks unprompted are what gets graded, so a lesson that lists its questions prompts them. The professor's script must stay out of the students' view, as recorded in TE-2 under gap G-5.
  - Recommendation: each slice gets two files.
    - A stakeholder brief, which the reader hands to an AI chat to play the unforthcoming stakeholder, without reading it first. It holds the scenario paragraph, the answers the stakeholder gives only when asked, and what the stakeholder never volunteers.
    - A debrief, read after the acceptance demonstration. It lists the questions nobody prompted, so the reader can score "found n of N" (R-2's phrasing).

    Each lesson's "Ask before you build" section says how many unprompted questions the lesson holds, but not what they are. All of this is labelled as the guide's own, untested translation (R-1).
  - Alternative: the mock's open list of questions in each lesson. It is simpler to read, but it tells the reader what college-0008 says they must find for themselves.
- **D5. The reader's shop** (its shape ruled at the pilot review; its open items settled in Phase 2).
  - Recommendation: the guide supplies one shop, which the reader inherits and does not author. It is written from college-0005's list and TE-2's set-up: a startup posture, a clinic under health-privacy law, the relational and cache kinds approved, and the rest silent. It names products only where college-0005 names them as examples. Phase 2 settles with the owner whatever the design leaves open for a reader with no professor.
  - Alternative: the reader writes their own guardrail. That turns a standard the reader should inherit into one the reader writes, against college-0005 and college-0007.
- **D6. The lesson template, the slice page and the voice** (ruled at the pilot review).
  - Recommendation for the lesson: the mock's ten sections, in its order:
    1. Objective.
    2. You start with.
    3. Learn first (the named discipline's vocabulary).
    4. Work through it (numbered steps, each naming the artifact it produces).
    5. What you hand in.
    6. How you know it is right.
    7. The trap.
    8. Ask before you build (per D4).
    9. Runs into.
    10. Where it deepens.

    They are followed by the fixed status line and "Where this comes from". There is one lesson per deep dive per slice, so security and authorization share a lesson as they share a dive.
  - Recommendation for the slice page: the scenario; what you start with; the run order across the slice's lessons; and the focus areas absent from the slice (D9). In the run order, the statements come before the build, the reading step comes after it, and the acceptance demonstration and the landing of the change come last (per the overview's first slice and college-0004).
  - Recommendation for the voice: second person, plain words, short paragraphs.
  - Alternative: the mock's template unchanged, with separate lessons for security and for authorization, as the overview's expectation table lists them.
- **D7. The pilot lessons and the pilot's place** (settled at plan approval).
  - Recommendation: two slice-1 lessons, written before the slice-1 check, because the template defines what "enough material" means for that check and for every later one.
    - Testing (TDD) is a process the reader carries out.
    - Data persistence and change (DDD aggregates, the nine store kinds, the shop's approved relational product) is a standard the reader inherits.

    Together they cover both kinds of business decision (college-0007).
  - Alternative: run the slice-1 check first, so the pilot carries no "Not yet settled" lines; or pilot Workflows, requirements and scenarios (the root of the set) alongside Testing.
- **D8. Logic** (ruled in Phase 2). College-0012 makes logic a foundation taught in year one through play. After year one it is used in every artifact and never expanded.
  - Recommendation: one "before you start" lesson, drawn from the logic dive's proofs (a game's rules written as constraints; a text game narrated as intent, result and divergence). No logic lesson inside a slice, and one line on each slice page naming where logic is used.
  - Alternative: no logic lesson; the entry page names logic as the foundation and links its dive.
- **D9. A focus area absent from a slice** (ruled in Phase 2).
  - Recommendation: no lesson page. The slice page lists the area with the line the reader records about why it is absent. This follows TE-2's proposal that correctly absent is a passing result, and is labelled a proposal unless the owner decides it.
  - Alternative: a short lesson for each absent area, so that every cell of the map links to a page.
- **D10. Form, host and timing of publishing** (settled at the start of the publishing phase).
  - Recommendation: GitHub Pages from main, using GitHub's built-in Jekyll build and configured by one root `_config.yml` that keeps `docs/context/` and `docs/work/` off the site. No workflow and no local toolchain. Publishing stays the plan's last phase, though the owner may move it to any point after slice 1 is complete.
  - Alternative: no site. The share link is the GitHub-rendered `guide/` folder, set as the repository's homepage.
  - Either way, enabling Pages, setting the homepage and adding the root README pointer happen only on the owner's explicit go-ahead.
- **D11. Tooling** (settled at plan approval; revisited at publishing).
  - Recommendation: none. Links and wording are checked by hand with grep and reading, and the only file added at publishing is at most the one `_config.yml`.
  - Alternative: a small committed link-check script, which would be the repository's first tooling.
- **D12. Visibility before publishing** (settled at plan approval). The repository is public, so guide pages pushed to main can be read before publishing.
  - Recommendation: work on main. Nothing points to the guide until publishing adds the README line.
  - Alternative: a `guide` branch, merged at publishing.

## Sizing

- A slice has at most seventeen lessons: one per deep dive, minus logic (D8).
- A writing session carries up to eight lessons. Each lesson draws on its dive, the slice's walk record and the decision records it cites, and eight lessons with their sources fill one session's context with room left for the checks.
- A slice with more than eight lessons takes two writing phases.
- A walk is one session. A walk that does not finish leaves its phase CURRENT, with its remaining agenda listed in the walk record.

## The enough-material test

A focus area in a slice has enough material for a lesson when the sources, or a walk ruling the owner confirmed, supply all six of these:

1. What the reader starts with, from the shop and from earlier slices.
2. What the reader states and produces, as artifacts whose form is known.
3. The verdict that judges it.
4. The trap: what an unstated requirement leaves to the agent's guess.
5. The gaps this lesson sets, and the stakeholder's answers to them.
6. What it runs into in this slice.

A focus area that has none of these is recorded as deliberately absent, with the reason. One that has some but not all is a gap, and goes on the walk's agenda.

## How a walk runs

- The session asks one question at a time. Each is a selective prompt: the question; the options, with what follows from each; and the session's recommendation and why. Then it waits. It never answers its own question, and never takes silence as a ruling.
- Each ruling is written into the walk record before the next question is asked.
- A ruling that changes the curriculum design becomes a college- record only once the owner has confirmed the record's wording. A ruling about the guide alone is recorded in `docs/work/curriculum-into-developer-guide/lesson-template.md`.
- A question the owner defers goes to overview.md's Open Questions, with its owner named.
- The walk record covers all nineteen candidates in TE-2's form. Each row gives what the candidate is in this slice and a verdict: Holds, Deliberately absent, or a gap number. TE-2 gives security and authorization one shared row, so a walk table has eighteen rows unless the owner splits that one.

## Material by slice, and each walk's agenda

**Slice 1: well specified, with known gaps (Phase 2 walks them).**
The overview's "prove a slice, then expand" defines slice 1: one scenario, one capability, one thing with one invariant, one behavior statement, one test as verdict, one agent build, one acceptance demonstration, and no bounded context. Each dive's expansion budget says what its focus area is in slice 1. The agenda:

1. Is there a decision with more than one candidate in slice 1? The cost dive says cost is "two rows in slice 1's first matrix". The option-evaluation dive has the matrix enter at the first record with more than one candidate, "likely the first kind choice or the identity source", and TE-2 places the first matrices (cache and identity) in slice 3. The answer settles whether slice 1 has cost and option-evaluation lessons. Whenever the first matrix arrives, one reader also needs to know who weights its rows, and where the two cost rows come from:
   - College-0006 splits the matrix so that the business weights and the developer scores, and says that a matrix filled by one person defeats the split.
   - College-0009 traces the project row to a delivery timeline and the agent budget, and the operational row to a run-cost tolerance or a price.
   - The stakeholder brief could carry the business's weights and the timeline, given only when asked.
2. What the one screen is, and which of its states are stated. The UX/UI dive gives slice 1 one screen, built from the design system, with its states stated.
3. Slice 1's set gap or gaps, and the stakeholder's answers to them. College-0008 requires at least one gap per slice, and none is named for slice 1; the testing dive's example, two receptionists booking the same slot, is one candidate. The answers become the content of the slice-1 stakeholder brief.
4. The acceptance demonstration for one reader. Who plays the receptionist, who judges, and how a failed demonstration becomes the next refinement question (the workflows dive; TE-1's G-3; TE-2's G-7).
5. What the shop leaves open for a reader with no professor:
   - The application platform the agent builds in. College-0005 lists stores, transports and standards, but no language or runtime.
   - The agent and its harness. The workflows dive names DevArch as the developer harness.
   - Which design system.
   - Which regulation. The privacy dive says it follows the domain, and the clinic implies health-privacy law.
   - Which accessibility standard: WCAG, or the law that adopts it.
   - The company data standard, and whether slice 1 publishes to the lake.
   - The agent budget per slice.
   - Where a request to change a standard goes when there is no guardrail owner to receive it. Under college-0005 and college-0007, a standard changes only by a request to its owner, never by a requirement, and later lessons depend on this: a store kind the shop lacks, a design-system deviation, and an accessibility request.
6. Security in slice 1. Either thin (the shop's security records, and an OWASP category on the one input) or deliberately absent (the security dive: no identity, no second actor).
7. Integration, resilience and performance in slice 1. Each is either thin or deliberately absent:
   - Integration has no boundary to cross.
   - Resilience: the standard "applies trivially".
   - Performance: slice 1 "inherits the budget and serves the small number". The performance dive gives that number as one receptionist and forty bookings a day.
8. The form of what slice 1's lessons hand in. The brainstorm README says the form of each cohort-system file is "not yet designed". What is already settled:
   - The decision record, in part, by college-0006, college-0009 and college-0011.
   - The alignment verdict, by college-0004: aligned or misaligned, with the structure and the contradicted statement named.
   - The out-of-scope record, by the testing dive.
9. D8 and D9.
10. Every "Not yet settled" item the pilot listed.

**Slice 2: thin; it needs a full walk (Phase 5).**
The design says three things about slice 2: a second scenario collides with the first; the first boundary arrives in slice 2 or 3 (college-0003), together with the first contract (the integration dive); and testing deepens. Most dives state nothing for slice 2. The agenda:

1. The second scenario. TE-1 used the walk-in as the scenario that collides with the first. The overview's slice diagram and TE-2 put the walk-in in slice 3, and TE-2 assumes slice 2 drew the first boundary. The owner either names a scenario for slice 2, or moves the walk-in to slice 2 and has slice 3 re-walked.
2. Whether the first bounded context arrives in slice 2: the complexity signal named, the context itself (TE-1 named it Scheduling), and its invariants.
3. The first contract: what crosses the boundary, in the published language, at the interface; the context-map relationship; and the integration dive's point that boundaries inside one monolith count.
4. How testing deepens: more verdicts, and whether the testing dive's first push-back moment, where scope expands or is declined, lands here.
5. The remaining candidates, one at a time, each stated or deliberately absent. Leads from the dives:
   - Validation's first named constraint arrives "likely slice 2 or 3".
   - Resilience's first tolerance is asked "at the first boundary, when there is a provider to lose".
   - Change management's process side arrives with the first change that touches the receptionist.
   - Operability's first process decision arrives with the first failure the business feels.
6. Slice 2's set gaps and the answers the stakeholder volunteers. G-6 proposes a stated number of gaps per slice.
7. Any change to what TE-2 assumed slice 3 inherits, listed for Phase 7.

**Slice 3: walked in full by TE-2; it needs a check (Phase 7).**
The agenda:

1. TE-2 re-read row by row against slices 1 and 2 as they were recorded, starting with its line "inherited from slices 1 and 2".
2. G-5 to G-8 and the "correctly absent" generalization, each ruled or left as a proposal, with what the guide does in the meantime:
   - G-5 bears on the stakeholder brief.
   - G-6 bears on the six unprompted questions, and on identity arriving in the same slice.
   - G-7 bears on who plays the receptionist and the clinician at the demonstration.
   - G-8 is Q-7.
3. The day list, where the sources disagree. In TE-2's row 8 the day list is answered from the write shape at forty bookings a day, and a cache is considered and rejected in a matrix. In the persistence dive, under "a purpose placed correctly", the day list is a read model derived from the operational store. The owner rules which one slice 3 teaches.
4. The identity source. Either the reader's own decision record, with a matrix, or fixed in the shop for early slices (G-6's proposal; the security dive).
5. Which of slice 3's set gaps (TE-2 counts six) the stakeholder volunteers.

**Later slices: triggers only, no sequence (Phase 10).**
No source gives a slice sequence, a scenario per slice or a count; Q-7 is open. The triggers the dives name:

- **Persistence**, at most one store kind per slice: patient search brings text search, the day list a cache, a referral network a graph, appointment reminders time series, the lake feed an event stream, and scanned referrals blob storage.
  - Also: a kind considered and rejected; a kind the shop lacks; the first read model; the analytics obligation; and the first migration under the change standard.
- **Integration**: a word that changes meaning across a boundary; an internal contract enforced; the first external system behind an anti-corruption layer; the first evolved contract.
- **Operability**: the first process decision; the first alert and its runbook, followed cold by someone else; the rejected-input question.
- **Resilience**: queue or refuse; a scripted outage, with recovery asserted on the real path; the paper fallback keyed back in.
- **Performance**: the growth event. The performance dive names three forms it can take (the practice merges with three others, a hospital group adopts the system, January arrives); which one the guide uses is not decided.
- **Privacy**: retention asserted across every store; de-identified data to the lake; a staged breach; a field nobody classified.
- **Accessibility**: a named user who needs more than the floor; a request, not a deviation.
- **UX/UI**: the full set of states, navigation and responsive behavior; a deviation requested.
- **Validation**: a specification used twice; a format rule left to the design system.
- **Security**: OWASP categories as the surface grows; the cross-role security statement.
- **Testing**: scope expanded and scope declined.
- **Change management**: a breaking contract rolled out by expand-and-contract; rollback on the real path; the posture shift (proposed, not decided).
- **Cost and option evaluation**: the override that flips a matrix (college-0006); the growth event's record; a scope that does not fit the timeline; the agent's spend stated; a weight with no provenance; an inherited matrix.
- **Modularization and reading code**: a boundary for each new signal, or none; a misaligned build caught; a build trusted wrongly.

The agenda:

1. The ordered sequence of later slices, with a scenario for each.
2. Where each trigger and each scripted obligation lands, or a record that it is left out of the guide.
3. How many later slices the guide carries.
4. Whether this walk is the year-four walk still listed as wanted on the progress checklist.

## Writing rules for every writing phase

- **Sources.** Every claim traces to a dive, `overview.md`, a decision record, `risks.md`, or a walk ruling the owner confirmed. No new evidence, statistics, hiring claims, scenario details, numbers or product names. A trap is written as what an unstated requirement leaves to the agent's guess, never as an error a given model is sure to make (R-3).
- **Employers.** A dive's account of what the corporate acceptor holds the graduate to is the design's position, not employer evidence. The guide phrases it as "this design holds that...".
- **Status line.** Every guide page carries the same fixed status line: this comes from an unfinished design that has not been tested with employers.
- **Coding.** The guide never tells the reader to stop learning to code. The entry page says openly that the design goes further than the guide on this point: it neither teaches inner code nor has the graduate read it (Q-1, college-0004). The entry page also says that the employer side of that position is unverified (R-4), and that the guide does not follow the design there.
- **Solo translations.** These are the guide's own translations and untested (R-1), and are labelled so on each page that uses them:
  - an AI chat plays the stakeholder;
  - the reader holds every role, and reads the agent's structure alone at the reading step;
  - the guide's shop stands in for the professor's guardrail;
  - the brief and the debrief stand in for the professor's script.

  The words cohort, professor and semester appear only in source notes.
- **Names.** The named disciplines and the stack items appear by name:
  - DDD, TDD and the OWASP Top Ten;
  - CQRS and polyglot persistence, with the nine store kinds named one by one;
  - context mapping, published language, consumer-driven contract tests and the anti-corruption layer;
  - SRE practice, stability patterns, and load testing against a budget;
  - WCAG;
  - the weighted matrix with Harvey balls;
  - the stack guardrail.

  A discipline its dive marks as tentative is called tentative.
- **Proposals.** A proposal that has not been decided appears only as a proposal, unless a walk records the owner's ruling. This covers G-5 to G-8, the "correctly absent" generalization, the posture shift and the game-design capstone.
- **Missing material.** In a draft, missing material is marked with a line beginning "Not yet settled:" and is never filled in by the writer. A finished slice carries no such line.
- **Source notes.** Each lesson ends with "Where this comes from", linking its dive, the decision records it draws on, and the walk record.
- **Phone-readable.** Short paragraphs. The entry page's map is the only wide table, and each slice page repeats its column of the map as a list. No raw HTML, and only relative links.
- **What stays untouched.** No writing phase edits `PRIMER.md`, a dive or a decision record. Walk phases add to `overview.md`, the decision records and the brainstorm README only what the owner confirmed.

## Phases

### Phase 1: Pilot the lesson plan on slice 1: template, map, shop, slice page and two lessons
- **Tier**: Medium
- **Budget**: 250
- **Domain focus**: The lesson-plan form and its voice, and the guide's spine of shop, slice and lesson. Also how a cohort slice translates for one developer working with an AI agent.
- **Entry state**: This plan is approved with D1, D2, D3, D7, D11 and D12 settled; no guide folder exists.
- **Deliverable**: (1) `docs/work/curriculum-into-developer-guide/lesson-template.md` (new), a working file that is never published. It holds the lesson sections and slice-page sections under D6's recommendation, the run order of a slice, the enough-material test, the writing rules and the solo translations (D4, D5), plus a place for the owner's dated rulings and a list of every "Not yet settled" item for Phase 2. (2) `guide/README.md` (new), the entry page. It says what the guide is and is not, and carries the status line, the stack guardrail in brief, and the map of focus areas by slice, with each area's named discipline. In the map, the slice 1 and slice 3 cells come from the sources, the slice 2 cells say "not yet designed", and the later-slice cells come from the dives' triggers. Only the two pilot lessons are linked. The page also has "How sure is this" (R-4, keep learning to code, the design goes further) and "Where this comes from", linking `PRIMER.md` and the brainstorm overview. (3) `guide/shop.md` (new), the stack guardrail the reader inherits, written from college-0005 and TE-2's set-up. (4) `guide/slice-1/README.md` (new), the slice page: the scenario as the sources state it, what you start with, the run order, the build, the reading step and the acceptance demonstration. (5) The two pilot lessons, `guide/slice-1/testing.md` (new) and `guide/slice-1/data-persistence-and-change.md` (new). Each has every template section, and its "Ask before you build" section is written to D4's recommendation. Material the sources lack is marked "Not yet settled:" everywhere, never filled.
- **Files**: `guide/` (new), `guide/slice-1/` (new), `docs/work/curriculum-into-developer-guide/lesson-template.md` (new)
- **Exit state**: The six files exist. The owner has read the entry page, the shop, the slice page and both lessons, and has ruled on D4, D5 and D6, each ruling recorded in the template file with its date. The template and the voice are frozen for every later writing phase, and every "Not yet settled" line in the pilot files appears on Phase 2's agenda in the template file.
- **Demonstration**: The owner reads `guide/README.md`, `guide/shop.md`, `guide/slice-1/README.md` and both lessons, and gives the D4, D5 and D6 rulings, which are recorded in the template. `grep -rn -i -E 'cohort|professor|semester' guide/` prints no line outside a source note. `grep -rn 'Not yet settled' guide/` prints only lines whose items are on Phase 2's agenda. Every relative link in the pilot files resolves, checked by hand.
- **Demonstrated**: 
- **Status**: CURRENT (since 2026-12-17)

### Phase 2: Walk slice 1 with the owner until every lesson has its material
- **Tier**: Small
- **Budget**: 100
- **Domain focus**: Slice 1 of the clinic appointment desk, walked through all nineteen candidates, together with the shop's open items.
- **Entry state**: Phase 1 is DONE, the template is frozen, and Phase 2's agenda is listed in the template file.
- **Deliverable**: A facilitated walk, run one question at a time as "How a walk runs" describes, covering the slice 1 agenda in "Material by slice" and every "Not yet settled" item from Phase 1. It is recorded under D2's ruling: under the recommendation, as the next thought exercise in `docs/brainstorm/cs-curriculum-genai-era/overview.md`, in TE-2's form. Each decision the owner confirms is written as a college- record in `docs/brainstorm/cs-curriculum-genai-era/decisions/` and added to the decision log in `docs/brainstorm/cs-curriculum-genai-era/README.md`. Each question the owner leaves open is added to overview.md's Open Questions, with its owner named. The rulings on D8 and D9 and the slice-1 lesson list, in run order, go into the template file. No guide file is written in this phase.
- **Files**: `docs/brainstorm/cs-curriculum-genai-era/overview.md`, `docs/brainstorm/cs-curriculum-genai-era/README.md`, `docs/brainstorm/cs-curriculum-genai-era/decisions/`, `docs/work/curriculum-into-developer-guide/lesson-template.md`
- **Exit state**: The walk record covers all nineteen candidates, each with a verdict. Every candidate that holds passes the enough-material test from the sources or the walk. Every agenda item has the owner's ruling or an Open Questions entry with an owner. The slice-1 lesson list is fixed in the template file.
- **Demonstration**: The walk record in `docs/brainstorm/cs-curriculum-genai-era/overview.md`, read row by row, shows all nineteen candidates, each with a verdict. `ls docs/brainstorm/cs-curriculum-genai-era/decisions/` lists each college- record this phase wrote, and each one has a row in the decision log of `docs/brainstorm/cs-curriculum-genai-era/README.md`. The slice-1 lesson list in the template names every candidate the walk marked as holding.
- **Demonstrated**: 
- **Status**: PENDING

### Phase 3: Write slice 1's brief, debrief and first lessons
- **Tier**: Large
- **Budget**: 400
- **Domain focus**: The first lessons in slice 1's run order. They cover what the reader states before the build: the scenario, the one thing and its invariant, the behavior statement, the screen, the classification and the records, as far as the walk's lesson list reaches.
- **Entry state**: Phase 2 is DONE and the slice-1 lesson list is fixed.
- **Deliverable**: Update `guide/shop.md`, `guide/slice-1/README.md` and the two pilot lessons to the walk's rulings, removing their "Not yet settled" lines. Write `guide/slice-1/stakeholder-brief.md` (new) and `guide/slice-1/debrief.md` (new) from the walk record under D4's ruling, or whatever form that ruling names. Then write the first eight remaining lessons on the slice-1 lesson list, in run order (all of them, if eight or fewer remain), each as `guide/slice-1/<dive-slug>.md` from its dive and the walk record, to the frozen template. The entry page's map gains a link to each lesson.
- **Files**: `guide/`
- **Exit state**: The shop, the slice page, the brief and the debrief carry no "Not yet settled" line. Each lesson written so far has every template section, the status line and "Where this comes from", and the map links every slice-1 lesson written so far.
- **Demonstration**: `grep -rn 'Not yet settled' guide/shop.md guide/slice-1/` prints nothing. `grep -rn -i -E 'cohort|professor|semester' guide/` prints no line outside a source note. Each lesson written in this phase, read against the template, has every section in order.
- **Demonstrated**: 
- **Status**: PENDING

### Phase 4: Write slice 1's remaining lessons and review slice 1 with the owner
- **Tier**: Large
- **Budget**: 400
- **Domain focus**: The rest of slice 1's run order, as far as the walk's lesson list reaches: the build under the shop's standards, the reading step, the acceptance demonstration and the change landing. Then slice 1 read as one piece.
- **Entry state**: Phase 3 is DONE.
- **Deliverable**: The remaining lessons on the slice-1 lesson list, and, if D8 is ruled as recommended, `guide/before-you-start.md` (new). The debrief's count per lesson is made final. Slice 1 is read as one: each lesson's "You start with" and "Runs into" must agree with the slice page and with the other lessons. The owner then reads or works through slice 1 and gives a verdict, which is recorded with its date in the template file.
- **Files**: `guide/`
- **Exit state**: Every lesson on the slice-1 lesson list exists, and no slice-1 file carries a "Not yet settled" line. The owner's verdict on slice 1 is recorded.
- **Demonstration**: `ls guide/slice-1/` lists the slice page, the brief, the debrief and one file for each lesson on the slice-1 lesson list. `grep -rn 'Not yet settled' guide/slice-1/` prints nothing. The owner's verdict on slice 1 is in the template with its date.
- **Demonstrated**: 
- **Status**: PENDING

### Phase 5: Walk slice 2 with the owner until its lessons can be written
- **Tier**: Medium
- **Budget**: 250
- **Domain focus**: Slice 2: the second scenario, the first collision, and the first bounded context with its contract.
- **Entry state**: Phase 4 is DONE.
- **Deliverable**: A facilitated walk over the slice 2 agenda in "Material by slice", recorded the way Phase 2's walk was. It produces college- records for the decisions the owner confirms, Open Questions entries for what the owner leaves open, and the slice-2 lesson list in run order in the template file. It also lists every change to what TE-2 assumed slice 3 inherits. If the slice-2 lesson list holds more than eight lessons, the main session re-runs the session planner on this plan to split Phase 6 in two before Phase 6 starts.
- **Files**: `docs/brainstorm/cs-curriculum-genai-era/overview.md`, `docs/brainstorm/cs-curriculum-genai-era/README.md`, `docs/brainstorm/cs-curriculum-genai-era/decisions/`, `docs/work/curriculum-into-developer-guide/lesson-template.md`
- **Exit state**: The walk record covers all nineteen candidates, each with a verdict. Each of the second scenario, the slice where the first boundary arrives, and the first contract has the owner's ruling or an Open Questions entry with an owner. The slice-2 lesson list is fixed in the template file.
- **Demonstration**: The new walk record in `docs/brainstorm/cs-curriculum-genai-era/overview.md`, read row by row, shows all nineteen candidates, each with a verdict. `ls docs/brainstorm/cs-curriculum-genai-era/decisions/` lists each college- record this phase wrote, each with a row in the README's decision log. The template file names the slice-2 lesson list.
- **Demonstrated**: 
- **Status**: PENDING

### Phase 6: Write slice 2's lessons
- **Tier**: Large
- **Budget**: 400
- **Domain focus**: Slice 2's slice page, its brief and debrief, and its lessons, from the Phase 5 walk record.
- **Entry state**: Phase 5 is DONE, and the slice-2 lesson list holds eight lessons or fewer (a longer list means this phase was split when Phase 5 completed).
- **Deliverable**: `guide/slice-2/README.md` (new), `guide/slice-2/stakeholder-brief.md` (new), `guide/slice-2/debrief.md` (new), and each lesson on the slice-2 lesson list as `guide/slice-2/<dive-slug>.md`, written to the frozen template. The entry page's slice-2 column is filled from the walk record and links each lesson. The owner reads or works through slice 2 and gives a verdict, which is recorded in the template file.
- **Files**: `guide/`, `guide/slice-2/` (new)
- **Exit state**: Every lesson on the slice-2 lesson list exists, no slice-2 file carries a "Not yet settled" line, and the owner's verdict on slice 2 is recorded.
- **Demonstration**: `ls guide/slice-2/` lists the slice page, the brief, the debrief and one file for each lesson on the slice-2 lesson list. `grep -rn 'Not yet settled' guide/slice-2/` prints nothing. The owner's verdict on slice 2 is in the template with its date.
- **Demonstrated**: 
- **Status**: PENDING

### Phase 7: Check slice 3 against TE-2 with the owner
- **Tier**: Small
- **Budget**: 100
- **Domain focus**: Slice 3, the walk-in and the clinician's day list, as TE-2 walked it. The check is against what slices 1 and 2 now hold.
- **Entry state**: Phase 6 is DONE.
- **Deliverable**: A facilitated check over the slice 3 agenda in "Material by slice", recorded the way the earlier walks were. Every TE-2 row is confirmed or changed. G-5 to G-8 and the day-list question each get a ruling or an Open Questions entry. College- records are written for the decisions the owner confirms. The slice-3 lesson list, in run order, goes into the template file. If that list holds more than eight lessons, Phases 8 and 9 divide it in run order. Otherwise Phase 9 carries only the slice-3 review.
- **Files**: `docs/brainstorm/cs-curriculum-genai-era/overview.md`, `docs/brainstorm/cs-curriculum-genai-era/README.md`, `docs/brainstorm/cs-curriculum-genai-era/decisions/`, `docs/work/curriculum-into-developer-guide/lesson-template.md`
- **Exit state**: Each of the nineteen candidates in TE-2's table is marked confirmed or changed in the new walk record. G-5, G-6, G-7, G-8 and the day-list question each have the owner's ruling or an Open Questions entry with an owner. The slice-3 lesson list is fixed in the template file.
- **Demonstration**: The new walk record in `docs/brainstorm/cs-curriculum-genai-era/overview.md`, read row by row, shows all nineteen of TE-2's candidates marked confirmed or changed, and an entry for each of G-5 to G-8 and the day list. The template file names the slice-3 lesson list.
- **Demonstrated**: 
- **Status**: PENDING

### Phase 8: Write slice 3's brief, debrief and first lessons
- **Tier**: Large
- **Budget**: 400
- **Domain focus**: Slice 3's first lessons in run order: the second actor's authorization and identity, the first named constraint, the day list, and the screens.
- **Entry state**: Phase 7 is DONE.
- **Deliverable**: `guide/slice-3/README.md` (new), `guide/slice-3/stakeholder-brief.md` (new) and `guide/slice-3/debrief.md` (new), then the first eight lessons on the slice-3 lesson list in run order, each as `guide/slice-3/<dive-slug>.md`. The entry page's slice-3 column is updated to the walk record and links each lesson.
- **Files**: `guide/`, `guide/slice-3/` (new)
- **Exit state**: The slice-3 page, brief and debrief exist with no "Not yet settled" line, each lesson written has every template section, and the map links them.
- **Demonstration**: `grep -rn 'Not yet settled' guide/slice-3/` prints nothing. `grep -rn -i -E 'cohort|professor|semester' guide/slice-3/` prints no line outside a source note. Each lesson written in this phase, read against the template, has every section in order.
- **Demonstrated**: 
- **Status**: PENDING

### Phase 9: Write slice 3's remaining lessons and review slice 3 with the owner
- **Tier**: Large
- **Budget**: 400
- **Domain focus**: The rest of slice 3's run order, then slice 3 read as one piece.
- **Entry state**: Phase 8 is DONE.
- **Deliverable**: The remaining lessons on the slice-3 lesson list, if any. Slice 3 is read as one, with "You start with" checked against slices 1 and 2 as written. The owner reads or works through slice 3 and gives a verdict, which is recorded in the template file.
- **Files**: `guide/`
- **Exit state**: Every lesson on the slice-3 lesson list exists, no slice-3 file carries a "Not yet settled" line, and the owner's verdict on slice 3 is recorded.
- **Demonstration**: `ls guide/slice-3/` lists the slice page, the brief, the debrief and one file for each lesson on the slice-3 lesson list. `grep -rn 'Not yet settled' guide/slice-3/` prints nothing. The owner's verdict on slice 3 is in the template with its date.
- **Demonstrated**: 
- **Status**: PENDING

### Phase 10: Settle the later-slice sequence with the owner and extend this plan
- **Tier**: Medium
- **Budget**: 250
- **Domain focus**: The slices after slice 3: their order, their scenarios, and where each trigger and scripted obligation from the dives lands.
- **Entry state**: Phase 9 is DONE.
- **Deliverable**: A facilitated walk over the later-slice agenda in "Material by slice", recorded the way the earlier walks were. It places every trigger listed there in a slice, or records it as left out of the guide. It places each scripted obligation (the gap per slice, the override that flips a matrix, the growth event, and the posture shift if the owner adopts it), and states how many later slices the guide carries. Then the main session re-runs the session planner on this plan, which adds a walk phase where a later slice's material is short and the writing phases for each later slice. The new phases go before the publishing phase, which stays last.
- **Files**: `docs/brainstorm/cs-curriculum-genai-era/overview.md`, `docs/brainstorm/cs-curriculum-genai-era/README.md`, `docs/brainstorm/cs-curriculum-genai-era/decisions/`, `docs/work/curriculum-into-developer-guide/plan.md`
- **Exit state**: The walk record lists the later slices in order, each with its scenario. Every trigger is placed or recorded as left out, and the count of later slices is stated, or the owner deferred it and that is recorded as an Open Question. This plan holds the new phases.
- **Demonstration**: The new walk record in `docs/brainstorm/cs-curriculum-genai-era/overview.md` lists the later slices in order, and every trigger in this plan's later-slices material appears in it, placed or left out. `bash ~/.claude/scripts/plan-check.sh docs/work/curriculum-into-developer-guide/plan.md` exits 0 on the extended plan, or its surviving findings are listed in the Demonstrated line.
- **Demonstrated**: 
- **Status**: PENDING

### Phase 11: Publish the guide as a phone-readable share link
- **Tier**: Small
- **Budget**: 100
- **Domain focus**: Getting the guide to its readers: the published form, the repository's front-door pointer, and the share link.
- **Entry state**: Every phase before this one is DONE. The owner has given explicit go-ahead to publish and has settled D10 and D11. Under D12's alternative, the guide branch is merged.
- **Deliverable**: Under D10's recommendation: `_config.yml` (new) at the repository root (a site title, a theme GitHub Pages supports, and an exclude list that keeps `docs/context/` and `docs/work/` off the site), and GitHub Pages enabled from main, by the owner or with the owner's go-ahead. Under the alternative, no file is added. Under either: one line in the root `README.md` pointing students and new developers to the guide, beside the existing line that points faculty to `PRIMER.md`; the repository homepage set to the share link; and each lesson's "Where this comes from" links resolving in the published form.
- **Files**: `_config.yml` (new), `README.md`, `guide/`
- **Exit state**: The share link opens the guide's entry page, session records and plan files are not part of any published site, and the root README points to the guide. `PRIMER.md` is unchanged.
- **Demonstration**: The owner opens the share link on a phone and reads the entry page, one slice page and two lessons, following their links, without scrolling body text sideways. An HTTP request for the share link returns status 200. Under the recommended form, a request for a session record's path on the site returns 404.
- **Demonstrated**: 
- **Status**: PENDING
