# Chart — Jankari Jackpot

## Product
AI lecture + daily 8 pm prize quiz for Indian government-exam aspirants, 18+.
Hindi and English, both first-class. Budget phones, small data packs.
Phase 1: 20,000 daily students. Source: BLIZAD proposal v3, 6 Dec 2026.

## Platforms & stack
Android first (React Native / Expo). Website + admin: React on Cloudflare Pages.
iOS optional in Phase 2.

## Top tasks
1. Play the 8 pm quiz  2. Watch today's lecture  3. Collect prizes / go Pro

## Brand
Style: material-you (Android), set 2026-12-19
Seed: #E8820C marigold — CHOSEN, NOT INHERITED. No prior brand colour existed.
Custom tertiary: ink blue #38548F light / #AEC6FF dark.
Display + headline face: Anek Devanagari (proposed, needs sign-off — adds a font).
Title/body/label: platform face (Roboto + Noto Sans Devanagari).
Signature: the depleting bar - every passage of time in the product uses it.
Premium pass 2026-12-23: three materials (card / card.key / card.in), one warm
light from above expressed as top-edge highlights, a display tier for money and
scores, and no tinted icon squares. Dark-on-saffron buttons are deliberate:
white on saffron fails AA.

## Accepted
- DARK, app-wide, 23 Dec 2026. Supersedes the earlier "light only" call. The
  brief was "absolutely premium, like a betting app"; the user chose dark over
  a light high-stakes alternative. Surfaces are the brand's own ink #141B33
  taken to near-black, so the dark belongs to the chakra, not to generic
  dark-mode grey.
- Flag green #138808 is unreadable on near-black. Success is lifted to #2FCB5C,
  text #5CE086. Same family, carries on dark. Chakra navy #0A2A66 likewise
  becomes azure #93B2FF for text and icons.
- `gradient-text` on prize amounts (detector flags it). Deliberate: gold is
  saffron pulled to its light and dark ends, so the jackpot reads as metal
  without importing a hue the flag does not have. Scoped to money only.
- `status-dot` + `decorative-pulse` on the waiting counter (detector flags
  both). The dot sits on a number that genuinely increments, so it marks live
  data rather than decorating a label. If the counter ever goes static, the
  dot goes with it.
- `#i-bolt` dropped from the 8 pm button. A bolt promises instant; the quiz is
  scheduled. Symbol remains in the sprite, unused.

- The quiz takeover is always dark, overriding the user's theme. Deliberate.
- Dynamic colour (Android 12+ wallpaper) is OFF — it would dissolve the brand
  on the one screen that must feel like an event. Revisit on request.
- Pro is sold in-app via Play Billing and CANNOT offer the ₹1 first day
  (Google forbids a paid 1-day trial). App and website carry different offers.

## Not done
- Tones are hand-approximated; regenerate from the seed with Material Theme
  Builder before writing Compose.
- No device, emulator or profiling. Ripples, predictive back, font scale 2.0,
  dynamic colour and Devanagari line-breaking all unchecked.
- 8 of 32 frames styled. Remaining: onboarding, practice, refer, profile,
  compliance screens, and all 11 states.
- Admin panel and website: no wireframes, no hi-fi.

## Wireframes
Lo-fi:  https://claude.ai/artifact/5KLhS1NVRhmLrLHKKShuUz
Hi-fi:  https://claude.ai/artifact/6S2o7McxpokYoSAFVgVe7f
Brief:  .wireframes/brief.md · Handoff: .wireframes/handoff.md
