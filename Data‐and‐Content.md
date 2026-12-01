> _Published from [`Docs/design/Data-content.md`](https://github.com/dhwani1210/CodeStreak/blob/main/Docs/design/Data-content.md) after PR review. Back to [Design](Design) · [Home](Home)._

# Data & Content

## Context
This section covers what data CodeStreak saves and where the challenge content comes from. App data (accounts, sessions, streaks, groups) lives in the backend (Supabase is the proposed option from Meeting 01; not final yet). Challenge content lives as files in this repo so the team can review it through pull requests (F-32). Each item links to the user stories (US-1 to US-8) and the feature list (F-xx).

## Content

### App data (saved in the backend; Supabase proposed)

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

### Challenge content (files in the repo)
- **Where:** one JSON or Markdown file per challenge, added and reviewed through PRs (F-32).
- **Template fields:** id, language, level, type, code, correct_answer, choices (if any), hint, explanation (F-33).
- **Challenge types:** Spot the bug (F-07), Predict the output (F-08), AI code check (F-09), Cleaner version (F-10).
- **Language:** Python first (F-02); JavaScript later (F-35).
- **Starter content:** about 40 reviewed Python challenges by v0.3 (F-34).
- **Quality:** every challenge has a 1–2 sentence plain-language explanation (F-12) and is reviewed by at least one teammate before merging.

### Rules the data has to follow
- **Points:** 10 per correct answer, 5 if a hint was used (F-24).
- **Personal streak:** +1 for each day with a completed session; resets after a missed day (F-18). Days use the user's local date.
- **Group streak:** +1 when enough members play in a day, e.g. 3 of 4 (F-22).

### Privacy
- Collect only what we need: name, email and progress.
- Passwords are handled by the sign-in provider, never stored by us.
- Group members see points and streaks, not each other's answers.
- Users can delete their account and all saved data (F-31).
- Development and testing use fictional test accounts only (US-1).

## Decisions (if any)
- Store challenge content as files in the repo, not in the database, so it can be reviewed through PRs. Team, proposal (Sept 2026).

## Next Steps
- [ ] Confirm the backend (Supabase proposed in Meeting 01) (Team, Dec 7, 2026)
- [ ] Agree on challenges per session: US-3 says 3, F-06 says 5 (Team, Dec 7, 2026)
- [ ] Agree on the group streak rule: US-8 says all members, F-22 says 3 of 4 (Team, Dec 7, 2026)
- [ ] Write the challenge template file (F-33) (Dhwani, Dec 7, 2026)
- [ ] Create the backend tables from the list above (Dev Lead, Dec 14, 2026)
