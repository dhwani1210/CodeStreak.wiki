# Design

CodeStreak's design document. Each section below was written in the repo under `Docs/design/`, reviewed and merged through a pull request, then published here.

_Generated from [`Docs/design/`](https://github.com/dhwani1210/CodeStreak/tree/main/Docs/design) by the wiki sync workflow. Edit the files in the repo, not this page._

## User Stories & Acceptance

### Context
These user stories describe what CodeStreak needs to do from the learner's point of view: signing in with a demo account, placement, the daily code-review challenge, feedback and motivation, and study groups.

### Content

| ID | As a… | I want… | So that… |
|----|-------|---------|----------|
| US-1 | Demo learner | To sign in with a pre-created fictional test account. | My progress is saved across devices with no real personal data. |
| US-2 | New learner | To answer a short placement quiz. | I start at a difficulty that fits my skill. |
| US-3 | Learner | A daily challenge of 3 questions. | I practise code review every day in about 5 minutes. |
| US-4 | Learner | To tap the line I think contains the bug. | I can answer quickly on a small practice screen. |
| US-5 | Learner | An explanation after each answer. | I understand why the AI-written code was wrong. |
| US-6 | Learner | To earn points and see my personal streak. | I get instant feedback and stay motivated to return. |
| US-7 | Learner | To create a study group or join one with an invite code. | I can practise with my classmates. |
| US-8 | Group member | To see our shared streak and who finished today. | We keep each other on track. |

### Acceptance Criteria (Given/When/Then)
Each set of criteria traces to the user story with the same ID.

#### US-1: Sign-in
1. **Given** I'm on the sign-in screen, **When** I pick a fictional test account, **Then** I land on Today with that account's saved progress.
2. **Given** I signed in on my phone, **When** I sign in on a laptop with the same account, **Then** I see the same points and streak.

#### US-2: Placement quiz
1. **Given** it's my first sign-in, **When** I finish signing in, **Then** I'm sent to a short placement quiz before Today.
2. **Given** I finish the placement quiz, **When** I reach Today, **Then** my starting unit matches my result.

#### US-3: Daily challenge
1. **Given** I haven't done today's challenge, **When** I open the app, **Then** I see "Today's challenge" with 3 questions and "about 5 min".
2. **Given** I close the app after question 2, **When** I reopen it the same day, **Then** I resume at question 3.

#### US-4: Spot the bug
1. **Given** a Spot-the-bug question, **When** I tap a line, **Then** it highlights and Check becomes enabled.
2. **Given** I'm using a keyboard, **When** I Tab into the code, **Then** I can move between lines with the arrow keys and select with Enter.

#### US-5: Answer feedback
1. **Given** I'm on a question, **When** I tap Check, **Then** I see correct or incorrect (icon + text) and a 1–2 sentence explanation.
2. **Given** I lose connection, **When** I tap Check, **Then** I see "Not saved – Retry" and keep my place.

#### US-6: Points & personal streak
1. **Given** I answer all 3 questions, **When** the summary loads, **Then** I see my score, points earned and streak (up by 1 if I finished yesterday, back to 1 if I missed it).
2. **Given** I already finished today, **When** I open the challenge again, **Then** I can review my answers but earn no extra points or streak.

#### US-7: Study groups
1. **Given** I'm not in a group, **When** I tap Create group and enter a name, **Then** I see an invite code I can copy and share.
2. **Given** I enter an invalid invite code, **When** I tap Join, **Then** I see "That code doesn't match a group" and can try again.

#### US-8: Group streak
1. **Given** all members finish within the same group day, **When** the last one finishes, **Then** the group streak goes up by 1.
2. **Given** a member missed yesterday, **When** the new group day starts, **Then** the group streak resets to 0 and personal streaks are unaffected.

### Decisions (if any)
- **Open — group streak rule:** Lab 3 said the group streak grows when 75% of members finish; our Project Proposal says all eligible members. This draft uses the Proposal's rule (see US-8). Confirm by team vote before design freeze. — owner, date

### Next Steps
- [ ] Vote on the group streak rule (75% vs. all eligible members) and update US-8 if it changes (owner, before design freeze)
- [ ] Add a MoSCoW priority (M/S/C/W) to each user story, as required by the design proposal template (owner, due date)

_Source: [repo version at this commit](https://github.com/dhwani1210/CodeStreak/blob/fd8486f59cf778fc4e88f425375778f7c8bbbc4c/Docs/design/user-stories.md)_

## Architecture & Components

### Context

CodeStreak is a proposed responsive web app that helps learners practise reading and reviewing code through a five-minute daily challenge. This Lab 5 draft outlines components for demo-account sign-in, placement, daily practice, study groups, points, and shared streaks. It follows the merged [User Stories & Acceptance](#user-stories--acceptance) and [Data & Content](#data--content) drafts and describes a design, not an implemented system.

### Content

#### Main components

| Component | Responsibility |
| --- | --- |
| Web interface | Display challenges, collect answers, show feedback, and display personal progress and study-group progress on desktop and mobile browsers. |
| Authentication | Sign learners in with pre-created fictional test accounts and identify the learner making a request (US-1). Real-user registration is outside this demo flow. |
| Placement and daily challenge service | Use a placement result to select a starting difficulty (US-2), load a daily session, save its position for resuming (US-3), check answers, and return explanations (US-4, US-5). |
| Study-group service | Create groups, issue and validate invite codes, manage membership, and provide the group's progress view (US-7, US-8). |
| Progress and streak service | Record completed challenges, calculate points, and update individual progress and shared group streaks using rules to be confirmed by the team. |
| Backend data storage | Store user profiles, placement results, daily sessions, answers, group membership, and progress records. Detailed fields are described in [Data & Content](#data--content). |
| Challenge content files | Keep prepared questions, solutions, hints, and explanations in repository JSON or Markdown files reviewed through PRs, following the Data & Content draft. |

#### Proposed interaction and data flow

1. A learner signs in using a fictional test account; authentication identifies the learner for subsequent requests. On first sign-in, the placement component records a quiz result and selects a starting difficulty.
2. The interface requests the daily session. The challenge service loads questions from reviewed content files and retrieves any saved session position from backend storage.
3. The learner submits an answer. The challenge service checks it against the prepared solution and returns feedback.
4. The progress service records the attempt and applies the agreed completion, points, and streak rules. Repeated submissions must not award duplicate completion credit.
5. The interface retrieves updated personal and group progress and displays it to the learner.

Answer checking is proposed to use prepared answers rather than execute learner-submitted code. The team still needs to confirm this approach. The browser should receive only the question content needed before submission; answer checking and reward updates belong in trusted application logic. Group members see shared points and streaks, not other learners' answers. Failed saves should preserve the learner's place and allow retry without duplicate rewards (US-5, US-6). Exact access rules remain to be designed.

#### Technology status and scope

- Next.js / React and Supabase were proposed in [Meeting 01](https://github.com/dhwani1210/CodeStreak/blob/fd8486f59cf778fc4e88f425375778f7c8bbbc4c/Docs/Meeting%2001); they are not recorded as confirmed technology decisions.
- A possible mapping is Next.js / React for the web interface and application logic, with Supabase for authentication and data storage. Component boundaries above are logical responsibilities, not a requirement for separately deployed services.
- The Data & Content draft specifies Python first and JavaScript later. These are challenge-content languages, not a decision to execute Python on the server. React Native was mentioned for possible mobile work, not as a requirement for this Lab 5 draft.
- Reviewing AI-written code is a possible challenge topic; it does not imply that the MVP includes an AI API or generates challenges automatically.

### Decisions (if any)

- The team selected the Code Review App project with short daily practice and shared study-group streaks — A+ Monsters team, September 27, 2026, recorded in [Meeting 01](https://github.com/dhwani1210/CodeStreak/blob/fd8486f59cf778fc4e88f425375778f7c8bbbc4c/Docs/Meeting%2001).
- No final framework, hosting, or database decision is recorded in the available meeting notes. The technology mapping above is proposed for team review.

### Next Steps

- [ ] Confirm the technology stack and component boundaries (owner: Student 2 with the team; due date: to be agreed).
- [ ] Reconcile session size (User Stories: 3 questions; Data & Content flags a feature-list value of 5) and group streak eligibility (all members versus a threshold such as 3 of 4), including the group-day time boundary (owner: Student 2 with the User Stories and Data & Content authors; due date: to be agreed).
- [ ] Align stored records and access rules with the Data & Content and Risks & Constraints authors (owner: Student 2 with the relevant authors; due date: to be agreed).
- [ ] Complete peer review and merge this document before the team's designated publisher copies it to the Wiki Design page (owner: Student 2 and assigned reviewer; due: before Lab 5 Wiki publication).

_Source: [repo version at this commit](https://github.com/dhwani1210/CodeStreak/blob/fd8486f59cf778fc4e88f425375778f7c8bbbc4c/Docs/design/architecture.md)_

## Data & Content

### Context
This section covers what data CodeStreak saves and where the challenge content comes from. App data (accounts, sessions, streaks, groups) lives in the backend (Supabase is the proposed option from Meeting 01; not final yet). Challenge content lives as files in this repo so the team can review it through pull requests (F-32). Each item links to the user stories (US-1 to US-8) and the feature list (F-xx).

### Content

#### App data (saved in the backend; Supabase proposed)

| Entity | Key fields | Supports |
|--------|-----------|----------|
| **User** | id, display_name, email, language, level, points_total, personal_streak, last_session_date | US-1, US-2, US-6, F-01–F-03 |
| **Placement Result** | user_id, score, suggested_level, taken_at | US-2, F-05 |
| **Session** | id, user_id, date, challenge_ids, status (not started / in progress / done), score | US-3, US-6, F-06, F-14 |
| **Answer** | session_id, challenge_id, selected_answer, is_correct, used_hint, answered_at | US-4, US-5, F-11, F-13 |
| **Study Group** | id, name, invite_code, group_streak, created_by | US-7, US-8, F-20, F-22 |
| **Group Member** | group_id, user_id, joined_at | US-7, US-8, F-21 |

**Relationships**
- A User has one Placement Result and one Session per day.
- A Session has one Answer per challenge.
- A User can be in a Study Group through Group Member.

#### Challenge content (files in the repo)
- **Where:** one JSON or Markdown file per challenge, added and reviewed through PRs (F-32).
- **Template fields:** id, language, level, type, code, correct_answer, choices (if any), hint, explanation (F-33).
- **Challenge types:** Spot the bug (F-07), Predict the output (F-08), AI code check (F-09), Cleaner version (F-10).
- **Language:** Python first (F-02); JavaScript later (F-35).
- **Starter content:** about 40 reviewed Python challenges by v0.3 (F-34).
- **Quality:** every challenge has a 1–2 sentence plain-language explanation (F-12) and is reviewed by at least one teammate before merging.

#### Rules the data has to follow
- **Points:** 10 per correct answer, 5 if a hint was used (F-24).
- **Personal streak:** +1 for each day with a completed session; resets after a missed day (F-18). Days use the user's local date.
- **Group streak:** +1 when enough members play in a day, e.g. 3 of 4 (F-22).

#### Privacy
- Collect only what we need: name, email and progress.
- Passwords are handled by the sign-in provider, never stored by us.
- Group members see points and streaks, not each other's answers.
- Users can delete their account and all saved data (F-31).
- Development and testing use fictional test accounts only (US-1).

### Decisions (if any)
- Store challenge content as files in the repo, not in the database, so it can be reviewed through PRs. Team, proposal (Sept 2026).

### Next Steps
- [ ] Confirm the backend (Supabase proposed in Meeting 01) (Team, Dec 7, 2026)
- [ ] Agree on challenges per session: US-3 says 3, F-06 says 5 (Team, Dec 7, 2026)
- [ ] Agree on the group streak rule: US-8 says all members, F-22 says 3 of 4 (Team, Dec 7, 2026)
- [ ] Write the challenge template file (F-33) (Dhwani, Dec 7, 2026)
- [ ] Create the backend tables from the list above (Dev Lead, Dec 14, 2026)

_Source: [repo version at this commit](https://github.com/dhwani1210/CodeStreak/blob/fd8486f59cf778fc4e88f425375778f7c8bbbc4c/Docs/design/Data-content.md)_

## Risks & Constraints

### Context
This section lists the limits we are working within and the main things that could go wrong, with how we plan to handle each one. Our two biggest risks are keeping steady progress while working asynchronously, since all four of us balance this project with full-time jobs at different companies, and wrong answer keys in AI-generated challenges.

### Content

**Constraints**

- **Time:** about 6 working weeks for Build 1 once winter break is taken out; all four of us work full-time.
- **Skills:** we are new to Next.js and Supabase, so we use AI coding assistants with a required teammate review on every pull request.
- **Cost:** free tiers only (Supabase and Vercel are our proposed tools).
- **Devices:** designed for phones at 375 px wide, responsive from 320 px up to desktop.
- **Data:** challenges and seed data are generated before launch, never live, and a teammate checks every answer key.
- **Privacy:** fictional test accounts only (for example, @example.com addresses); no real names, emails or personal details.

**Risks**

| Risk | Impact | Likelihood | Mitigation |
| --- | --- | --- | --- |
| Async work drifts without sprint deadlines | High | High | Weekly stand-ups, bi-weekly demo; cards stuck more than 3 days are flagged and split or reassigned |
| AI-generated answer key is wrong | High | Medium | Generate before launch; a teammate reviews every question; reviewed_by is required to publish |
| Team is new to Next.js and Supabase | High | Medium | Build one thin end-to-end slice first (sign-in + one challenge) by end of Build 1 week 2; pair on the first PRs |
| Misconfigured RLS leaks another user's data | High | Low | RLS policy in our Definition of Done; two-account test on every new table |
| Streak bugs at midnight or across time zones | Medium | Medium | Server-side dates only; one isolated route with unit tests |
| Group streak feels punishing, not motivating | Medium | Medium | Ask about it during the usability check; fall back to the Lab 3 75% rule if needed |
| Winter break slows Build 1 | Medium | High | Plan ~6 working weeks, not 8; cut Should/Could stories first |
| Free-tier limits on Supabase or Vercel | Low | Low | Small app, fictional data only; monitor usage |

### Decisions (if any)
- Kanban with a bi-weekly review and retro instead of fixed sprints, because we all balance this project with full-time jobs - team, Nov 2026
- Every PR needs one teammate's approval within 72 hours - team, Nov 2026

### Next Steps 
- [ ] Add these risks to the GitHub Project board as a tracked card (Nicole, Dec 4)
- [ ] Review risks at each bi-weekly retro and update likelihood (Nicole, ongoing)

_Source: [repo version at this commit](https://github.com/dhwani1210/CodeStreak/blob/fd8486f59cf778fc4e88f425375778f7c8bbbc4c/Docs/design/risks-constraints.md)_
