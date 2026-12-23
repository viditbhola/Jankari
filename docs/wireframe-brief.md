# Wireframe brief — BLIZAD AI Lecture + Daily Quiz

Source: BLIZAD_Proposal_AI_Lecture_Quiz_App_v3.pdf (6 December 2026, 20 pages)
Wireframe: https://claude.ai/artifact/5KLhS1NVRhmLrLHKKShuUz
Fidelity: LO-FI · v1 · 2026-12-19

## Subject
Android student app (React Native / Expo). Adults 18+ preparing for Indian
government job exams, Hindi and English, budget phones and small data packs.
20,000 daily students in Phase 1, 1 lakh in Phase 2.

## Tasks, in priority order
1. Play the 8 pm quiz — 10 questions, 6 seconds each, everyone at once
2. Watch today's lecture — 15 to 20 min, published 7 am
3. Collect prizes, and go Pro

## Navigation
Five bottom tabs: Home · Practice · Ranks · Prizes · Profile.
The quiz is NOT a tab — full takeover from Home, 7:50 to 8:15 pm only.

## Screens drawn (21 frames + 11 states)
1-3    Sign in, Enter code, Set up
4-7    Home × 4 time states (daytime, get ready, live, after results)
8-10   Waiting room, Question, Submitting
11-12  Results, Leaderboard
13-14  Lecture player, Practice
15-17  Pro plans, My prizes, Payout details
18-21  Refer and earn, Profile, Report a problem, Delete my account
22-32  States: loading, pack failed, scoring, missed, results failed,
       prizes empty, practice empty, question cancelled, another device,
       offline, already played

## Decisions the wireframe had to make — need sign-off
1. Prizes gets its own tab (five tabs total)
2. Streaks count lectures, not quizzes
3. A failed 7:50 pm pack download is non-blocking
4. In-app Pro cannot show the ₹1 first day (Google Play forbids a paid
   1-day trial) — app and website carry different offers
5. The question screen shows a running score

## Open questions
- Exam list from admin panel or hard-coded in Phase 1?
- Email OTP or phone OTP (Section 10, still a commercial decision)
- Free practice questions per day — drawn as [5], proposal says "a few"
- Referral reward size and monthly cap — not set in the proposal
- Name-mismatch error screen for payouts — not yet drawn
- Grace period on account deletion?
- Can a student leave the waiting room and keep their slot?

## Not covered
- One breakpoint (375). Tablet and 320px undrawn.
- Admin panel and website — both Phase 1, both need their own wireframes
- Sunday quiz has no screens of its own
- Hindi layout not drawn — Devanagari runs taller, recheck every fixed box
- Phase 2 features out of scope
- Not usability tested — nobody has tried answering in 6 seconds on this layout

## Next
`/vidit-wireframe-architect promote` once the structure is agreed.
