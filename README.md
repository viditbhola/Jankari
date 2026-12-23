# Jankari Jackpot

A clickable high-fidelity mockup of an AI lecture + daily 8 pm prize quiz app
for Indian government-exam aspirants. Android first, Hindi and English.

**Live:** https://jankari-jackpot.vercel.app

This is a design prototype, not the product. There is no backend, no auth and no
real data — every name, number, topic and prize on screen is illustrative.

## What's here

    index.html    the whole thing — 16 screens, one file
    vercel.json   static hosting config, sets noindex
    docs/         the design record this was built from

No build step, no dependencies, no server code. Fonts load from Google Fonts, so
it needs a network connection.

## Running it

Open `index.html` in a browser, or serve the folder:

    python -m http.server 8000

Then visit http://localhost:8000.

Open the deployed URL on an actual phone and the device frame disappears — the
app fills the screen and respects the safe-area insets. That is the intended way
to judge it.

## Screens

Sign in · Set up · Home · Lecture · Practice · Waiting room · Quiz · Submitting ·
Results · Ranks · Prizes · Payout · Pro · Profile · Refer · Missed it

The bottom bar works and the whole 8 pm sequence runs end to end. The six-second
question timer really depletes, and honours `prefers-reduced-motion`.

## Design notes

`docs/design-chart.md` records the platform, stack, top tasks and the brand
decisions, including the ones that were deliberate rather than default:

- The quiz takeover is always dark, overriding the user's theme.
- Android dynamic colour is off — it would dissolve the brand on the one screen
  that has to feel like an event.
- Pro is sold in-app through Play Billing and cannot carry the ₹1 first-day
  offer, because Google forbids a paid one-day trial. The app and the website
  therefore run different offers.

Palette is drawn from the tiranga — saffron, green and a deep navy standing in
for the chakra — in unequal hierarchy. The flag itself is never rendered and
there are no three equal bands. All text pairs clear WCAG AA; saffron is a light
colour and is never used as text on white, which is why `--saf-tx` is a deepened
`#B5540A`.

`docs/wireframe-brief.md` is the lo-fi stage this came from, and
`docs/hifi-handoff.md` is the brief that took it to high fidelity.

## Deploying

    npm i -g vercel
    vercel --prod

`vercel.json` sets `noindex`, so it will not turn up in search. Anyone with the
URL can still open it — Vercel's password protection is a paid feature.

Netlify Drop, Cloudflare Pages and GitHub Pages all work the same way; it's a
static file.
