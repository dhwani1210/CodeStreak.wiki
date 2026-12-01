> _Published from [`Docs/design/risks-constraints.md`](https://github.com/dhwani1210/CodeStreak/blob/main/Docs/design/risks-constraints.md) after PR review. Back to [Design](Design) · [Home](Home)._

# Risks & Constraints

## Context
This section lists the limits we are working within and the main things that could go wrong, with how we plan to handle each one. Our two biggest risks are keeping steady progress while working asynchronously, since all four of us balance this project with full-time jobs at different companies, and wrong answer keys in AI-generated challenges.

## Content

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

## Decisions (if any)
- Kanban with a bi-weekly review and retro instead of fixed sprints, because we all balance this project with full-time jobs - team, Nov 2026
- Every PR needs one teammate's approval within 72 hours - team, Nov 2026

## Next Steps 
- [ ] Add these risks to the GitHub Project board as a tracked card (Nicole, Dec 4)
- [ ] Review risks at each bi-weekly retro and update likelihood (Nicole, ongoing)
