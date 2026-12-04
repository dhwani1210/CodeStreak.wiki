# Proposal

_Generated from [`Docs/design/proposal/`](https://github.com/dhwani1210/CodeStreak/tree/main/Docs/design/proposal) by the wiki sync workflow. Edit the files in the repo, not this page._

**A+ Monsters — DIGT1161 Design Proposal: CodeStreak**

- **Course:** DIGT1161 Communication & Teamwork in Software Development
- **Team:** A+ Monsters · **Product:** CodeStreak (code review app)
- **Repo:** [github.com/dhwani1210/CodeStreak](https://github.com/dhwani1210/CodeStreak) · **Term:** Fall 2026 – Winter 2027
- **Version:** 1.0 (Final) · **Due:** December 4, 2026

| Name | Starting role |
| --- | --- |
| Dhwani Patel | PM / Facilitator / Documentation |
| Yuhong (Cedric) Lin | QA / Reviewer |
| Yvonne Lu (Yve) | Dev / Prototype lead |
| Nicole Gililov | Design / Architecture (design proposal lead) |

## 0) Revision History

| Version | Date | Author | Summary of changes |
| --- | --- | --- | --- |
| 1.0 | 2026-12-03 | Dhwani Patel | Final version. Aligned the text with the CodeStreak user-journey designs in Figma; settled the group streak rule; added stories for review mistakes, nudges, leaderboard and streak freeze; added a Build 1 plan; removed placeholders. |
| 0.1 | 2026-11-13 | Nicole Gililov | First full draft built from the Project Proposal, Lab 3 and Lab 4. |

_Source: [repo version at this commit](https://github.com/dhwani1210/CodeStreak/blob/fd8486f59cf778fc4e88f425375778f7c8bbbc4c/Docs/design/proposal/revision-history.md)_

## 1) Project Overview

### Executive Summary

CodeStreak is a mobile-first web app that helps CS students who know Python basics learn to review AI-written code in about 5 minutes a day. Each daily lesson has 3 short questions: predict the output, spot the bug, or review AI code. Every question shows what the AI was asked to do, and every answer gets a short explanation.

Learners keep a personal streak, earn XP, and can join a study group of up to 5 classmates who share a group streak. Our unique angle is training the skill AI coding assistants now demand: judging whether code does what it was supposed to do, not just writing it.

This document turns our approved Project Proposal into a buildable design: user-journey screens in Figma, a data model, a style guide, an architecture, our team workflow, a test plan and a timeline. The MVP covers four epics: sign-in with demo test accounts, the daily lesson, progress and streaks, and study groups. It will be built from December 5, 2026 and shown on April 5–7, 2027. Public registration and real personal data are out of scope.

### 1.1 Problem Statement

CS students who know Python basics increasingly use AI assistants to write their code. That code often runs and looks clean while hiding bugs, security flaws or wrong logic. Most courses teach students to write code, not to read and review it, so learners like our persona Bob submit AI code they can't properly judge. Long courses don't fit their schedules, and practising alone is hard to stick with. We are solving the lack of quick, regular code review practice with clear feedback.

### 1.2 Users & Context

- Primary users: CS students who know Python loops, functions and basic data structures, and who use AI coding assistants. Secondary: bootcamp graduates and junior developers.
- User needs (top 3): (1) practise spotting problems in AI-written code; (2) short sessions that fit gaps like a 20–30 minute commute; (3) outside motivation to keep going, such as friends and a shared streak.
- Context & constraints: mostly a phone on the go and a laptop at home; designed at 375 px and responsive to desktop. Transit connections are spotty, so answers retry and lessons resume where the learner left off. Accessibility target: WCAG 2.2 AA, 44×44 px tap targets, code at 14 px or larger, and right/wrong shown with an icon and words, never colour alone.

### 1.3 Value Proposition

CodeStreak is the "Duolingo for code review": one 3-question lesson a day, about 5 minutes, with an explanation after every answer. Unlike courses, videos or blogs, it is hands-on and fits into a commute. Unlike learning alone, a shared group streak and friendly nudges keep classmates accountable. Unlike general coding apps, every question shows what the AI was asked to do above the code it wrote, so learners practise the real skill: judging whether code does what it was supposed to do.

### 1.4 Goals & Non-Goals

- Goals (MVP, in scope): sign in with a demo test account and take or skip a placement quiz; a daily lesson of 3 Python questions (predict the output, spot the bug, review AI code) with feedback; XP, a personal streak and progress on a learning map; create or join a study group with an invite code and share a group streak.
- Next if time allows (Should / Could): review past mistakes, nudge a groupmate, a weekly group leaderboard, a streak freeze.
- Non-goals (out of scope this term): public registration and real personal data; adaptive difficulty; languages other than Python; an in-browser code sandbox; native iOS or Android apps; push or email notifications.

### 1.5 Problem Space & Proto-Persona

#### Problem Statement (How Might We)

How might we help CS students who know Python basics build a daily habit of reviewing AI-generated code and recognising errors, despite having only short gaps of time on their phones and little motivation to practise alone?

This HMW carries over from our Project Proposal, refined with the time and motivation constraints from Lab 3. A student who knows Python basics may struggle to judge unfamiliar AI-generated code because they lack repeated review practice and clear feedback. As a result, incorrect code can slip into assignments and internship work. These causes and impacts are assumptions based on our own experience, not research findings.

#### Proto-Persona: Bob

Bob is fictional. His profile and quote are assumptions, not interview evidence.

| Name / age | Bob, 22 |
| --- | --- |
| Context | Third-year CS student with a part-time internship; uses ChatGPT or Claude for most assignments |
| Quote | "The AI's code usually runs, so I submit it. I just can't tell when it's quietly wrong." |
| Goals | Understand unfamiliar code quickly, including AI code · Catch bugs before a grader or teammate does · Feel confident in internship code reviews instead of only approving · Build job-ready skills for interviews |
| Frustrations | AI code looks clean, so subtle bugs and security issues slip past · Courses teach writing code, rarely reviewing it · Long courses don't fit around classes, work and commuting |
| Environment | Time-poor · Studies on his phone during a 20–30 minute commute · Laptop at home · Motivated more by classmates than solo goals |

#### Mini-Personas

The mini-personas test where Bob might be wrong. All four personas appear as members of the same study group in our Figma journey (bob_commute, priya_codes, marcus_dev, jordan_j).

| Mini-persona | Contrast with Bob | What it tests | Design impact if confirmed |
| --- | --- | --- | --- |
| Priya, 29, bootcamp grad, job hunting | Studies in long evening blocks on a laptop | Is 5-minute mobile practice the right format? | Desktop layout must be equally good; Review mistakes gives her more to do after the daily lesson. |
| Marcus, 24, junior developer | Not a student; cares about security and performance | Is AI code review a felt need? | Later units use pull-request-style snippets; juniors become a second segment. |
| Jordan, 19, first-year CS student | Doesn't know the basics yet | Is "knows the basics" the right entry point? | A "Read it" world before "Spot the bug", and a skippable placement quiz that starts beginners at Level 1. |

Validation status: Bob and the mini-personas are assumption-based. To sanity-check them, we discussed the 5-question interview script from our Project Proposal within our team: four Digital Technologies students who work full-time and use AI coding tools. Our answers broadly matched Bob's situation (heavy AI use, little review practice, studying in short gaps), but this is a small and biased sample because we designed the product. We treat every persona detail as a hypothesis, and the usability check in [Section 9](#91-usability-checks-3-participants) is our first test with people outside the team.

### 1.6 Creative Problem Solving (Clarify – Ideate – Converge)

We chose a mobile-first micro-learning app with group streaks because it fits learners' short time gaps and teaches by doing, not by watching or reading.

#### Clarify

##### Facts

- Code review is a core industry skill for developers.
- AI-generated code often looks correct but can contain bugs, security issues and hallucinated APIs.

##### Assumptions (to test)

- Learners know Python loops, functions and basic data structures.
- Learners use AI assistants to write code and don't check the output thoroughly.
- Learners want quick learning on the go, mostly on a phone.
- A shared streak in a group of up to 5 motivates rather than stresses.
- Short daily practice builds real review skill, not just familiarity with our question format.
- Questions can be answered by tapping lines or choosing options, without running code.

#### Ideate

| # | Idea | Source |
| --- | --- | --- |
| 1 | Mobile micro-learning app with AI code review challenges, basic to advanced | Proposal, Lab 3 Idea A |
| 2 | Gamification: XP, streaks, study groups | Lab 3 Idea B |
| 3 | "Spot the bug" puzzles | Lab 3 Idea C |
| 4 | Offline content for spotty connections | Lab 3 Idea D |
| 5 | Pairing with a senior developer to learn review | Proposal |
| 6 | YouTube video series | Proposal |
| 7 | Blogs and company review guidelines | Proposal |
| 8 | Certification course or workshops on secure code review | Proposal |

#### Converge

We combined ideas 1, 2 and 3 into one concept. Idea 4 became a reliability requirement (resume and retry on a bad connection) rather than full offline mode.

| Criterion | Why the chosen concept wins |
| --- | --- |
| Desirability | Self-paced and 5 minutes long, unlike courses, exams or workshops. Hands-on, unlike videos or blogs. The group streak adds the outside motivation Bob says he needs. |
| Feasibility | Tap-a-line and multiple-choice answers need no code execution, so Next.js and Supabase can deliver it within the course timeline. |
| Viability | It complements senior mentoring (idea 5) instead of replacing it: learners arrive at real reviews better prepared. |

Rejected for the MVP: senior pairing (doesn't scale and depends on others' time), video and blogs (passive), certification and workshops (too long for the persona's schedule).

How the concept evolved after Lab 4: Lab 3 proposed that the group streak grows when 75% of members finish, and the Proposal required everyone. The final design settles between them: one member may miss in groups of 3 or more, so one busy day doesn't break the whole group's streak. We also added a "Review mistakes" session so learners revisit wrong answers, and a nudge so groupmates can remind each other before the streak breaks.

_Source: [repo version at this commit](https://github.com/dhwani1210/CodeStreak/tree/fd8486f59cf778fc4e88f425375778f7c8bbbc4c/Docs/design/proposal/project-overview)_

## 2) Requirements

### 2.1 User Stories (MoSCoW priority)

14 stories across our 4 MVP epics. All Must stories are in Build 1; Should stories follow in Build 2; Could stories are built only if time allows. Won't-have items are listed under [Non-Goals in 1.4](#14-goals--non-goals).

| ID | Epic | As a… | I want… | So that… | Priority |
| --- | --- | --- | --- | --- | --- |
| US-1 | 1 Onboarding | demo learner | to sign in with a pre-created demo test account | my progress is saved across devices with no real personal data | M |
| US-2 | 1 Onboarding | new learner | to take a short placement quiz or skip it | I start at a level that fits my skill | S |
| US-3 | 2 Daily lesson | learner | a daily lesson of 3 questions | I practise code review every day in about 5 minutes | M |
| US-4 | 2 Daily lesson | learner | to tap the line I think contains the bug | I can answer quickly on a small screen | M |
| US-5 | 2 Daily lesson | learner | to see what the AI was asked to do above its code | I judge whether the code does what it was supposed to | M |
| US-6 | 2 Daily lesson | learner | an explanation after each answer | I understand why the AI-written code was right or wrong | M |
| US-7 | 3 Progress | learner | to earn XP and see my personal streak | I get instant feedback and a reason to come back | M |
| US-8 | 3 Progress | learner | to see my progress on a learning map of worlds and units | I know what I've finished and what's next | S |
| US-9 | 3 Progress | learner | to retry questions I got wrong in a review session | I fix my weak spots, and the review also keeps my streak | S |
| US-10 | 3 Progress | learner | a streak freeze that covers one missed day | one busy day doesn't wipe out a long streak | C |
| US-11 | 4 Groups | learner | to create a study group or join one with an invite code | I can practise with my classmates | M |
| US-12 | 4 Groups | group member | to see our group streak and who finished today | we keep each other on track | M |
| US-13 | 4 Groups | group member | to nudge a groupmate who hasn't practised yet | they get a friendly reminder before the streak breaks | S |
| US-14 | 4 Groups | group member | to see this week's group leaderboard by XP | we have some friendly competition | C |

### 2.2 Acceptance Criteria (Given/When/Then)

Business rules shared by several stories are defined once here; the criteria for each story below refer to them.

- **XP:** +15 XP per correct answer in a daily lesson (45 XP for 3/3); +5 XP per mistake cleared in a review session. A finished lesson can be reviewed but never earns XP twice.
- **Personal streak:** a day counts when the learner finishes the daily lesson or a review session, by the learner's local calendar day. The streak goes up by 1 if the previous day counted and restarts at 1 after a missed day, unless a streak freeze covers it (US-10).
- **Group streak:** groups have up to 5 members. A group day counts when every eligible member finishes a lesson or review, except that one member may miss in groups of 3 or more. The group day follows the creator's time zone. A member who joins today becomes eligible tomorrow. If a group day doesn't count, the group streak resets to 0; personal streaks are not affected.
- **Dates:** all streak dates are calculated on the server from server time, never from the phone's clock.

#### Criteria by Story

##### US-1 Demo sign-in

- **Given** I'm on the sign-in screen, **When** I pick a demo test account, **Then** I land on the Learn page with that account's saved progress.
- **Given** I signed in on my phone, **When** I sign in on a laptop with the same account, **Then** I see the same XP and streak.

##### US-2 Placement

- **Given** it's my first sign-in, **When** I finish signing in, **Then** I see "Find your starting level" with Take the quiz and Skip – start at Level 1.
- **Given** I finish the 8-question quiz, **When** I reach the Learn page, **Then** my starting unit matches my result.

##### US-3 Daily lesson

- **Given** I haven't done today's lesson, **When** I open the app, **Then** I see "Today's challenge" with "3 questions, about 5 minutes" and a Start button.
- **Given** I close the app after question 2, **When** I reopen it the same day, **Then** I resume at question 3.
- **Given** I lose my connection, **When** I tap Check, **Then** I see "Your answer wasn't saved" with Retry, and I keep my place.

##### US-4 Tap a line

- **Given** a spot-the-bug question, **When** I tap a line, **Then** it is marked "Selected" and Check becomes enabled.
- **Given** I'm using a keyboard, **When** I Tab into the code, **Then** Up/Down arrows move between lines and Enter selects one.

##### US-5 AI prompt shown

- **Given** any question, **When** it loads, **Then** the instruction says what the AI was asked to do (for example "The AI wrote this to average a list") above the code.

##### US-6 Explanation

- **Given** I answer correctly, **When** I tap Check, **Then** I see a check icon, "Correct – nice catch!" and a 1–2 sentence explanation.
- **Given** I answer wrongly, **When** I tap Check, **Then** I see an X icon, "Not quite", the correct line marked, and an explanation of the fix.

##### US-7 XP and personal streak

- **Given** I answer all 3 questions, **When** the summary loads, **Then** I see my score, XP earned and streak, following the rules in [2.2](#22-acceptance-criteria-givenwhenthen).
- **Given** I already finished today, **When** I open the lesson again, **Then** I can review my answers but earn no extra XP or streak.

##### US-9 Review mistakes

- **Given** I got a question wrong, **When** I open Learn, **Then** "Review mistakes" shows the count, for example "Review 1 mistake".
- **Given** I answer a review question correctly, **When** I tap Finish, **Then** the mistake is cleared, I earn +5 XP, and today counts for my streak.

##### US-11 Create or join a group

- **Given** I'm not in a group, **When** I enter a group name and tap Create group, **Then** I see the group page with an invite code I can copy.
- **Given** I enter an invalid invite code, **When** I tap Join group, **Then** I see "That code doesn't match a group" and can try again.
- **Given** I'm not a member of a group, **When** I open its page by URL, **Then** I see an option to join and none of the group's data.

##### US-12 Group streak

- **Given** I open the group page, **When** it loads, **Then** I see the group streak, each member marked "Done today" or "Not yet", and how many more are needed today.
- **Given** a group of 4 where 3 members finish, **When** the third finishes, **Then** the page shows "Safe for today" and the group streak goes up by 1.
- **Given** a group of 4 where only 2 finish, **When** the next group day starts, **Then** the group streak resets to 0 and personal streaks are unchanged.

##### US-13 Nudge

- **Given** a groupmate shows "Not yet", **When** I tap Nudge, **Then** the button changes to "Nudged" and I can't nudge them again that day.
- **Given** I was nudged, **When** I next open Learn, **Then** I see "[name] nudged you in [group]" above today's challenge.

### 2.3 Assumptions & Constraints

- **Tech limits:** free tiers of Supabase and Vercel only; no code runs in the app, so every answer is a tapped line or a chosen option.
- **Time:** about 6 working weeks for Build 1 once winter break is taken out; all four of us work full-time.
- **Skills:** we are new to Next.js and Supabase, so we use AI coding assistants with a required teammate review on every pull request.
- **Devices:** designed for phones at 375 px wide, responsive from 320 px to desktop.
- **Data:** questions and seed data are generated before launch, never live, and a teammate checks every answer key.
- **Privacy:** demo test accounts only (for example @example.com addresses); no real names, emails or personal details.
- **Assumption:** learners already know Python basics and use AI assistants; our personas and team discussion suggest this but do not prove it.

_Source: [repo version at this commit](https://github.com/dhwani1210/CodeStreak/tree/fd8486f59cf778fc4e88f425375778f7c8bbbc4c/Docs/design/proposal/requirements)_

## 3) Figma Design

Our design has gone through two iterations. The Lab 4 prototype tested the core daily loop on 3 screens. The current CodeStreak user-journey file designs 16 screens across 3 journeys, including onboarding, mistakes review and study groups.

### 3.1 Figma Links

- Design file (current): [CodeStreak – User Journeys](https://www.figma.com/design/sBFooN4tBqwzAhTBtXd2Vx/CodeStreak-%E2%80%94-User-Journeys--Light-?node-id=0-1)
- Prototype (Present mode, Lab 4 iteration): [Daily Review – Lab 4 Prototype](https://www.figma.com/proto/hKdimCYjp8BrALYLpgQbHB/Daily-Review-%E2%80%93-Lab4-Prototype?node-id=4-30&page-id=0%3A1&starting-point-node-id=4%3A30)
- Components: the shared components (top bar, tab bar, code viewer, answer option, feedback sheet, member row, buttons) are reused across all journey frames in the design file.

### 3.2 Screen Inventory

| Screen ID | Name | Purpose | Status |
| --- | --- | --- | --- |
| S-1 | Sign in | Pick a demo test account | Draft (being changed from email sign-up to a demo-account picker) |
| S-2 | Placement | Take the 8-question quiz or skip to Level 1 | Draft |
| S-3 | Learn (Today's quest) | Today's challenge card, learning map, streak and XP | Draft |
| S-4 | Question: predict the output | Multiple choice under the AI's code | Draft |
| S-5 | Question: spot the bug | Tap the line with the bug, then Check | Draft |
| S-6 | Feedback: correct | Success sheet, explanation, Continue | Draft |
| S-7 | Feedback: not quite | Error sheet, correct line marked, explanation of the fix | Draft |
| S-8 | Lesson complete | XP, score and streak; Back to path | Draft |
| S-9 | Learn (streak frozen) | Banner when a freeze covered a missed day; Review mistakes card | Draft |
| S-10 | Review mistakes | Retry a question answered wrongly | Draft |
| S-11 | Review complete | Mistakes cleared, +5 XP, streak extended | Draft |
| S-12 | Study groups | Create a group or join with an invite code | Draft |
| S-13 | Group page | Group streak, invite code, who finished today, Nudge | Draft |
| S-14 | Learn (nudged) | Nudge banner above today's challenge | Draft |
| S-15 | Group page (safe for today) | Confirmation that enough members finished | Draft |
| S-16 | Weekly leaderboard | Group XP podium, Monday to Sunday | Draft |
| S-17 | Settings | Theme, sign out, demo account | Planned for Build 1 |
| S-18 | Question: review AI code | Multiple choice on whether the code meets the AI prompt | Planned for Build 1 (reuses S-4 layout) |

All designed screens are in the CodeStreak design file linked in [3.1](#31-figma-links), grouped by user journey.

### 3.3 User Journeys

Each journey is a numbered sequence of real screens. Together they cover all four epics.

![Journey 1: First day user journey screens](https://github.com/dhwani1210/CodeStreak/raw/fd8486f59cf778fc4e88f425375778f7c8bbbc4c/Docs/design/proposal/figma-design/images/journey-1-first-day.png)

*Figure 1. Journey 1: First day. A new student signs in, skips the placement quiz, finds today's quest on the learning map, answers their first question and finishes their first lesson.*

![Journey 2: Catch the bug user journey screens](https://github.com/dhwani1210/CodeStreak/raw/fd8486f59cf778fc4e88f425375778f7c8bbbc4c/Docs/design/proposal/figma-design/images/journey-2-catch-the-bug.png)

*Figure 2. Journey 2: Catch the bug. A student missed yesterday, but a freeze kept their streak alive. They tap the wrong line, read why, then clear the mistake in a review session and the streak is extended.*

![Journey 3: Study group user journey screens](https://github.com/dhwani1210/CodeStreak/raw/fd8486f59cf778fc4e88f425375778f7c8bbbc4c/Docs/design/proposal/figma-design/images/journey-3-study-group.png)

*Figure 3. Journey 3: Study group. Priya creates a group and shares the invite code. She nudges a friend who hasn't practised yet, the friend does a lesson, the group is safe for the day, and everyone sees the weekly leaderboard.*

| Journey | Screens | Success criteria |
| --- | --- | --- |
| 1 First day | S-1 → S-2 → S-3 → S-4 → S-6 → S-8 | A new learner reaches today's lesson within 2 minutes of signing in and finishes 3 questions in about 5 minutes. |
| 2 Catch the bug | S-9 → S-5 → S-7 → S-10 → S-11 | After a wrong answer, the learner can say why it was wrong and clears the mistake in one review. |
| 3 Study group | S-12 → S-13 → S-14 → S-15 → S-16 | The learner creates or joins a group with a code and can tell who still needs to practise today. |

### 3.4 Accessibility in Design

- Colour contrast (WCAG 2.2 AA): text at least 4.5:1. Right and wrong always use an icon and words ("Correct – nice catch!", "Not quite"), never colour alone; the selected and correct lines are also labelled with text badges.
- Focus order: top bar → instruction → code lines → answer options → Check, with a visible 2 px focus ring.
- Labels and errors: every icon button (theme toggle, close) has a label; every error says what happened and what to do (see [6.2 Microcopy](#62-microcopy)).
- Touch targets: answer options, Nudge and tab bar items are at least 44×44 px.

_Source: [repo version at this commit](https://github.com/dhwani1210/CodeStreak/tree/fd8486f59cf778fc4e88f425375778f7c8bbbc4c/Docs/design/proposal/figma-design)_

## 4) Information Architecture & Data

### 4.1 Sitemap / Navigation

The app has three tabs. The top bar on every tab shows the streak, XP and a light/dark theme toggle.

- Sign in (S-1) → Placement (S-2, first visit only)
- Learn tab (S-3, with S-9 and S-14 as banner states)
  - Today's challenge → Question (S-4, S-5, S-18) → Feedback (S-6, S-7) → Lesson complete (S-8)
  - Review mistakes (S-10) → Review complete (S-11)
  - Learning map: worlds (for example "World 1: Read it", "World 2: Spot the bug") made of units ("Loops and range", "Functions and returns")
- Groups tab → Study groups (S-12) → Group page (S-13, S-15) → Weekly leaderboard (S-16)
- Settings tab (S-17)

The tab bar sits at the bottom on phones and becomes a left sidebar on desktop. Question screens hide the tab bar so learners can focus; the close (X) button returns to Learn and saves their place.

### 4.2 Content / Data Model

Each learner gets their own daily lesson from their current unit, so the placement result decides which questions they see.

| Entity | Key fields | Notes |
| --- | --- | --- |
| User | id, display_name, time_zone, xp, streak, last_counted_date, freezes, current_unit_id | Demo test accounts only. Each user reads only their own row. |
| World | id, title, order | Groups units by skill, for example "Read it" then "Spot the bug". |
| Unit | id, world_id, title, order | For example "Loops and range"; later units unlock in order. |
| Question | id, unit_id, type (predict output / spot the bug / review AI code), ai_prompt, code, options, answer_key, explanation, reviewed_by | The answer key stays on the server. A question can't be published until a teammate fills reviewed_by. |
| Lesson | id, user_id, date, unit_id, question_ids (3), status | One daily lesson per learner per day. |
| Attempt | id, user_id, question_id, lesson_id, answer, is_correct, created_at | One per question per lesson, so XP can't be earned twice. |
| Mistake | user_id, question_id, created_at, cleared_at | Feeds Review mistakes; cleared when answered correctly. |
| Group | id, name, invite_code, creator_id, time_zone, streak | Up to 5 members; the creator's time zone sets the group day. |
| Group Member | group_id, user_id, joined_at | Eligible for the streak from the next group day. |
| Group Day | group_id, date, eligible_members, completed_members, counted | Records who finished each day so the group streak is fair. |
| Nudge | group_id, from_user, to_user, date | At most one per sender, member and day. |

The weekly leaderboard is calculated from Attempts (XP earned Monday to Sunday), so it needs no table of its own. Every table has a Supabase Row Level Security policy: learners read only their own data, and group members see only each other's display names, daily completion and weekly XP.

_Source: [repo version at this commit](https://github.com/dhwani1210/CodeStreak/tree/fd8486f59cf778fc4e88f425375778f7c8bbbc4c/Docs/design/proposal/information-architecture)_

## 5) UI Specifications

### 5.1 Layouts per Screen

All screens are designed on a 375 × 812 phone frame with 16 px side margins and 14–16 px between blocks. Breakpoints: phone 320–599 px; tablet 600–1023 px (content max 560 px, centred); desktop 1024 px and up (left sidebar, content max 720 px).

| Screen | Layout | Annotations |
| --- | --- | --- |
| S-3 Learn | Top bar (streak, XP, theme toggle) → Today's challenge card → learning map → tab bar | Challenge card shows "3 questions, about 5 minutes" and a Start button. Locked units show a padlock and "Locked". |
| S-4 / S-5 Question | Close (X) + progress bar → "Question 1 of 3 \| unit name" → instruction → code console → answer options → Check pinned at the bottom | Tab bar hidden. Answer options are 56 px tall. On desktop the code and options sit side by side. |
| S-6 / S-7 Feedback | Feedback sheet slides up over the bottom of the question | Icon + headline + 1–2 sentence explanation + Continue. The selected and correct lines get text badges. |
| S-8 / S-11 Complete | Mascot → headline → stacked result cards (XP, score, streak) → Back to path | Streak card says why it changed, for example "Streak: 13 days (extended today)". |
| S-12 Study groups | Explainer of the streak rule → Start a group card → Have a code? card | Explains "one person can miss in groups of 3 or more" before anyone joins. |
| S-13 / S-15 Group page | Group card (name, group streak, invite code) → "Today" status line → member rows | Member rows: avatar initials, name, "Done today" or "Not yet", Nudge button. |
| S-16 Leaderboard | Week range → top-3 podium → ranked rows below | Shows XP earned this week only. |

### 5.2 Style Guide

The visual style (colour palette and typography) is still being explored in Figma and will be finalized during Build 1. Whatever we choose must meet these rules:

- **Contrast:** text at least 4.5:1 in both the light and dark themes; right and wrong never shown by colour alone.
- **Text size:** answers and body text at least 16 px; code in a monospaced font at 14 px or larger, with line numbers.
- **Iconography:** every icon is paired with a text label or a screen-reader name.
- **Components:** Button (primary, secondary, success, danger), Answer option, Code console, Feedback sheet, Top bar chips (streak, XP), Tab bar, Member row, Result card.
- **States:** default, hover, focus (2 px ring), pressed, disabled (Check stays disabled until an answer is chosen), selected and error.

_Source: [repo version at this commit](https://github.com/dhwani1210/CodeStreak/tree/fd8486f59cf778fc4e88f425375778f7c8bbbc4c/Docs/design/proposal/ui-specifications)_

## 6) Interaction Design

### 6.1 States & Behaviours

- **Loading:** grey placeholder cards while Learn or a question loads.
- **Empty:** the Groups tab, when the learner is in no group, shows how group streaks work plus Start a group and Have a code?; Review mistakes is hidden when there are none.
- **Success:** success feedback sheet with a check icon, "Correct – nice catch!" and the explanation; the progress bar fills by one third.
- **Error (wrong answer):** error sheet with an X icon, "Not quite", the correct line badged "Correct line" and an explanation of the fix. The question is added to Review mistakes.
- **Error (system):** a failed save shows Retry and keeps the learner's place; an invalid invite code keeps the typed code so it can be corrected.
- **Streak at risk:** the frozen-streak banner on Learn says what happened and what to do ("Streak: 12 days – frozen. Do a lesson today to keep it.").
- **Keyboard and focus:** Tab moves through each screen in reading order; inside the code, Up/Down arrows move between lines and Enter selects one. After Check, focus moves to the feedback sheet so screen readers announce the result. Closing a question returns focus to the Today's challenge card.

### 6.2 Microcopy

The tone is friendly and blame-free: "Not quite", never "Wrong".

| Type | Where | Text |
| --- | --- | --- |
| Error | Failed save | "Your answer wasn't saved. Check your connection and try again." |
| Error | Wrong invite code | "That code doesn't match a group. Check it and try again." |
| Feedback | Correct answer | "Correct – nice catch!" |
| Feedback | Wrong answer | "Not quite" + explanation of the fix |
| Empty state | Learn, lesson done | "You're done for today. Come back tomorrow to keep your streak." |
| Banner | Streak frozen | "Streak: 12 days – frozen. Do a lesson today to keep it." |
| Banner | Nudged | "priya_codes nudged you in Interview Prep Crew" |
| Status | Group page | "1 more needed today" / "Safe for today. 3 of 4 finished (3 needed)." |
| Helper | Nudge | "You can nudge each member once a day." |
| Tooltip | Streak chip | "Days in a row you've finished a lesson or review" |
| Button labels | Throughout | Start · Check · Continue · Finish · Back to path · Review 1 mistake · Take the quiz · Skip – start at Level 1 · Create group · Join group · Nudge |

_Source: [repo version at this commit](https://github.com/dhwani1210/CodeStreak/tree/fd8486f59cf778fc4e88f425375778f7c8bbbc4c/Docs/design/proposal/interaction-design)_

## 7) System Overview

### 7.1 Architecture

CodeStreak has three runtime parts and a separate content pipeline. Answer keys and the Supabase service key never reach the browser.

- **Client:** Next.js (React) web app, mobile-first and responsive, hosted on Vercel.
- **Server / API:** Next.js server routes check answers and update XP and streaks.
- **Storage:** Supabase (Postgres database + Auth) with Row Level Security on every table.
- **Content:** an AI drafts questions before launch, a teammate checks every answer key, then a seed script loads only approved questions. Nothing is generated live.

![System architecture: the learner's browser, the Next.js app on Vercel and Supabase at runtime, plus a content pipeline where an LLM drafts questions, a teammate reviews them and a seed script loads approved questions into Supabase](https://github.com/dhwani1210/CodeStreak/raw/fd8486f59cf778fc4e88f425375778f7c8bbbc4c/Docs/design/proposal/system-overview/images/architecture.png)

*Figure 4. System architecture · 3 runtime parts, 3-step content pipeline*

| Route | What it does | Stories |
| --- | --- | --- |
| `GET /api/today` | Today's lesson (no answer keys) and where the learner left off | US-3, US-5 |
| `POST /api/answer` | Checks an answer, returns the result and explanation, records a mistake | US-4, US-6, US-9 |
| `POST /api/complete` | Awards XP and updates the personal and group streak | US-7, US-12 |
| `GET /api/review`, `POST /api/review/answer` | Lists open mistakes and clears them when answered correctly | US-9 |
| `POST /api/groups`, `POST /api/groups/join` | Creates a group or joins one with a code | US-11 |
| `GET /api/groups/[id]` | Group streak, today's status and members | US-12 |
| `POST /api/groups/[id]/nudge` | Sends one nudge per member per day | US-13 |
| `GET /api/groups/[id]/leaderboard` | This week's XP by member | US-14 |

### 7.2 External Services / APIs

| Service | Purpose | Auth | Notes |
| --- | --- | --- | --- |
| Supabase | Database, sign-in, Row Level Security | Public key in the browser (limited by RLS); service key on the server only | Free tier; keys in environment variables, never in GitHub |
| Vercel | Hosting, plus a preview site for every pull request | GitHub login | Free tier |
| GitHub | Code, issues, Project board, /docs | Team accounts | Free |
| Figma | Designs, user journeys, prototype, comments | Team accounts | View-only links shared for grading |
| Claude / OpenAI Codex | Drafting questions, seed data and code | Team members' own accounts | Used before launch only; a teammate reviews everything it produces |

_Source: [repo version at this commit](https://github.com/dhwani1210/CodeStreak/tree/fd8486f59cf778fc4e88f425375778f7c8bbbc4c/Docs/design/proposal/system-overview)_

## 8) GitHub Workflow (Course Conventions) & Team Roles

We work in Kanban (Backlog → In progress → In review → Done) with a live review and retro every 2 weeks, because all four of us work full-time on different schedules. Roles are starting points; anyone can pick up any card.

### 8.1 Roles and Workload

| Member | Role | Design phase (this document) | Build 1 focus |
| --- | --- | --- | --- |
| Nicole Gililov | Design / Architecture | Leads this proposal; Figma user journeys; data model; [Sections 3–6](#3-figma-design) | Learn map, question and feedback screens; design updates from usability findings |
| Yvonne Lu (Yve) | Dev / Prototype lead | Lab 4 prototype; system overview and API routes ([Section 7](#71-architecture)); repo and Vercel setup | Supabase schema and RLS, demo sign-in, lesson and answer routes |
| Dhwani Patel | PM / Facilitator / Docs | Personas and team interviews ([1.5](#15-problem-space--proto-persona)); requirements and business rules ([Section 2](#21-user-stories-moscow-priority)); project plan ([Section 12](#12-milestones--project-plan)); final edit | Build 1 tickets and board, question content with AI, groups and nudge features |
| Yuhong (Cedric) Lin | QA / Reviewer | Testing plan, accessibility and risks ([Sections 9–11](#91-usability-checks-3-participants)); rubric check | Usability check, functional tests, streak unit tests, accessibility audits |
| Rotating | Board keeper (every 2 weeks) | Keeps the GitHub board accurate, enforces WIP limits, flags cards stuck more than 3 days | Same |

To keep the workload even, each member owns at least one epic's tickets in Build 1, and every pull request is reviewed by a different member than its author. Contributions are visible on the GitHub board and in commit and review history.

### 8.2 Communication Plan

| Channel | Used for | Response time |
| --- | --- | --- |
| WhatsApp | Weekly written stand-up (done / next / blockers), quick questions, polls | 24 hours |
| Google Meet | Bi-weekly Friday meeting (about 45 min, 4–6 pm ET): demo, retro, backlog | Attend live; notes in /docs/meetings |
| GitHub Project board + Issues | Task tracking, code review, decisions | PR review within 72 hours |
| Figma | Designs, user journeys, comments on screens | 24 hours |
| Email | Formal notices, TA and instructor contact | As needed |

Decisions made in chat or meetings are copied into the relevant GitHub issue, so there is one record. Conflicts follow our Team Contract: talk directly, then bring it to the team within 2 days, then a majority vote, then the TA or instructor.

### 8.3 GitHub Workflow

- **Repository:** [github.com/dhwani1210/CodeStreak](https://github.com/dhwani1210/CodeStreak) · **Default branch:** main (protected; changes merge only through pull requests).
- **Branching:** `feature/<issue#>-short-name` or `fix/<issue#>-short-name`; small PRs (under 200 lines); request review from a teammate; branches deleted after merging.
- **Issues & milestones:** every PR links an issue. Labels: feature, bug, docs, epic-1 to epic-4. Milestones: Design proposal, Build 1, Build 2, Final. Releases: v0.1 (setup), v0.2 (design proposal), v1.0 (Build 1), v1.1 (Build 2), v2.0 (final).
- **WIP limits:** at most 1 card In progress per person and 3 In review.

#### PR checklist and Definition of Done

- [ ] Linked issue's acceptance criteria pass
- [ ] Lint passes; tests added where logic changed (streaks, XP)
- [ ] Screenshots attached for UI changes
- [ ] Reviewed and approved by one teammate within 72 hours
- [ ] Works on a 375 px phone screen and with a keyboard
- [ ] Any new Supabase table has a Row Level Security policy
- [ ] AI-assisted code is noted in the PR description

_Source: [repo version at this commit](https://github.com/dhwani1210/CodeStreak/tree/fd8486f59cf778fc4e88f425375778f7c8bbbc4c/Docs/design/proposal/team-workflow)_

## 9) Testing Plan

### 9.1 Usability Checks (3 participants)

In the first week of Build 1 (December 7–11, 2026), three students outside our team, coded P1–P3, will try the Figma user journeys. We explain the purpose and ask for consent first, keep no names, and store notes separately from the repository. Results go into Project Update 1, and each confusion point becomes a backlog card.

| # | Task script | Success criteria |
| --- | --- | --- |
| T1 | "Start today's challenge." | Reaches question 1 from Learn in under 10 seconds, without help |
| T2 | "Find the bug in this code and check your answer." | Taps a line and Check without prompting; can explain the bug after reading the feedback |
| T3 | "You got one wrong earlier. Fix it." | Finds Review mistakes and clears the mistake |
| T4 | "Join your friend's group with code M7YZ8J95 and tell me who still needs to practise." | Joins the group and names the members marked "Not yet" |
| T5 | "Remind one of them." | Finds and taps Nudge |

#### Observations template (one row per participant per task)

| Participant | Task | Completed? (Y/N) | Time (s) | Where they got stuck | Quote |
| --- | --- | --- | --- | --- | --- |
| P1 | T1 | | | | |

After the sessions we will also ask interview questions 4 and 5 from our Proposal, which test whether a shared streak motivates or stresses.

### 9.2 Functional Checks (Happy/Edge Paths)

| Case ID | Story | Steps | Expected |
| --- | --- | --- | --- |
| TC-1 | US-1 | Sign in as demo account A on a phone, then on a laptop | Same XP and streak on both |
| TC-2 | US-1 | Signed in as account B, request account A's attempts | No data returned (RLS) |
| TC-3 | US-2 | First sign-in, tap Skip – start at Level 1 | Learn opens at World 1, unit 1 |
| TC-4 | US-3 | Answer 2 questions, close the app, reopen the same day | Resumes at question 3 |
| TC-5 | US-3 | Turn off Wi-Fi and tap Check | "Your answer wasn't saved" with Retry; place kept |
| TC-6 | US-4 | Use only the keyboard to select line 5 and Check | Line selected and checked without a mouse |
| TC-7 | US-6 | Answer wrongly | "Not quite", correct line marked, explanation shown |
| TC-8 | US-7 | Finish 3/3 correct | +45 XP; streak goes up by 1 |
| TC-9 | US-7 | Finish today's lesson, then open it again | Answers read-only; no extra XP |
| TC-10 | US-7 | Finish on 2 days in a row, then skip a day | Streak goes 1 → 2, then restarts at 1 |
| TC-11 | US-9 | Clear 1 mistake in review on a day with no lesson | +5 XP; today counts for the streak |
| TC-12 | US-11 | Enter a wrong invite code | Error message; code stays in the field; no group joined |
| TC-13 | US-12 | Group of 4; 3 members finish | "Safe for today"; group streak +1 |
| TC-14 | US-12 | Group of 4; 2 members finish | Next group day: group streak 0; personal streaks unchanged |
| TC-15 | US-12 | Group of 2; 1 member finishes | Group streak resets to 0 |
| TC-16 | US-12 | Member joins mid-day | Not counted until the next group day |
| TC-17 | US-12 | Two members finish in different time zones near midnight | Group day follows the creator's time zone |
| TC-18 | US-13 | Nudge the same member twice in one day | Second tap not possible; button shows "Nudged" |

Streak and group-day logic (TC-10, TC-13 to TC-17) also get automated unit tests, because those rules are the easiest to get wrong.

_Source: [repo version at this commit](https://github.com/dhwani1210/CodeStreak/tree/fd8486f59cf778fc4e88f425375778f7c8bbbc4c/Docs/design/proposal/testing-plan)_

## 10) Accessibility & Inclusion

Our target is WCAG 2.2 AA on every MVP flow, checked once per build with Lighthouse, axe, one keyboard-only run and one screen-reader run.

- **Keyboard-only use:** the daily lesson, review, groups and leaderboard all work with Tab, arrow keys and Enter.
- **Screen readers:** every icon and emoji has a text name; code lines are read with their line number; the feedback result is announced when it appears.
- **Not colour alone:** right and wrong use icons, words and text badges ("Selected", "Correct line") as well as colour.
- **Readable code on phones:** code is at least 14 px and scrolls inside its own box instead of shrinking.
- **Forms and errors:** the group name and invite code fields have visible labels; every error says what to do next without losing the learner's place.
- **Plain, inclusive language (grade 8–10):** short sentences, no jargon in the interface, no blame ("Not quite" instead of "Wrong").
- **Motivating, not shaming:** streak freezes, the one-person allowance in groups and once-a-day nudges are there so a busy day doesn't feel like a failure.
- **Light and dark themes:** a theme toggle in the top bar; both themes must meet the same contrast targets.

_Source: [repo version at this commit](https://github.com/dhwani1210/CodeStreak/blob/fd8486f59cf778fc4e88f425375778f7c8bbbc4c/Docs/design/proposal/accessibility-inclusion.md)_

## 11) Risks & Mitigations

Our two biggest risks are keeping steady progress while working asynchronously over winter break, and wrong answer keys in AI-generated questions.

| Risk | Impact | Likelihood | Mitigation |
| --- | --- | --- | --- |
| Async work drifts without sprint deadlines | High | High | Weekly stand-ups, bi-weekly demo, cards stuck more than 3 days flagged and split or reassigned |
| Winter break slows Build 1 | Medium | High | Plan 6 working weeks, not 8; build Must stories first and move Should/Could to Build 2 |
| AI-generated answer key is wrong | High | Medium | Generate before launch; a teammate reviews every question; reviewed_by is required to publish |
| Team is new to Next.js and Supabase | High | Medium | Build one thin end-to-end slice (sign-in + one lesson) by December 18; pair on the first PRs |
| The design now has more features than 6 weeks allow | Medium | Medium | MoSCoW in [2.1](#21-user-stories-moscow-priority): only Must stories are committed for Build 1; leaderboard and freeze are Could |
| Streak bugs at midnight or across time zones | Medium | Medium | Server-side dates only; streak logic in one module with unit tests (TC-10, TC-13 to TC-17) |
| Group streak or nudges feel stressful | Medium | Medium | One-person allowance, once-a-day nudge limit; test with interview questions 4–5 in the usability check |
| Misconfigured RLS leaks another user's data | High | Low | RLS policy in the Definition of Done; two-account test on every new table (TC-2) |
| Free-tier limits on Supabase or Vercel | Low | Low | Small app, demo data only; monitor usage |

_Source: [repo version at this commit](https://github.com/dhwani1210/CodeStreak/blob/fd8486f59cf778fc4e88f425375778f7c8bbbc4c/Docs/design/proposal/risks-mitigations.md)_

## 12) Milestones & Project Plan

The build runs in four phases to five graded deadlines. Build 1 is the longest and starts the day after this proposal is due.

![Project timeline from November 2026 to April 2027: design phase, Build 1, winter break, Build 2 and wrap-up, with the five graded deadlines](https://github.com/dhwani1210/CodeStreak/raw/fd8486f59cf778fc4e88f425375778f7c8bbbc4c/Docs/design/proposal/milestones-plan/images/project-timeline.png)

*Figure 5. Project timeline · 4 phases, 5 graded deadlines*

### 12.1 Milestones

| Milestone | Date | Deliverable |
| --- | --- | --- |
| Design Proposal | December 4, 2026 | This document; release v0.2 |
| MVP Build (Project Update 1) | January 30, 2027 | All Must stories in the 4 epics working; usability results; release v1.0 |
| Project Update 2 | February 26, 2027 | Should stories (placement quiz, review mistakes, nudge), fixes, accessibility, performance and security testing; release v1.1 |
| Final Submission | April 4, 2027 | Completed project, documentation, presentation, team member ratings; release v2.0 |
| Demo (Presentations) | April 5 and 7, 2027 | Live demo and presentation |

### 12.2 Design-Phase Tasks

| Task | Owner | Due |
| --- | --- | --- |
| Finalize personas and team interview notes | Dhwani | Nov 20, 2026 |
| Design the user journeys in Figma | Nicole | Nov 24, 2026 |
| Finalize the data model and API routes | Nicole, Yve | Nov 24, 2026 |
| Settle the group streak rule | All | Nov 27, 2026 |
| Create Build 1 tickets with acceptance criteria | Dhwani | Dec 1, 2026 |
| Review this document against the rubric | Cedric, all | Dec 3, 2026 |
| Submit the design proposal | Nicole | Dec 4, 2026 |

### 12.3 Build 1 Plan (December 5, 2026 – January 30, 2027)

We build a thin end-to-end slice first, then widen it epic by epic. Winter break leaves about 6 working weeks.

| Week | Dates | Tasks | Owners | Done when |
| --- | --- | --- | --- | --- |
| 1 | Dec 5–11 | Supabase schema and RLS; seed demo accounts; app shell with top bar and tab bar; usability check on Figma journeys; tickets on the board | Yve, Nicole, Cedric, Dhwani | Schema merged with RLS tests; usability notes in /docs |
| 2 | Dec 12–18 | Demo sign-in and one lesson end-to-end with saved answers; World 1 questions drafted with AI and reviewed | Yve, Nicole, Dhwani, Cedric | **Vertical slice demo** at the bi-weekly meeting |
| — | Dec 19 – Jan 3 | Winter break: no planned work | — | — |
| 3 | Jan 4–10 | Predict-output and spot-the-bug questions; feedback sheets; answer route with Attempts and Mistakes | Nicole, Yve | US-3 to US-6 acceptance criteria pass |
| 4 | Jan 11–17 | XP, personal streak, lesson complete, learning map; streak unit tests | Yve, Nicole, Cedric | US-7 passes; TC-8 to TC-10 green |
| 5 | Jan 18–24 | Create/join group, group page, group streak; functional tests | Dhwani, Yve, Cedric | US-11 and US-12 pass; TC-12 to TC-17 green |
| 6 | Jan 25–30 | Skip-placement path, bug fixes, accessibility pass, update notes | All | Release v1.0 on Jan 30 |

_Source: [repo version at this commit](https://github.com/dhwani1210/CodeStreak/tree/fd8486f59cf778fc4e88f425375778f7c8bbbc4c/Docs/design/proposal/milestones-plan)_

## 13) Submission Checklist

- [ ] Figma links: design file and prototype ([3.1](#31-figma-links))
- [ ] Screenshots of key screens: three user-journey figures ([3.3](#33-user-journeys))
- [ ] User stories, business rules and acceptance criteria ([2.1](#21-user-stories-moscow-priority)–[2.2](#22-acceptance-criteria-givenwhenthen))
- [ ] Screen inventory and flows ([3.2](#32-screen-inventory)–[3.3](#33-user-journeys))
- [ ] Style guide and interaction states ([5.2](#52-style-guide), [6.1](#61-states--behaviours))
- [ ] GitHub repo URL, workflow and Definition of Done ([8.3](#83-github-workflow))
- [ ] Usability and functional check plan ([9](#91-usability-checks-3-participants))
- [ ] Accessibility notes ([3.4](#34-accessibility-in-design), [10](#10-accessibility--inclusion))
- [ ] Risks and timeline ([11](#11-risks--mitigations), [12](#12-milestones--project-plan))

_Source: [repo version at this commit](https://github.com/dhwani1210/CodeStreak/blob/fd8486f59cf778fc4e88f425375778f7c8bbbc4c/Docs/design/proposal/submission-checklist.md)_

## Appendix A) Glossary

| Term | Meaning |
| --- | --- |
| MVP | Minimum viable product: the smallest version that shows the core idea works |
| MoSCoW | Must, Should, Could, Won't: a way to rank features by priority |
| Proto-persona | A fictional user based on the team's assumptions, not research |
| HMW | "How might we…": a way of phrasing a problem as an open question |
| Kanban | A board of cards that move from Backlog to Done, with limits on work in progress |
| PR | Pull request: a proposed code change that a teammate reviews before merging |
| RLS | Row Level Security: a Supabase rule that lets users see only the data they're allowed to |
| WCAG | Web Content Accessibility Guidelines: the standard rules for accessible websites |
| XP | Experience points earned for correct answers and cleared mistakes |
| Streak | The number of days in a row a learner, or a whole group, finished a lesson or review |
| Streak freeze | Covers one missed day so a personal streak isn't lost |
| Nudge | A once-a-day reminder one group member can send another |

_Source: [repo version at this commit](https://github.com/dhwani1210/CodeStreak/blob/fd8486f59cf778fc4e88f425375778f7c8bbbc4c/Docs/design/proposal/appendix/glossary.md)_

## Appendix B) AI-Assistance Disclosure

| Date | Tool | Used for | Where | Reviewed by |
| --- | --- | --- | --- | --- |
| 2026-12-03 | Claude | Revised the draft into this final version: aligned it with the Figma user journeys, wrote new stories, business rules, acceptance criteria and the Build 1 plan | All sections | Dhwani Patel |
| 2026-11-13 | Claude | Drafted the first version of this document from our Project Proposal, Lab 3, Lab 4 and the course template | All sections | Nicole Gililov |

Every AI-assisted change goes through a teammate's review, and the team is responsible for all submitted work. This log is mirrored in /docs/ai_usage.md.

_Source: [repo version at this commit](https://github.com/dhwani1210/CodeStreak/blob/fd8486f59cf778fc4e88f425375778f7c8bbbc4c/Docs/design/proposal/appendix/ai-disclosure.md)_

## Appendix C) References

- A+ Monsters, DIGT1161 Project Proposal (November 2026), Lab 3 Requirements Packet (October 2026) and Lab 4 (November 2026).
- A+ Monsters, [CodeStreak – User Journeys](https://www.figma.com/design/sBFooN4tBqwzAhTBtXd2Vx/CodeStreak-%E2%80%94-User-Journeys--Light-?node-id=0-1), Figma (2026).
- W3C, [WCAG 2.2 Understanding: Target Size (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum).
- Google, [Web Vitals](https://web.dev/articles/vitals).
- Supabase, [Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security).

_Source: [repo version at this commit](https://github.com/dhwani1210/CodeStreak/blob/fd8486f59cf778fc4e88f425375778f7c8bbbc4c/Docs/design/proposal/appendix/references.md)_

## Appendix D) Course Alignment & Ethics

| Course theme | How this project shows it |
| --- | --- |
| Software teamwork | Kanban board with WIP limits, rotating board keeper, shared ownership of epics ([Section 8](#8-github-workflow-course-conventions--team-roles)) |
| Communication | Weekly written stand-ups, bi-weekly demos and retros, one decision record per GitHub issue |
| Development process | User stories → acceptance criteria → Definition of Done → PR review → tagged releases |
| Code review | The product teaches code review, and we practise it: every change needs a teammate's review |

Ethics and privacy: demo test accounts and AI-generated sample data only; no real names or emails; usability notes use participant codes and are kept out of the repository; secret keys stay out of GitHub.

_Source: [repo version at this commit](https://github.com/dhwani1210/CodeStreak/blob/fd8486f59cf778fc4e88f425375778f7c8bbbc4c/Docs/design/proposal/appendix/course-alignment-ethics.md)_
