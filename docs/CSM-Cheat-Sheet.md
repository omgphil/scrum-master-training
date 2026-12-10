# CSM – Quick-reference exam cheat sheet

**Primary source:** [The Scrum Guide — November 2020](https://scrumguides.org/scrum-guide.html), by Ken Schwaber and Jeff Sutherland.  
**Source checked:** 2026-12-10. The official HTML page identifies itself as the November 2020 edition.  
**Purpose:** Quick-reference notes for CSM study and internal team training; not an official exam question bank.

The Scrum Guide is the authority for the framework. Scrum Alliance learning objectives and course materials supplement it for certification-specific topics.

## Contents

- [1. Exam quick lookup](#1-exam-quick-lookup)
- [2. Scrum fundamentals](#2-scrum-fundamentals)
- [3. Events and timeboxes](#3-events-and-timeboxes)
- [4. Accountabilities and responsibilities](#4-accountabilities-and-responsibilities)
- [5. Artifacts and commitments](#5-artifacts-and-commitments)
- [6. Classifications and complementary practices](#6-classifications-and-complementary-practices)
- [7. Exam traps](#7-exam-traps)
- [8. Scrum Master leadership and scenarios](#8-scrum-master-leadership-and-scenarios)
- [9. Official references](#9-official-references)

## 1. Exam quick lookup

Start here for factual questions. Use `Ctrl+F` or `Cmd+F` for the exact term in the question. The detailed sections explain the rules and exceptions.

| If the question asks about... | Quick answer |
| --- | --- |
| Scrum definition | Lightweight framework |
| Foundations | Empiricism and lean thinking |
| 3 pillars | Transparency, Inspection, Adaptation |
| 5 values | Commitment, Focus, Openness, Respect, Courage |
| 3 accountabilities | Product Owner, Scrum Master, Developers |
| 5 events | Sprint, Sprint Planning, Daily Scrum, Sprint Review, Sprint Retrospective |
| 3 artifacts | Product Backlog, Sprint Backlog, Increment |
| 3 commitments | Product Goal, Sprint Goal, Definition of Done (DoD) |
| Team size | Typically 10 or fewer people in total; not a hard maximum |
| Who maximizes value and orders the Product Backlog? | Product Owner |
| Who establishes Scrum and improves team effectiveness? | Scrum Master |
| Who manages the Sprint Backlog and sizes work? | Developers |
| Who can cancel the Sprint? | Product Owner only, when the Sprint Goal becomes obsolete |
| Who is accountable for creating a valuable, useful Increment? | Entire Scrum Team |
| Who creates / commits to the Sprint Goal? | Entire Scrum Team collaborates to create it; Developers commit to it |
| Can scope change? | Yes, clarify and renegotiate with the PO without endangering the Sprint Goal |
| Can quality decrease? | No |
| Can an Increment be released before the Review? | Yes, the Review is not a release gate |
| What happens to unfinished work? | Return to the Product Backlog for future consideration; not part of the Increment |

### Timeboxes — fixed vs. maximum

| Event | Timebox | Type |
| --- | --- | --- |
| Sprint | One month or less | Fixed-length container event |
| Sprint Planning | 8 hours | Maximum for a one-month Sprint |
| Daily Scrum | 15 minutes | Every working day, regardless of Sprint length |
| Sprint Review | 4 hours | Maximum for a one-month Sprint |
| Sprint Retrospective | 3 hours | Maximum for a one-month Sprint |
| Product Backlog Refinement | None prescribed | Ongoing activity, not a Scrum event |

### Artifacts and commitments — match the pairs

| Artifact | Commitment |
| --- | --- |
| Product Backlog | Product Goal |
| Sprint Backlog | Sprint Goal |
| Increment | Definition of Done (DoD) |

### Question keyword index

| Search terms / aliases | Go to |
| --- | --- |
| Evidence, empirical, pillars, lean, values, team size | [Scrum fundamentals](#2-scrum-fundamentals) |
| Timebox, ceremony, cancellation, extension, daily, refinement, review, retro | [Events and timeboxes](#3-events-and-timeboxes) |
| Role, accountability, responsibility, PO, SM, delegation, sizing | [Accountabilities and responsibilities](#4-accountabilities-and-responsibilities) |
| Artifact, commitment, DoD, done, release, unfinished, backlog, goal | [Artifacts and commitments](#5-artifacts-and-commitments) |
| Must, required, optional, story points, velocity, DoR, acceptance criteria | [Classifications and complementary practices](#6-classifications-and-complementary-practices) |
| Can, cannot, always, never, only | [Exam traps](#7-exam-traps) |
| Coaching, teaching, mentoring, facilitation, conflict, impediment | [Scrum Master leadership and scenarios](#8-scrum-master-leadership-and-scenarios) |
| Official wording, guide section, source | [Official references](#9-official-references) |

## 2. Scrum fundamentals

### Scrum at a glance

| Question | Answer |
| --- | --- |
| What is Scrum? | A lightweight framework |
| Is Scrum a methodology? | No |
| What is Scrum founded on? | Empiricism and lean thinking |
| How many accountabilities? | 3 |
| How many events? | 5 |
| How many artifacts? | 3 |
| How many values? | 5 |
| How many empirical pillars? | 3 |
| How many artifact commitments? | 3 |
| Typical Scrum Team size? | 10 or fewer people in total, including PO and SM; not a strict maximum |
| Team structure? | Cross-functional and self-managing |
| Internal team hierarchy? | None |
| Scrum approach? | Iterative and incremental |
| Empiricism | Learn from experience and observed evidence |
| Lean thinking | Reduce waste and focus on essential work |
| Self-managing | Team decides internally who does what, when and how |
| Cross-functional | Team collectively has the skills to create value every Sprint |
| Developers | Anyone contributing to a usable Increment, not just programmers |
| Scrum Team objective | One Product Goal at a time |

### The three pillars of Scrum

| Pillar | Definition |
| --- | --- |
| **Transparency** | Make work, progress and problems visible. |
| **Inspection** | Examine progress and results regularly. |
| **Adaptation** | Adjust when problems or opportunities are identified. |

Inspection needs transparency to be reliable; adaptation makes inspection useful.

### The five Scrum values

| Value | Definition |
| --- | --- |
| **Commitment** | Work toward shared goals and support teammates. |
| **Focus** | Concentrate on achieving the Sprint Goal. |
| **Openness** | Be transparent about work and challenges. |
| **Respect** | Treat people as capable professionals. |
| **Courage** | Address difficult problems and do what is right. |

Memory aid: **CFORC** — Commitment, Focus, Openness, Respect, Courage.

### Empiricism in practice — course examples

These are illustrative development-team examples, not additional Scrum requirements.

| Transparency (make visible) | Inspection (examine) | Adaptation (adjust) |
| --- | --- | --- |
| Visible Sprint Backlog | Inspect progress at the Daily Scrum | Adapt the plan |
| Shared Sprint Goal | Inspect progress toward the goal | Renegotiate scope with the PO while protecting the goal |
| Visible defects and test results | Inspect recurring defects at the Retrospective | Improve testing practices |
| Visible CI/CD status | Inspect deployment failures | Improve deployment practices |
| Visible Done Increment | Inspect results and feedback at the Sprint Review | Adjust the Product Backlog |

### Recognize the Scrum values in scenarios

| Description | Value | Example |
| --- | --- | --- |
| Acting in the face of fear | Courage | Raise a difficult quality concern |
| Dedicated to a cause | Commitment | Help the team reach its goal |
| Attention in one place | Focus | Prioritize the Sprint Goal |
| Due regard for others | Respect | Listen to a teammate's technical proposal |
| Accepting new ideas or people | Openness | Welcome feedback and disclose problems |

## 3. Events and timeboxes

| Event | Classification | Timebox | Participants |
| --- | --- | --- | --- |
| Sprint | Container event | Fixed, 1 month or less | Scrum Team |
| Sprint Planning | Formal event | Maximum 8 hours | Scrum Team |
| Daily Scrum | Formal event | 15 minutes | Developers |
| Sprint Review | Formal event | Maximum 4 hours | Scrum Team + stakeholders |
| Sprint Retrospective | Formal event | Maximum 3 hours | Scrum Team |
| Product Backlog Refinement | Ongoing activity, not an event | None prescribed | Relevant participants |

Planning, Review and Retrospective timeboxes are maximums for a one-month Sprint. Shorter Sprints usually have shorter events.

### Event purposes

| Event | Purpose |
| --- | --- |
| Sprint | Create value through a usable Increment |
| Sprint Planning | Establish why, what and how |
| Daily Scrum | Inspect progress toward the Sprint Goal and adapt the plan |
| Sprint Review | Inspect the product outcome and determine future adaptations |
| Sprint Retrospective | Improve quality and team effectiveness |
| Backlog Refinement | Clarify, split and size upcoming work |

### Event-specific rules and outputs

| Event / activity | Key exam facts |
| --- | --- |
| Sprint | Contains all four other events and all product work; shorter Sprints may reduce risk and increase learning opportunities. |
| Sprint Planning | Starts the Sprint; the Scrum Team collaborates on the Sprint Goal, which must be finalized by the end; Developers select and plan the work. Output: Sprint Backlog. Others may be invited to advise. |
| Daily Scrum | Developers choose the format and leave with an actionable plan for the next working day; they may replan at any time, not only during this event. |
| Sprint Review | Second-to-last event; a working session with key stakeholders to inspect results and progress toward the Product Goal. The Product Backlog may be adjusted. |
| Sprint Retrospective | Concludes the Sprint; examines people, interactions, processes, tools and the DoD. Address valuable improvements promptly; they may be added to the next Sprint Backlog. |
| Refinement | Adds detail, order and size to backlog items as needed; it is not a sixth event. |

### Sprint Planning: Why, What, How

| Topic | Responsibility |
| --- | --- |
| Why is the Sprint valuable? | PO proposes value; entire Scrum Team collaborates on Sprint Goal. |
| What can be Done? | Developers select items in discussion with PO, considering capacity, past performance and DoD. |
| How will the work get done? | Developers alone decide how to deliver a Done Increment. |

### Event sequence

```mermaid
flowchart TD
    subgraph Sprint["Sprint — fixed timebox, one month or less"]
        A[Sprint Planning] --> B[Development and Daily Scrums]
        B --> C[Sprint Review]
        C --> D[Sprint Retrospective]
        E[Backlog refinement as needed] -.-> B
    end
    D --> F[Next Sprint begins immediately]
```

### Timebox rules

| Question | Answer |
| --- | --- |
| Are all five Scrum events timeboxed? | Yes |
| Is the Sprint itself an event? | Yes, the container event |
| Is a Sprint a fixed-length timebox? | Yes |
| Can a Sprint be extended to finish work? | No |
| Can a Sprint be cancelled? | Yes, if its goal becomes obsolete |
| Who can cancel a Sprint? | Product Owner only |
| Must Planning, Review and Retrospective use their full time allowance? | No; the stated durations are maximums |
| What is the Daily Scrum timebox for any Sprint length? | 15 minutes, every working day |
| Where and when should the Daily Scrum take place? | Same time and place each working day |
| What is the purpose of timeboxing? | Limit duration, create cadence and enable regular inspection and adaptation |
| Is refinement timeboxed by Scrum? | No |
| Is there a break between Sprints? | No |

## 4. Accountabilities and responsibilities

| Accountability | Primary responsibility |
| --- | --- |
| Product Owner (PO) | Maximize product value |
| Scrum Master (SM) | Establish Scrum and improve team effectiveness |
| Developers | Plan and adapt Sprint work, meet the DoD, and hold each other accountable while creating a usable Increment |

### Who is responsible for what?

| Responsibility | Accountable or responsible party |
| --- | --- |
| Order the Product Backlog | Product Owner |
| Manage the Product Backlog | Product Owner |
| Communicate the Product Goal | Product Owner |
| Cancel a Sprint | Product Owner |
| Manage the Sprint Backlog | Developers |
| Estimate backlog items | Developers doing the work |
| Select work for the Sprint | Developers, in discussion with the PO |
| Decide technical implementation | Developers |
| Adapt the daily plan | Developers |
| Adhere to the Definition of Done | Developers |
| Establish Scrum | Scrum Master |
| Improve Scrum Team effectiveness | Scrum Master |
| Cause impediments to be removed (not necessarily fix them personally) | Scrum Master |
| Ensure Scrum events take place and are effective | Scrum Master |
| Create the Sprint Goal | Entire Scrum Team collaboratively |
| Commit to the Sprint Goal | Developers |
| Create and clearly communicate Product Backlog items | Product Owner (may delegate the work) |
| Ensure Product Backlog visibility and understanding | Product Owner |
| Hold each other accountable as professionals | Developers |
| Create a valuable, useful Increment | Entire Scrum Team |
| Create the DoD when no organizational standard exists | Entire Scrum Team |

### Who does the Scrum Master serve?

| Group | Responsibilities |
| --- | --- |
| Scrum Team | Coach self-management and cross-functionality, support valuable Done Increments, enable impediment removal and effective timeboxed events. |
| Product Owner | Support Product Goal and backlog practices, clear backlog items, empirical planning and stakeholder collaboration. |
| Organization | Lead, train and coach Scrum adoption; advise implementation and remove barriers between stakeholders and Scrum Teams. |

## 5. Artifacts and commitments

| Artifact | Commitment | Purpose |
| --- | --- | --- |
| Product Backlog | Product Goal | Evolving, ordered list of product work |
| Sprint Backlog | Sprint Goal | Selected work and plan for the Sprint |
| Increment | Definition of Done (DoD) | Usable product outcome meeting quality standards |

| Question | Answer |
| --- | --- |
| Who manages the Product Backlog? | Product Owner |
| Who manages the Sprint Backlog? | Developers |
| Can there be multiple Increments in a Sprint? | Yes |
| Can an Increment be released before the Sprint Review? | Yes |
| Can incomplete work be included in an Increment? | No |
| Is the Sprint Review a release gate? | No |
| What happens to work that fails the DoD? | It cannot be released or presented at the Sprint Review; return it to the Product Backlog for future consideration |
| What is the Product Goal? | Long-term product objective; complete or abandon it before pursuing another |
| What is the Sprint Goal? | Single Sprint objective; commitment by Developers, with flexibility in the exact work |
| What is the Definition of Done? | Formal description of the Increment's state when required product quality measures are met |
| What is in the Sprint Backlog? | Sprint Goal (why), selected Product Backlog items (what), actionable delivery plan (how) |
| What is the Product Backlog? | Evolving, ordered list and single source of work for the Scrum Team |
| What makes an item ready for selection? | It can be completed within one Sprint; refinement typically helps clarify it |
| When is an Increment created? | When a Product Backlog item meets the DoD; Increments build on and work with previous Increments |
| If the organization has a DoD standard? | Follow it as a minimum; otherwise the Scrum Team creates a suitable DoD |
| Can several teams work on the same product? | Yes; share Product Goal, Product Backlog, PO and DoD |

## 6. Classifications and complementary practices

| Term | Classification |
| --- | --- |
| Scrum | Framework |
| Empiricism | Foundation / theory |
| Lean thinking | Foundation / approach |
| Transparency, Inspection, Adaptation | Pillars |
| Commitment, Focus, Openness, Respect, Courage | Values |
| Product Owner, Scrum Master, Developers | Accountabilities |
| Sprint | Timeboxed container event |
| Sprint Planning, Daily Scrum, Sprint Review, Sprint Retrospective | Events within the Sprint |
| Product Backlog, Sprint Backlog, Increment | Artifacts |
| Product Goal, Sprint Goal, Definition of Done | Artifact commitments |
| Product Backlog Refinement | Ongoing activity |
| Story points | Optional estimation technique |
| Velocity | Optional metric |
| Burndown / burnup chart | Optional forecasting practice |
| Acceptance criteria | Optional item-specific conditions |
| Definition of Ready (DoR) | Optional readiness practice |
| User stories | Optional requirements format |
| Planning poker | Optional estimation technique |
| Technical debt | Engineering concept |

### Required vs. recommended vs. complementary

| Classification | Meaning | Examples |
| --- | --- | --- |
| **Required** | Core elements and rules prescribed by the Scrum framework | Three accountabilities, five events and their timeboxes, three artifacts, three commitments, self-management, cross-functionality, maintaining quality |
| **Recommended / guidance** | Advice in the Scrum Guide; do not confuse it with a strict numerical rule | Typically 10 or fewer people, sustainable pace, shorter feedback cycles when useful |
| **Complementary** | Practices compatible with Scrum but not prescribed by the framework | Story points, velocity, user stories, acceptance criteria, Definition of Ready, planning poker, forecasting charts, Jira, engineering practices |

The three pillars and five values are foundational to effective Scrum; they are not optional techniques. Refinement is an ongoing activity performed as needed, not an additional formal event.

**Exam tip:** Pay attention to words such as *must*, *only*, *always*, *required*, *typically* and *may*. A useful practice is not necessarily a Scrum requirement.

## 7. Exam traps

| Question | Answer |
| --- | --- |
| Can Sprint scope change? | Yes, renegotiate with PO while protecting Sprint Goal |
| Can quality decrease to meet a deadline? | No |
| Is completing every selected item guaranteed? | No, selected work is a forecast |
| Is the Sprint Goal a commitment? | Yes |
| Does the Scrum Master assign tasks? | No |
| Does the PO dictate how work is implemented? | No |
| Is the Daily Scrum a management status report? | No |
| Must the SM attend or run the Daily Scrum? | No |
| Can PO or SM participate in the Daily Scrum? | Yes, as Developers if actively working on Sprint Backlog items |
| Are the three traditional Daily Scrum questions mandatory? | No |
| Is the Sprint Review just a demo? | No, it is a collaborative working session |
| Is the Retrospective optional? | No |
| Is there a mandatory 10% allocation for refinement? | No, not in the 2020 Scrum Guide |
| Is velocity used to compare teams? | Not recommended; it is team-specific |
| Are separate testing or hardening Sprints required? | No |
| Is Scrum Master a project manager accountability? | No |
| Can a PO delegate backlog management work? | Yes, but remains accountable |
| Can the Product Owner be a committee? | No, the PO is one person |
| Can the Product Owner or Scrum Master be a Developer too? | They participate as Developers in the Daily Scrum if actively working on Sprint Backlog items |
| Is Scrum prescriptive about engineering techniques? | No; teams choose complementary practices |
| Is a four-week Sprint mandatory? | No; a Sprint is fixed-length, one month or less |
| Must the Sprint Goal be finalized during Planning? | Yes, before Planning ends |
| Can Developers adapt the plan outside the Daily Scrum? | Yes |
| Does the Sprint Review approve release? | No; release may occur earlier |
| Are changes that threaten the Sprint Goal allowed? | No |
| Is the 10-person guidance a mandatory maximum? | No; it describes a typical Scrum Team |
| Does the Scrum Master have to facilitate every event personally? | No; accountable for ensuring effective events within timeboxes |

## 8. Scrum Master leadership and scenarios

| Technique | Purpose |
| --- | --- |
| Coaching | Help people discover their own solutions |
| Mentoring | Share relevant experience and guidance |
| Teaching | Explain concepts and develop knowledge |
| Facilitation | Guide effective group collaboration |
| True leadership that serves | Enable the team and organization rather than direct individual tasks |
| Active listening | Understand concerns and perspectives |
| Conflict resolution | Facilitate constructive disagreement |
| Impediment removal | Enable barriers to progress to be addressed |

| Scenario | Preferred Scrum response |
| --- | --- |
| Team members disagree | Facilitate discussion; enable them to decide |
| Team has an impediment | Help remove it; coach self-management where appropriate |
| Recurring defects | Inspect root causes and adapt practices without lowering quality |
| Stakeholder requests urgent changes | Collaborate with PO and Developers; protect the Sprint Goal |
| Work is unfinished | Be transparent; return unfinished items to Product Backlog |
| Management requests individual velocity | Explain team-level forecasting and avoid misuse |

## 9. Official references

### Official Scrum Guide structure

Use this index to locate the corresponding section of the [official Scrum Guide](https://scrumguides.org/scrum-guide.html) during study.

| Official section | Key topics |
| --- | --- |
| Purpose of the Scrum Guide | Framework definition; essential elements; complementary practices |
| Scrum Definition | Lightweight framework, adaptive solutions, complex problems, value |
| Scrum Theory | Empiricism, lean thinking, iterative and incremental delivery |
| Transparency | Visibility and shared understanding |
| Inspection | Frequent review of artifacts and progress toward goals |
| Adaptation | Adjust promptly based on learning |
| Scrum Values | Commitment, Focus, Openness, Respect, Courage |
| Scrum Team | Self-management, cross-functionality, team size, shared objective |
| Developers | Sprint Backlog, quality, daily adaptation and mutual accountability |
| Product Owner | Product value, Product Goal, backlog management |
| Scrum Master | Scrum adoption, team effectiveness, service to team, PO and organization |
| Scrum Events | Formal opportunities to inspect and adapt |
| The Sprint | Fixed-length container event; cancellation and scope rules |
| Sprint Planning | Why, what and how; Sprint Backlog |
| Daily Scrum | Daily inspection and adaptation of the Developers' plan |
| Sprint Review | Product outcome, stakeholder collaboration, future adaptation |
| Sprint Retrospective | Quality and effectiveness improvements |
| Scrum Artifacts | Visibility of work and value; commitments |
| Product Backlog | Ordered, evolving work; Product Goal |
| Sprint Backlog | Developers' delivery plan; Sprint Goal |
| Increment | Usable, verified product outcome; Definition of Done |
| End Note | Scrum as a complete framework; complementary practices |
| Acknowledgements | Contributors and history |

### Source hierarchy

| Priority | Source | Use |
| --- | --- | --- |
| 1 | [Official Scrum Guide — November 2020](https://scrumguides.org/scrum-guide.html) | Authority for Scrum framework, terminology and rules |
| 2 | [Scrum Alliance CSM exam study guide](https://resources.scrumalliance.org/Article/scrum-exam-study-guide) | Certification-specific study guidance and learning objectives |
| 3 | [Agile Manifesto](https://agilemanifesto.org/) and [12 principles](https://agilemanifesto.org/principles.html) | Broader Agile values and principles |
| 4 | Approved CSM course materials | Complementary techniques and instructor guidance |
| 5 | Third-party practice exams | Knowledge checks; answers may be outdated or incorrect |

Additional reference: [Scrum Guide downloads and editions](https://scrumguides.org/download).

If a third-party practice exam conflicts with the official Scrum Guide about the framework, follow the Scrum Guide. For topics beyond the framework, consult Scrum Alliance learning objectives and approved course materials. Follow the actual exam instructions on permitted resources.

These notes summarize the Scrum Guide and include supplementary teaching examples. They are not an official Scrum Alliance publication. The source guide by Ken Schwaber and Jeff Sutherland is available under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
