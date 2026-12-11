# Lone Star Realty — Austin, TX (Fiverr portfolio sample)

A US real-estate listing website built as a portfolio sample for the
Fiverr web-development gigs. Fictional agency, real-looking Austin listings.

## What it is

- **React 19 + Vite + Tailwind CSS v4** (single-page app, no backend)
- 12 Austin listings (houses, condos, townhomes) — Downtown, Zilker,
  Westlake Hills, Tarrytown, Round Rock, Cedar Park, Mueller, South Congress,
  Hyde Park, Lakeway, Barton Hills, Pflugerville
- USD prices ($449,000–$1,850,000), beds/baths/sq ft, lot size, year built,
  HOA, days on market, open-house dates, price drops
- 31 real photos (exteriors + living rooms, kitchens, bedrooms, bathrooms),
  all viewed before use; no people in any photo

## Features

- Hero search (text + type + max price) with neighborhood quick chips
- Filters: neighborhood, type, price range, beds, baths + sort
  (featured / newest / price / largest) + saved-only view
- Listing cards with New / Price drop / Open house badges, $/sq ft,
  agent, days on market
- **Property detail modal**: photo gallery with keyboard navigation
  (← → / Esc), facts grid, description, features, schools with ratings,
  Walk Score, per-home mortgage calculator, agent card, tour-request form
  (saved to localStorage), share (copies listing summary), similar homes
- **Favorites** saved in localStorage, with header + mobile-bar counters
- **Mortgage calculator** (standalone section + inside every detail view):
  down payment, rate, term sliders; P&I + tax (1.8%) + insurance + HOA
- **Home-value estimator** ("What's your home worth?") with neighborhood
  $/sq ft, beds/baths/condition adjustments and a value range
- Neighborhood explorer (6 cards — tap to filter listings)
- Agent cards (3 agents, call + email), client testimonials, stats strip
- Responsive: mobile filter drawer, sticky mobile call/saved bar,
  hamburger nav; desktop 3-column grid

## Competitor patterns applied

Researched Zillow, Redfin, Realtor.com, Compass and Rightmove first
(see `competitor_research_realestate_restaurant.md` in the portfolio root):
Zillow's big price + $/sq ft + open-house badges, Redfin's days-on-market
and price-drop honesty, Compass's neighborhood guides and agent-first
presentation, Rightmove's schools/Walk Score data. No live map (no API
key) — replaced with a stylized neighborhood explorer.

## Honest notes

- All listings, agents, phone numbers ((512) 555-01xx) and the email domain
  are **fictional placeholders** for this demo — clearly labelled in the
  footer and contact card.
- Tour requests and favorites live only in the browser's localStorage;
  there is no backend, so no email is actually sent.
- Photos are stock imagery (Unsplash + web search results) used as sample
  photography; interiors repeat across 2–3 listings (17 interior photos
  across 12 homes). Unused alternates stay in `photos/raw/`.
- Mortgage and home-value figures are estimates, labelled as such.

## Run it

```bash
npm install
npm run dev        # local preview
npm run build      # production build -> dist/
npm run preview    # serve the production build
```

## Deploy

Drag the `dist/` folder (or the `real-estate-us-dist.zip` next to this
project) onto Netlify Drop, or connect the repo to Netlify/Vercel.
No environment variables or API keys needed.

## V3 (staging variant, 2026-12-11)

Built from a copy of the v2 staging source (v2 untouched). Alternate picks vs v2:
- Testimonials **R1** (dark navy panel) instead of R3
- Listings **L6** (transparent cutouts on navy) instead of L2 — the 3 featured
  cutouts (Barton Hills / SoCo / Round Rock) float on navy with a gold glow
  above the full filterable grid; the stage shows only on the unfiltered view
- Neighborhoods **N2** (ivory, gold name bars) instead of N3
- Already-final picks ported: hero **LS6** desktop + **LS1** mobile, stats **S6**,
  agents **A2**, footer **F3** desktop + **F1** mobile, calculator **C5** (donut),
  logo **LG3** (Texas outline + star: header, footer, favicon)
- Hero-load fix: hero image preloaded (`link rel=preload as=image`) +
  `fetchpriority=high`; hero.jpg moved to `public/` so the preload URL matches

Honest flag — L6 cutouts: `clean-cutouts.py` was run on the v3 copies
(`src/assets/cutouts/`); it could NOT remove the dark foliage blobs — each
cutout is a single connected component, so the blobs are attached to the house
silhouette. Worst on SoCo (ragged dark foliage along the top edge + floating
walkway) and Round Rock (dark tree mass top-right + notch at the base). The
navy stage mutes them, but they are still visible on close inspection.
No rembg available locally to re-cut them; a manual re-cut is the only fix.

Not ported (out of scope for this task): estimator H2 desktop + H4 mobile
(also already-final per recommended_picks.md) — the v2 estimator is unchanged.
