# 📘 Volume 9 — Software Engineering

> High-yield definitions: SDLC models, Agile/Scrum, testing types, Git, UML. Mostly conceptual MCQ and short-answer marks.

## Table of Contents
1. [Software Engineering Basics](#1-software-engineering-basics)
2. [SDLC & Models](#2-sdlc--models)
3. [Agile, Scrum, Kanban](#3-agile-scrum-kanban)
4. [Requirement Engineering](#4-requirement-engineering)
5. [Software Design & UML](#5-software-design--uml)
6. [Testing](#6-testing)
7. [Version Control & Git](#7-version-control--git)
8. [CI/CD & DevOps](#8-cicd--devops)
9. [Project Management & Estimation](#9-project-management--estimation)
10. [Quality, Maintenance & Metrics](#10-quality-maintenance--metrics)
11. [Chapter Question Bank](#-chapter-question-bank)
12. [Cheat Sheet](#-cheat-sheet)
13. [Revision Notes](#-revision-notes)

---

## 1. Software Engineering Basics

**Software Engineering** — a systematic, disciplined, quantifiable approach to the development, operation, and maintenance of software.

**Software characteristics:** developed (not manufactured), doesn't wear out (but degrades due to changes), complex, intangible.
**Types:** system software, application software, embedded, web, AI software.
**Software crisis:** projects over budget, late, buggy → motivated engineering discipline.

---

## 2. SDLC & Models

**SDLC (Software Development Life Cycle)** phases:
```
Requirement → Design → Implementation(Coding) → Testing → Deployment → Maintenance
```

| Model | Idea | Best for | Weakness |
|-------|------|----------|----------|
| **Waterfall** | Linear, sequential phases | Clear, fixed requirements | No going back; late testing |
| **V-Model** | Waterfall + testing at each stage | Verification-heavy | Rigid |
| **Iterative** | Build in repeated cycles | Evolving understanding | Needs planning |
| **Incremental** | Deliver in increments | Partial early delivery | Integration effort |
| **Spiral** | Iterative + **risk analysis** | Large, high-risk projects | Costly, complex |
| **Prototype** | Build a mockup first | Unclear requirements | Throwaway effort |
| **Agile** | Iterative, adaptive, incremental | Changing requirements | Less documentation |
| **RAD** | Rapid prototyping | Short timelines | Needs skilled team |

> **Exam:** Waterfall = rigid/sequential; Spiral = **risk-driven**; Agile = adaptive/iterative. V-Model pairs each dev phase with a test phase.

---

## 3. Agile, Scrum, Kanban

**Agile Manifesto values:** individuals & interactions > processes; working software > documentation; customer collaboration > contract; responding to change > following a plan.

**Scrum** (framework):
- **Roles:** Product Owner (backlog/priorities), Scrum Master (facilitator), Development Team.
- **Artifacts:** Product Backlog, Sprint Backlog, Increment.
- **Events:** Sprint (1–4 weeks), Sprint Planning, **Daily Standup**, Sprint Review, Sprint Retrospective.
- **Terms:** user story, story points, velocity, burndown chart.

**Kanban** — visualize work on a board (To Do → Doing → Done), limit **WIP (work in progress)**, continuous flow (no fixed sprints).

**Scrum vs Kanban:** Scrum = time-boxed sprints, roles; Kanban = continuous flow, WIP limits, flexible.

---

## 4. Requirement Engineering

Process of gathering, analyzing, documenting, validating requirements.
- **Functional requirements** — what the system does (features).
- **Non-functional requirements** — qualities: performance, security, scalability, usability, reliability.
- **SRS (Software Requirement Specification)** — the documented requirements.
- **Elicitation techniques:** interviews, questionnaires, observation, prototyping, brainstorming.

---

## 5. Software Design & UML

**Design principles:** modularity, abstraction, **cohesion** (high = good, module does one thing), **coupling** (low = good, modules independent), separation of concerns.
> **Exam gold:** aim for **high cohesion, low coupling**.

**Architecture styles:** monolithic, client-server, layered (n-tier), microservices, event-driven, MVC.

**UML (Unified Modeling Language)** diagrams:
| Category | Diagrams |
|----------|----------|
| **Structural** | Class, Object, Component, Deployment, Package |
| **Behavioral** | Use Case, Sequence, Activity, State, Collaboration |

- **Use Case** — actors & system interactions. **Class diagram** — classes, attributes, relationships (association, aggregation, composition, inheritance). **Sequence** — message order over time. **Activity** — workflow/flowchart. **State** — object states/transitions.

---

## 6. Testing

**Verification** ("Are we building it right?") vs **Validation** ("Are we building the right thing?").

**Levels:** Unit → Integration → System → Acceptance.
**Types:**
| Type | Meaning |
|------|---------|
| **Unit testing** | Individual functions/modules (JUnit, pytest) |
| **Integration testing** | Modules together (top-down/bottom-up) |
| **System testing** | Whole system vs requirements |
| **Acceptance testing** | User confirms (UAT) |
| **Regression testing** | Re-test after changes (nothing broke) |
| **Smoke/Sanity** | Quick basic checks |
| **Performance/Load/Stress** | Speed & capacity |

**Approaches:**
- **Black-box** — test behavior without internal knowledge (functional).
- **White-box** — test internal logic/paths (structural, code coverage).
- **Grey-box** — partial knowledge.

**TDD (Test-Driven Development):** write test → fail → write code → pass → refactor (Red-Green-Refactor).

> **Exam:** Regression = re-testing after changes; unit vs integration vs system vs acceptance is the standard 4-level ladder; black-box vs white-box distinction.

---

## 7. Version Control & Git

**Version Control System (VCS)** — tracks changes to code over time. **Centralized** (SVN) vs **Distributed** (Git — every clone has full history).

**Essential Git commands:**
```bash
git init                 # create repo
git clone <url>          # copy remote repo
git add <file>           # stage changes
git commit -m "msg"      # save snapshot
git status               # working tree status
git log                  # history
git branch <name>        # create branch
git checkout <branch>    # switch (or: git switch)
git merge <branch>       # merge branch
git pull                 # fetch + merge from remote
git push                 # upload to remote
git stash                # shelve changes
git rebase               # reapply commits on a base
git revert / reset       # undo
```
**Git flow:** working directory → staging area (`add`) → local repo (`commit`) → remote (`push`).
**Merge vs Rebase:** merge preserves history (merge commit); rebase creates a linear history.
**GitHub/GitLab/Bitbucket** — hosting platforms; **Pull/Merge Request** for code review.

---

## 8. CI/CD & DevOps

- **CI (Continuous Integration):** developers merge frequently; automated build + tests run on each commit (Jenkins, GitHub Actions, GitLab CI).
- **CD (Continuous Delivery/Deployment):** automatically release/deploy tested code.
- **DevOps** — culture + practices uniting Development and Operations for faster, reliable delivery (automation, monitoring, IaC). Tools: Docker, Kubernetes, Ansible, Terraform.
- **Pipeline:** build → test → deploy.

---

## 9. Project Management & Estimation

- **Triple constraint (Iron Triangle):** Scope, Time, Cost (quality in the center).
- **Estimation techniques:** **COCOMO** (Constructive Cost Model — effort from LOC), **Function Point Analysis**, expert judgment, analogy, story points.
  - COCOMO modes: Organic (small/simple), Semi-detached (medium), Embedded (complex).
- **Scheduling:** Gantt chart, **PERT** (Program Evaluation Review Technique), **CPM (Critical Path Method)** — longest path = minimum project duration.
- **Risk management:** identify → analyze (probability × impact) → plan → monitor. Types: project, technical, business risks.

---

## 10. Quality, Maintenance & Metrics

- **Software quality (ISO/IEC 9126/25010):** functionality, reliability, usability, efficiency, maintainability, portability.
- **CMM/CMMI levels:** Initial → Repeatable → Defined → Managed → Optimizing.
- **Maintenance types:** **Corrective** (fix bugs), **Adaptive** (new environment), **Perfective** (improve), **Preventive** (avoid future issues).
- **Metrics:** LOC, Cyclomatic Complexity (McCabe = E−N+2), defect density, MTBF/MTTR.
- **SQA (Software Quality Assurance)** — process focus; **SQC** — product/testing focus.

---

# 📝 Chapter Question Bank

## ✅ 40 Multiple Choice Questions

1. First SDLC phase? → **Requirement analysis.**
2. Rigid, sequential model? → **Waterfall.**
3. Risk-driven model? → **Spiral.**
4. Model best for changing requirements? → **Agile.**
5. Model pairing each phase with testing? → **V-Model.**
6. Scrum time-box is called a? → **Sprint.**
7. Who owns the product backlog? → **Product Owner.**
8. Daily 15-min Scrum meeting? → **Daily Standup.**
9. Kanban limits? → **WIP (work in progress).**
10. "What the system does" is a? → **Functional requirement.**
11. Performance/security are? → **Non-functional requirements.**
12. Requirements document? → **SRS.**
13. Good design has cohesion ___ and coupling ___. → **high / low.**
14. UML use case shows? → **Actors & interactions.**
15. Which UML is structural? → **Class diagram.**
16. Sequence diagram shows? → **Message order over time.**
17. Testing a single module? → **Unit testing.**
18. Re-testing after changes? → **Regression testing.**
19. Test without internal knowledge? → **Black-box.**
20. Test internal logic/paths? → **White-box.**
21. TDD cycle? → **Red-Green-Refactor.**
22. Verification asks? → **"Building it right?"**
23. Validation asks? → **"Building the right thing?"**
24. Git is a ___ VCS. → **Distributed.**
25. Stage changes command? → **git add.**
26. Save a snapshot? → **git commit.**
27. Upload to remote? → **git push.**
28. Fetch + merge? → **git pull.**
29. Linear history without merge commit? → **git rebase.**
30. Continuous Integration runs? → **Automated build + tests on commit.**
31. Docker/Kubernetes relate to? → **DevOps/containers.**
32. Iron Triangle sides? → **Scope, Time, Cost.**
33. Effort estimation from LOC? → **COCOMO.**
34. Longest path scheduling method? → **CPM (Critical Path).**
35. Fixing bugs is ___ maintenance. → **Corrective.**
36. Adapting to a new OS is ___ maintenance. → **Adaptive.**
37. CMMI highest level? → **Optimizing.**
38. Cyclomatic complexity formula? → **E − N + 2.**
39. Microservices vs monolith: microservices are? → **Independently deployable services.**
40. UAT stands for? → **User Acceptance Testing.**

*(Answers are bolded inline above.)*

## ✍️ 15 Short Questions
1. Define software engineering; what is the software crisis?
2. List SDLC phases.
3. Waterfall vs Agile.
4. Explain Spiral model and risk analysis.
5. Scrum roles, artifacts, events.
6. Scrum vs Kanban.
7. Functional vs non-functional requirements; SRS.
8. Cohesion vs coupling.
9. List UML structural and behavioral diagrams.
10. Testing levels and types.
11. Black-box vs white-box; verification vs validation.
12. Explain Git workflow and 8 key commands.
13. Merge vs rebase.
14. CI vs CD; what is DevOps?
15. COCOMO, PERT, CPM, and risk management.

## 🧾 8 Long Questions
1. Explain all SDLC models with pros/cons and when to use each.
2. Explain Agile and Scrum in full (roles, artifacts, events, ceremonies).
3. Explain requirement engineering and design principles (cohesion/coupling).
4. Explain UML diagrams (structural + behavioral) with uses.
5. Explain all testing levels, types, and approaches; TDD.
6. Explain Git in depth: architecture, commands, branching, merge vs rebase.
7. Explain CI/CD and DevOps with pipeline and tools.
8. Explain project management: estimation (COCOMO), scheduling (PERT/CPM), risk.

## 🎤 15 Viva Questions (answers)
1. **SDLC first phase?** Requirement analysis.
2. **Spiral special feature?** Risk analysis.
3. **Agile core idea?** Iterative, adaptive, customer-focused.
4. **Sprint length?** 1–4 weeks.
5. **Scrum Master role?** Facilitator, removes blockers.
6. **Functional vs non-functional?** What it does vs how well.
7. **Good design?** High cohesion, low coupling.
8. **Regression testing?** Re-test after changes.
9. **Black vs white box?** Behavior vs internal logic.
10. **Verification vs validation?** Right build vs right product.
11. **Git commit vs push?** Local save vs remote upload.
12. **Merge vs rebase?** Merge commit vs linear history.
13. **CI?** Auto build+test on each commit.
14. **DevOps?** Dev+Ops culture for fast reliable delivery.
15. **CPM?** Critical (longest) path = min duration.

## 💻 Practical Exercises
1. Draw a use-case and class diagram for a library system.
2. Write a Git branch→commit→merge workflow for a feature.
3. Write unit tests (JUnit/pytest) for a sample function.
4. Draw a Gantt chart and identify the critical path for given tasks.
5. Classify given requirements as functional/non-functional.

## 🧩 Interview Questions
- When would you pick Waterfall over Agile?
- How do you handle a merge conflict in Git?
- What makes a good unit test?
- Explain how CI/CD reduces deployment risk.
- Monolith vs microservices trade-offs?

---

# 📄 Cheat Sheet
```
SDLC: Requirement→Design→Code→Test→Deploy→Maintain
MODELS: Waterfall(rigid) V-Model(test/phase) Spiral(risk) Agile(adaptive) Prototype RAD
AGILE: iterative; SCRUM(sprints,PO/SM/team,standup,backlog) KANBAN(WIP,flow)
REQ: functional(what) vs non-functional(quality); SRS
DESIGN: HIGH cohesion, LOW coupling
UML: structural(class,object,component,deployment) behavioral(usecase,sequence,activity,state)
TEST levels: Unit→Integration→System→Acceptance; Regression(after change)
  Black-box(behavior) White-box(logic); Verify(right build) Validate(right product); TDD=Red-Green-Refactor
GIT(distributed): init clone add commit push pull branch merge rebase stash
  flow: working→(add)staging→(commit)local→(push)remote; merge(history) rebase(linear)
CI/CD: CI(auto build+test) CD(auto deploy); DevOps(Dev+Ops); Docker/K8s
PM: Iron Triangle(Scope/Time/Cost); COCOMO(effort) PERT/CPM(schedule,critical path)
MAINTENANCE: Corrective/Adaptive/Perfective/Preventive
CMMI: Initial→Repeatable→Defined→Managed→Optimizing
```

# 🔁 Revision Notes
- SDLC phases + model table (Waterfall rigid, Spiral risk, Agile adaptive).
- Scrum roles/events; Kanban WIP; Scrum vs Kanban.
- Functional vs non-functional; high cohesion/low coupling.
- UML structural vs behavioral diagrams.
- Testing 4 levels + regression + black/white box + verify/validate + TDD.
- Git commands + flow + merge vs rebase.
- CI/CD/DevOps; COCOMO/PERT/CPM; 4 maintenance types.

---
*End of Volume 9. Next: Volume 10 — Cyber Security.*
