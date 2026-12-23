# Handoff: Jankari Jackpot — Android student app

Wireframe: https://claude.ai/artifact/5KLhS1NVRhmLrLHKKShuUz  (LO-FI v1, 2026-12-19)
Source: BLIZAD_Proposal_AI_Lecture_Quiz_App_v3.pdf

## Subject
Android app (React Native / Expo). Adults 18+ preparing for Indian government
job exams. Hindi and English, both first-class. Budget phones, small data packs.
One job: show up every day, and be there at 8 pm.

## Tasks, in priority order
1. Play the 8 pm quiz — 10 questions, 6 seconds each, everyone at once
2. Watch today's lecture — 15 to 20 min, published 7 am
3. Collect prizes, and go Pro

## The brand problem hi-fi has to solve
"Jankari Jackpot" is two worlds in one name. Jankari (जानकारी) is knowledge —
serious, respectable, what a government-exam aspirant is spending a year on.
Jackpot is luck, thrill, money.

The product is a study app that becomes a game show for fifteen minutes a night.
The design must hold both. Failure in either direction is fatal:
- Too jackpot → reads as a rummy/betting app. Play Store scrutiny under the
  Online Gaming Act 2025, and serious aspirants will not trust it with their prep.
- Too jankari → a sarkari PDF reader. Nobody opens it at 8 pm.

## Structure decided — hi-fi must preserve it
- Five bottom tabs: Home · Practice · Ranks · Prizes · Profile
- Quiz is NOT a tab. Full takeover, 7:50–8:15 pm only.
- Home has four time states; its primary action changes through the day
- Question screen: no back, no confirm, no tabs. Tap locks and advances.
  Timer is a depleting bar, never a digit.
- Options bottom-aligned, sized for the longest realistic option
- Report sits on every wrong answer, not only in Profile
- Prizes: four states (needs details / checking / paid / paid-with-destination)
- Pro sells learning. The quiz and its prizes stay free.

## Hi-fi decides
Type, colour, spacing scale, iconography, motion, component treatment, elevation.
Everything the wireframe drew as a grey box was a placeholder for position and
weight, never a proposal that the thing should be grey.

## Constraints
- Devanagari and Latin both first-class. Devanagari runs taller at the same
  point size — no fixed-height box may clip it. Highest risk: the 6-second
  question screen with a three-line question in Hindi.
- Budget phones. Low-end GPUs, small data. Motion must be cheap.
- Must read in bright daylight (7 am) and in a dark room (8 pm).
- The in-app Pro screen cannot offer the ₹1 first day (Google Play forbids a
  paid 1-day trial). App and website carry different offers.
- Nothing may read as gambling: no slot machines, no coins, no casino gold,
  no spinning wheels, no dice.

## Placeholders — nobody owns real values yet
Prize amounts and tiers, student names, exam names, topic titles, Pro pricing,
referral reward size and caps, player counts, ranks. All stay bracketed.

## Not drawn, still owed
Admin panel, website, Sunday quiz screens, Hindi layout pass, tablet/320px.
