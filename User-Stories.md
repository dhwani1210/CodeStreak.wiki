> _Published from [`Docs/design/user-stories.md`](https://github.com/dhwani1210/CodeStreak/blob/main/Docs/design/user-stories.md) after PR review. Back to [Design](Design) · [Home](Home)._

# User Stories

## Context
These user stories describe what CodeStreak needs to do from the learner's point of view: signing in with a demo account, placement, the daily code-review challenge, feedback and motivation, and study groups.

## Content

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

## Acceptance Criteria (Given/When/Then)
Each set of criteria traces to the user story with the same ID.

### US-1: Sign-in
1. **Given** I'm on the sign-in screen, **When** I pick a fictional test account, **Then** I land on Today with that account's saved progress.
2. **Given** I signed in on my phone, **When** I sign in on a laptop with the same account, **Then** I see the same points and streak.

### US-2: Placement quiz
1. **Given** it's my first sign-in, **When** I finish signing in, **Then** I'm sent to a short placement quiz before Today.
2. **Given** I finish the placement quiz, **When** I reach Today, **Then** my starting unit matches my result.

### US-3: Daily challenge
1. **Given** I haven't done today's challenge, **When** I open the app, **Then** I see "Today's challenge" with 3 questions and "about 5 min".
2. **Given** I close the app after question 2, **When** I reopen it the same day, **Then** I resume at question 3.

### US-4: Spot the bug
1. **Given** a Spot-the-bug question, **When** I tap a line, **Then** it highlights and Check becomes enabled.
2. **Given** I'm using a keyboard, **When** I Tab into the code, **Then** I can move between lines with the arrow keys and select with Enter.

### US-5: Answer feedback
1. **Given** I'm on a question, **When** I tap Check, **Then** I see correct or incorrect (icon + text) and a 1–2 sentence explanation.
2. **Given** I lose connection, **When** I tap Check, **Then** I see "Not saved – Retry" and keep my place.

### US-6: Points & personal streak
1. **Given** I answer all 3 questions, **When** the summary loads, **Then** I see my score, points earned and streak (up by 1 if I finished yesterday, back to 1 if I missed it).
2. **Given** I already finished today, **When** I open the challenge again, **Then** I can review my answers but earn no extra points or streak.

### US-7: Study groups
1. **Given** I'm not in a group, **When** I tap Create group and enter a name, **Then** I see an invite code I can copy and share.
2. **Given** I enter an invalid invite code, **When** I tap Join, **Then** I see "That code doesn't match a group" and can try again.

### US-8: Group streak
1. **Given** all members finish within the same group day, **When** the last one finishes, **Then** the group streak goes up by 1.
2. **Given** a member missed yesterday, **When** the new group day starts, **Then** the group streak resets to 0 and personal streaks are unaffected.

## Decisions (if any)
- **Open — group streak rule:** Lab 3 said the group streak grows when 75% of members finish; our Project Proposal says all eligible members. This draft uses the Proposal's rule (see US-8). Confirm by team vote before design freeze. — owner, date

## Next Steps
- [ ] Vote on the group streak rule (75% vs. all eligible members) and update US-8 if it changes (owner, before design freeze)
- [ ] Add a MoSCoW priority (M/S/C/W) to each user story, as required by the design proposal template (owner, due date)
