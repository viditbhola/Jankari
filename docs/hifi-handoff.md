# Visit — Jankari Jackpot, all 16 screens

**Command:** `treat` · **Date:** 2026-12-23 · **Case:** heavy
**Brief:** "the whole app should read as premium"

## Score

| | Before | After |
|---|---|---|
| Friction | 7 | 7 |
| Truth | 9 | 9 |
| Looks like itself | 4 | 7 |
| Craft | 4 | 7 |

Friction and truth were already fine. Nothing was blocking a task, no number
was invented, the states existed. The gap was entirely in the last two rows,
which is unusual and worth saying plainly: this was a looks problem, not a
product problem.

## Diagnosis

1. **One material for everything.** White card, 1px `#E8E3D9`, 20px radius,
   `--sh1` — on the sign-in panel, the prize list, the leaderboard, the payout
   form, the lecture controls. You could not tell what mattered by looking.
2. **The primary button was loud on every screen,** so it stopped meaning "this
   is the action", and its `170deg` two-stop gradient read cheap.
3. **No type range.** Almost everything 13–17px at 500/600. The numbers that
   *are* the product — the prize, the rank, the score — were set like labels.
4. **An icon in a tinted square on every row.** The house style of every
   generated app, and in the skill's own short list of tells.
5. **No light source.** Flat uniform shadows, flat avatar discs, flat play
   button. Nothing was lit from anywhere.
6. **Four tracked-capital eyebrows on the home screen alone.**

## Treated

**Tokens and shared components** (lifts all 16 screens at once):

- Elevation rebuilt as ambient + direct per level; added `--sh-in` for recessed
  surfaces and `--lift` for the top-edge highlight that makes the light real.
- Three materials instead of one: `.card` (rest), `.card.key` (the one surface
  that matters on a screen — gradient hairline via mask-composite, no extra
  element, no dependency), `.card.in` (recessed; inputs and fine print).
- Display tier `.disp` / `.disp.sm` / `.rupee` for money and scores.
- Primary button: top-lit three-stop fill, real pressed state. Kept
  `--saf-ink` dark-on-saffron; white on saffron fails AA and is also what
  every other app does.
- Tinted icon squares removed from rows; icon alone, quieter, more room.
- The signature depleting bar now sits in a channel (inset) with a lit fill.
- Avatars, chips and nav given a consistent top highlight.
- `.me` (your own leaderboard row) promoted to the key material — in a prize
  app your own rank is the screen.

**Screens:** home countdown, Pro monthly and the results win card became key
surfaces; prize amounts promoted to the brand face; sign-in's three equal
buttons became primary / secondary / quiet; lecture speed control stopped
pretending to be a transport button; Pro badges made legible.

## Verified

- Contrast: 11 pairs computed, **all pass AA**, including every new colour.
- Wiring: **87/87 links, 50/50 ids** kept (`record.js --check`, exit 0).
- Walked all 16 screens at 375px; home and prizes also at 320px. No clipping.
- Detector rerun: 8 hits. Two new `glow-shadow` hits verified as **inset**
  pressed-states, not glows — the rule cannot tell inset from outset. The
  `nested-cards` hit is quiz options inside a question card. Both false
  positives in context.

## Regressions I caused and fixed

- A warm top-light glow at `.15` hazed the top of every screen and sat on top
  of the dark lecture art. Cut to `.08`, shrunk, and disabled on the lecture
  screen. Light should be felt on surfaces, not seen as fog.

## Not checked

- **Not profiled.** No frame timing, no device, no emulator. The mask-composite
  gradient hairlines and the inset shadows are cheap, but that is reasoning,
  not measurement.
- **Font scale.** Type is in `px`, so the OS font-size setting does not move it.
  On Android proper this would be `sp`. Raising the root font size changes
  almost nothing — a real limitation of the prototype, not a styling choice.
- Dark mode: the app is light-only by the user's decision. Not applicable.
- The quiz takeover is deliberately dark per the chart and was left alone.

## The outside read, and what I did with it

A sub-agent saw only the after screenshots and the product's one-line
description. Three of its findings were wrong because it could not see the
code — it called the icons "untouched Lucide" (they are hand-written symbols
in the file), said the type was "Inter/system with no Devanagari treatment"
(it is Anek Devanagari and Mukta), and called the screen-switcher strip a
debug nav that would be "fatal if it ships" (it is the mockup's own navigation
and does not exist in the app).

Four landed, and I fixed all four:

1. **"The app shouts about starting a quiz and whispers about paying you."**
   The win screen's "Add UPI ID" was a ghost button while "Start quiz" was
   solid saffron. In a product whose whole proposition is money, the payout
   action was the quietest thing on the screen. Now primary.
2. **An unlabelled "12" beside a flame sat next to real rupee amounts** and
   read as a second currency. Any ambiguity between points and money is
   corrosive here. Now "12-day streak".
3. **The leaderboard data looked synthetic** — times climbing in almost a
   straight line (21.4, 23.8, 25.1, 30.2, 31.7, 33.0, 34.6) and seven players
   from seven different states, one each, like a checklist. Lumpier now, with
   repeated states.
4. **A lightning bolt on the 8 pm button.** A bolt promises instant; this quiz
   is scheduled. Button is now "Join the 8 pm quiz".

It also still perceived "one radius, one shadow, one card" after my material
pass, which was fair — so ordinary cards were flattened further to give the
key surface somewhere to rise from.

**Dropped on purpose:** `record.js --check` reports the `#i-bolt` reference
gone. That is finding 4. The symbol stays in the sprite, unused.

**Raised and not done** (they need the user, or they invent product facts):
- A wallet or balance entry in the navigation. Changes the nav structure.
- Winner counts and a payout cut-off line ("top 100 win") on the leaderboard
  and the prizes card. This is the single most important fact for someone
  deciding to play, and I do not have it. It should come from the proposal,
  not from me.
- Operator name, rules link, support contact, age and state eligibility.
  Real-money apps in India are judged on exactly these, and all are absent.
- Giving the 8 pm event its own darker visual register before the takeover.

---

# Second pass — dark, "premium like a betting app"

Asked for before starting, because it conflicted with the user's earlier
"light only" instruction and the two answers were very different work. They
chose dark over a light high-stakes alternative (Dream11 is light, so both
were real options).

**Flagged once, then built:** a betting-app skin on a free-to-play product
aimed at students can draw extra scrutiny under Google Play's real-money
gaming policy in India. Practical shipping risk, not an objection.

## The idea

The dark is not generic dark mode. The surfaces are the brand's own ink
`#141B33` taken down to near-black (`#080B14` → `#202842`), so the darkness
belongs to the chakra navy instead of being imported grey. Saffron and the
lifted green then read as emitted light against it.

Two colours had to move, and this is a real departure worth defending:
flag green `#138808` is unreadable on near-black, so success became `#2FCB5C`;
chakra navy `#0A2A66` disappears into navy surfaces, so it became azure
`#93B2FF` for text and icons. Both stay in their family. The saffron did not
need to move at all, which is lucky, because it is the one that matters.

## The betting register, three devices only

- **Gold on money.** Saffron pulled to its light and dark ends and clipped to
  text. No new hue; the flag does not have one.
- **A live counter that is actually live.** The waiting number increments every
  2.6s with a pulsing dot beside it, and honours `prefers-reduced-motion`.
  A pulsing dot on a static number would be a lie about liveness.
- **A docked action.** The 8 pm button is `position: sticky` at the bottom of
  the scroller on a blurred plate — the bet-slip pattern. It stays under the
  thumb while the page moves past it.

## Verified on dark

- **21 contrast pairs recomputed**, including every alpha-over-dark composite
  (chips, the "me" row, tinted cards). One failure found and fixed: the Pro
  badge was white on the light saffron text token at **1.76**. Now dark ink on
  saffron at **8.22**. All 21 pass.
- No light-mode hex left anywhere in the markup.
- Walked sign-in, onboarding, home, lecture, quiz, results, ranks, prizes,
  payout and profile on dark.
- Hardcoded `#0A2A66` avatars had sunk into the page; given real gradients.
  The score ring's track was a light-mode hairline; now `#242C44`.

## Not checked

- Still **not profiled**. The `backdrop-filter` on the dock is the one addition
  with a real cost on a budget phone, and I have not measured it. If frames
  drop on cheap hardware, drop the blur and keep the solid plate.
- Font scale, as before: type is in `px`.
- The quiz screen's large gap between question and answers is pre-existing and
  deliberate — options sit under the thumb. It reads emptier on dark. Worth
  revisiting with real content.

---

## Pass 3 — new mark, casino craft (23 Dec, later)

**Asked for:** a logo the user actually likes, and whatever casinos do that makes people stay — researched, then implemented.

### Research, and what I took from it

Two schools, and they disagree:

- **Bill Friedman's "gaming design"** — maze layout, low ceilings, no clocks, no windows, no sightline to an exit. Designed so you lose track of time.
- **Roger Thomas's "playground"** (Wynn, Bellagio) — high ceilings, daylight, plants, running water, and clocks *put back*. His argument: people stay longer somewhere they feel good, and they come back.

I built Thomas's school. Concretely that meant **pooled light** (a warm source above, surfaces that lift toward it, a vignette at the edges so the screen reads as a room rather than a flat sheet), **restraint with gold** (a hairline and a wordmark, not a gilded page), and **struck metal rather than plastic** — a six-stop gradient with a dark turn in it, which is what makes gold read as metal instead of yellow.

What I did **not** take, and why:

- **Losses disguised as wins** — a "win" screen for a payout smaller than the stake. Waterloo's work shows people misremember these as wins.
- **Near-miss effects** — "you were one answer off ₹5,000". Documented as the strongest driver of continued play in the slot literature.
- **Removed time cues.** The opposite: the clock, the 8 pm window and the closing time stay on screen. This is Thomas's restored clock.
- **Variable-ratio surprise rewards.** Prizes are a published table, not a surprise.

This is a free-to-play study app for students. The register is premium; the mechanics are not predatory.

### The mark

The chakra was wrong on a prize token — it put the national emblem on a thing you win money from. Replaced with `#i-token`: a casino-chip rim (8 notches, a milled inner ring) around a four-petal lotus. Saraswati, goddess of knowledge, sits on a lotus, so the mark says *knowledge* and *the pot* at once without borrowing the flag.

Checked at 27px in the app bar and at 94px on the waiting room. The first version read as a four-point star; petals widened until it reads as a lotus at both sizes.

### Changes

- `.gold` — six-stop struck-metal gradient on the wordmark and the money figures.
- `.card.key.gilt` — brass hairline, on exactly two surfaces: the Pro monthly card and the Add-UPI card. Both are money.
- `.screen::before` — room vignette.
- `.foot` / `.dock` — faded pinned bars replacing the hard opaque footer that was clipping content.
- Dead `#i-chakra` and `#i-bolt` symbols removed.

### Bugs found and fixed in this pass

1. **The dock did not dock.** I had called it a bet-slip pattern, but `position:sticky;bottom:0` does nothing when the element already sits in view. Rebuilt as a real pinned bar, a flex-none sibling of the scroller.
2. **Then the dock leaked onto every screen.** Moving it left `#v-home`'s closing tag above it, so the dock became a sibling of all 16 views and rendered at the top of each one. Caught on the screen sweep, not in code. Closing tag moved below the dock; 34 open / 34 close verified; all 16 views confirmed present.
3. **Gold's darkest stop failed contrast.** `#B8710F` on card = 4.59. Lifted to `#C8801A` = **5.57**.

### Verified

- All 16 screens swept at 375×812 on dark with the new mark. Dock appears on home only.
- 16 `.view` elements present after the dead-symbol removal; 0 dangling `#i-chakra` references.
- Contrast computed, not eyeballed. Gold stops 5.57 at worst.

### Not checked

- Performance. Not profiled. Static file, no framework, but that is a guess, not a measurement.
- Largest-text-size rendering was not re-run after this pass.
- Android device. Everything is browser emulation at 375×812.

### Detector, after

9 findings, all triaged:

- `gradient-text` (175), `accent-word` (353) — the gold wordmark. Mine, deliberate, recorded in the chart.
- `status-dot` + `decorative-pulse` (181) — the live waiting counter. Deliberate; **if the counter ever goes static, the dot goes with it.**
- `tracked-caps-label` ×2, `template-punctuation` ×2 — middle-dot meta is ordinary Indian app convention here.
- `nested-cards` (878) — practice options inside a question card. False positive.

### Wiring

`record.js --check` reported `#i-chakra` (4 of 4) and `#i-bolt` gone. **Both deliberate** — the chakra was the logo the user asked me to replace, and the bolt had no remaining use site. Baseline re-recorded.
