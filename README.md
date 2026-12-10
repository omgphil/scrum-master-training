# CSM Training

A Git-ready study repository for Certified ScrumMaster (CSM) preparation and internal development-team training.

**Start here: [Quick-reference cheat sheet](CSM-Cheat-Sheet.md).** It is self-contained and searchable. Use the topic guides for deeper review and the practice exams to test understanding.

## Exam format

| Item | Detail |
| --- | --- |
| Questions | 50 multiple-choice |
| Time | 60 minutes |
| Passing score | 37/50 (74%) |
| Study target | 45/50 (90%), suggested |
| Course | Approved CSM course required for certification |
| Open book | Scrum Alliance permits the Scrum Guide and training materials provided during the course; confirm other resources with your exam instructions |

Source: [Scrum Alliance exam information](https://support.scrumalliance.org/hc/en-us/articles/208753776-What-to-expect-from-the-Certified-ScrumMaster-CSM-test) and [preparation guidance](https://support.scrumalliance.org/hc/en-us/articles/7372447688731-How-to-prepare-for-the-Certified-ScrumMaster-CSM-test), checked 2026-12-10.

## Study guide

| Topic | File |
| --- | --- |
| Agile values and principles | [Agile Manifesto](Study-Guide/Agile-Manifesto.md) |
| Theory, pillars and values | [Scrum fundamentals](Study-Guide/Scrum-Fundamentals.md) |
| Timeboxes, event purposes, attendees | [Scrum events](Study-Guide/Scrum-Events.md) |
| Who does what | [Scrum accountabilities](Study-Guide/Scrum-Accountabilities.md) |
| Artifacts, goals and quality | [Scrum artifacts](Study-Guide/Scrum-Artifacts.md) |
| Required vs. complementary | [Scrum practices](Study-Guide/Scrum-Practices.md) |
| Coaching and facilitation | [Scrum Master leadership](Study-Guide/Scrum-Master-Leadership.md) |
| Metrics and engineering | [Agile metrics](Study-Guide/Agile-Metrics.md) |

## Practice exams

Each exam contains 50 original multiple-choice questions. Answers are stored separately. Questions are shuffled across topics; correct option positions are balanced.

| Exam | Focus | Questions | Answers |
| --- | --- | --- | --- |
| 01 | Fundamentals | [Start](Practice-Exams/Exam-01.md) | [Answer key](Answer-Keys/Exam-01-Answers.md) |
| 02 | Applied Scrum scenarios | [Start](Practice-Exams/Exam-02.md) | [Answer key](Answer-Keys/Exam-02-Answers.md) |
| 03 | Mixed review and exam traps | [Start](Practice-Exams/Exam-03.md) | [Answer key](Answer-Keys/Exam-03-Answers.md) |

Use the [blank answer sheet](Practice-Exams/Answer-Sheet.md). Review the explanations after completing each exam. Record weak topics and retest after studying. These are not official or previously administered exam questions; the live question bank and exact topic weighting were not available.

## Team workshops

| Exercise | Duration |
| --- | --- |
| [Empiricism and values](Scenarios/Empiricism-and-Values.md) | 25 min |
| [Sprint Planning](Scenarios/Sprint-Planning.md) | 30 min |
| [Conflict resolution](Scenarios/Conflict-Resolution.md) | 20 min |
| [Quality and deployment](Scenarios/Quality-and-Deployment.md) | 30 min |
| [Common exam traps](Scenarios/Common-Exam-Traps.md) | 15 min review |

## Maintenance

- Keep the cheat sheet self-contained for fast lookup; update relevant study guides when a rule changes.
- Add personal [course notes](Course-Notes/README.md) separately from framework rules.
- Verify ambiguous questions against [official references](References.md).
- Keep answers and questions synchronized if you edit a mock exam.
- Use meaningful Git commits. The archive contains no Git history or remote configuration.

## Suggested first commit

Copy the contents of this folder into your Git working directory. If you have already initialized the repository, skip `git init`.

```bash
git init
git add .
git commit -m "docs: initialize CSM training repository"
```

This repository supplements approved CSM training and is not affiliated with or endorsed by Scrum Alliance.
