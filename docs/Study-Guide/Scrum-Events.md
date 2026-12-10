# Events and timeboxes

[Exam cheat sheet](../CSM-Cheat-Sheet.md) · [References](../References.md)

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
