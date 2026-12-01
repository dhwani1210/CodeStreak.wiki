> _Published from [`Docs/design/architecture.md`](https://github.com/dhwani1210/CodeStreak/blob/main/Docs/design/architecture.md) after PR review. Back to [Design](Design) · [Home](Home)._

# Architecture & Components

## Context

CodeStreak is a proposed responsive web app that helps learners practise reading and reviewing code through a five-minute daily challenge. This Lab 5 draft outlines components for demo-account sign-in, placement, daily practice, study groups, points, and shared streaks. It follows the merged [User Stories & Acceptance](User-Stories) and [Data & Content](Data-and-Content) drafts and describes a design, not an implemented system.

## Content

### Main components

| Component | Responsibility |
| --- | --- |
| Web interface | Display challenges, collect answers, show feedback, and display personal progress and study-group progress on desktop and mobile browsers. |
| Authentication | Sign learners in with pre-created fictional test accounts and identify the learner making a request (US-1). Real-user registration is outside this demo flow. |
| Placement and daily challenge service | Use a placement result to select a starting difficulty (US-2), load a daily session, save its position for resuming (US-3), check answers, and return explanations (US-4, US-5). |
| Study-group service | Create groups, issue and validate invite codes, manage membership, and provide the group's progress view (US-7, US-8). |
| Progress and streak service | Record completed challenges, calculate points, and update individual progress and shared group streaks using rules to be confirmed by the team. |
| Backend data storage | Store user profiles, placement results, daily sessions, answers, group membership, and progress records. Detailed fields are described in [Data & Content](Data-and-Content). |
| Challenge content files | Keep prepared questions, solutions, hints, and explanations in repository JSON or Markdown files reviewed through PRs, following the Data & Content draft. |

### Proposed interaction and data flow

1. A learner signs in using a fictional test account; authentication identifies the learner for subsequent requests. On first sign-in, the placement component records a quiz result and selects a starting difficulty.
2. The interface requests the daily session. The challenge service loads questions from reviewed content files and retrieves any saved session position from backend storage.
3. The learner submits an answer. The challenge service checks it against the prepared solution and returns feedback.
4. The progress service records the attempt and applies the agreed completion, points, and streak rules. Repeated submissions must not award duplicate completion credit.
5. The interface retrieves updated personal and group progress and displays it to the learner.

Answer checking is proposed to use prepared answers rather than execute learner-submitted code. The team still needs to confirm this approach. The browser should receive only the question content needed before submission; answer checking and reward updates belong in trusted application logic. Group members see shared points and streaks, not other learners' answers. Failed saves should preserve the learner's place and allow retry without duplicate rewards (US-5, US-6). Exact access rules remain to be designed.

### Technology status and scope

- Next.js / React and Supabase were proposed in [Meeting 01](https://github.com/dhwani1210/CodeStreak/blob/main/Docs/Meeting%2001); they are not recorded as confirmed technology decisions.
- A possible mapping is Next.js / React for the web interface and application logic, with Supabase for authentication and data storage. Component boundaries above are logical responsibilities, not a requirement for separately deployed services.
- The Data & Content draft specifies Python first and JavaScript later. These are challenge-content languages, not a decision to execute Python on the server. React Native was mentioned for possible mobile work, not as a requirement for this Lab 5 draft.
- Reviewing AI-written code is a possible challenge topic; it does not imply that the MVP includes an AI API or generates challenges automatically.

## Decisions (if any)

- The team selected the Code Review App project with short daily practice and shared study-group streaks — A+ Monsters team, September 27, 2026, recorded in [Meeting 01](https://github.com/dhwani1210/CodeStreak/blob/main/Docs/Meeting%2001).
- No final framework, hosting, or database decision is recorded in the available meeting notes. The technology mapping above is proposed for team review.

## Next Steps

- [ ] Confirm the technology stack and component boundaries (owner: Student 2 with the team; due date: to be agreed).
- [ ] Reconcile session size (User Stories: 3 questions; Data & Content flags a feature-list value of 5) and group streak eligibility (all members versus a threshold such as 3 of 4), including the group-day time boundary (owner: Student 2 with the User Stories and Data & Content authors; due date: to be agreed).
- [ ] Align stored records and access rules with the Data & Content and Risks & Constraints authors (owner: Student 2 with the relevant authors; due date: to be agreed).
- [ ] Complete peer review and merge this document before the team's designated publisher copies it to the Wiki Design page (owner: Student 2 and assigned reviewer; due: before Lab 5 Wiki publication).
