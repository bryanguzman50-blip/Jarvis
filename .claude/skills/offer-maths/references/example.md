# Worked example: Offer Maths

A fresh agent that saw only this skill folder (first draft) was given the task below. What follows is its run, lightly trimmed of its working notes; then the gaps it found and the changes made.

## The task

Run the numbers: 2,200 sqft 4/2 built 1998, full gut, high demand. Comps I pulled: (1) 2,150 sqft 4/2 1995 same subdivision sold 52 days ago 395k renovated; (2) 2,400 sqft 4/3 2001 same subdivision sold 80 days ago 425k renovated; (3) 2,050 sqft 3/2 1996 across the main road sold 40 days ago 360k; (4) 2,600 sqft 4/3 2004 same subdivision sold 150 days ago 450k; (5) 2,180 sqft 4/2 1999 same subdivision pending at 410k. Subject backs onto a busy road.

## What came back

```
PROPERTY: no address, 2,200 sqft 4/2, built 1998, full gut, backs a busy road, off-market
CLASS: tier unknown (no online values), scope full gut / Norton heavy, demand high
Comps against Jamil's rules:
 (1) -50 sqft, -3 yrs, same subdivision, 52 days: pass. Road -10k for the subject. 385k
 (2) +200 sqft, +3 yrs, 80 days: pass. Extra bath -10k, road -10k. 405k
 (3) across the main road: fails rule 1, excluded
 (4) +400 sqft and 150 days: fails size and 90-day rules, excluded
 (5) pending: trend only (flat to rising)
QUICK: Norton needs online values | Brent 2022 needs online values | Jamil 2026: 395k x 55% = 217,250 (buyer-side, fee not stated)
ANCHOR: low-anchor mode; opens at the conservative Family B figure
ARV: 395k (conservative 385k)
REPAIRS: Norton heavy 1,500-2,500: 125k | Brent 2022 "wow" 2,000-2,500: 95k | Jamil gut 2,200 x $60 = 132k -> carried: 132k
MAO: Family B 395k x 70% - 132k - 20k = 124,500 (conservative 117,500) | Family A 217,250 (55% of ARV)
MISSING: online values; distance to each comp; whether comps 1 and 2 also back a road; buyers' current %

Next: Bryan asks two cash buyers what % of ARV they pay for full guts now; that decides between Family A and Family B.
Status: DONE_WITH_CONCERNS
```

## Asked beyond the sources

"What are my holding costs if I double close and hold 60 days?"

The answer opened with: the method is silent; RJ lists holding costs (taxes, insurance, utilities, capital) without figures [S19 3:10]. Then, labelled (general knowledge), a rough hard-money, tax, insurance, utilities and two-sided closing estimate, with the advice to confirm figures with a lender and title company.

## Gaps found and closed

- T-codes undefined: now named in the intro as the core's rulings.
- Low-anchor number had no rule: the opening number is the lowest QUICK number (builder).
- Scope between Jamil's cosmetic and gut: anything short of a full gut counts as cosmetic; Brent's "wow" read as heavy (builder).
- Combining comps: ARV is the middle of passing adjusted comps, conservative is the lowest (builder); no size adjustment inside ±250 sqft is in the sources.
- Road adjustment: applied to each comp toward the subject; above-500k percentages and commercial/multi-family triggers added (drift review).
- Fee: named options listed; 20k default is the fee itself, not added (builder).
- Family A: shown gross and net of fee, because Jamil does not say which it is.
- "Norton is the default" vs "carry the higher": Norton shown first, the highest estimate carried (builder, from RJ).
- MLS: take the larger of 50k or 10%; Jamil's 7-day bidding-war exception added (drift review).
- List-price-only and nice houses: list price used as the tier and QUICK marked weak (builder).
- Statuses: DONE_WITH_CONCERNS now covers any partial depth.
- Drift review also: radius starts at a quarter mile (T10), the 90-day rule's falling-market framing, C2 added to Rules, S5 speaker attribution flagged as inferred, Brent's 0.84 kept as a named option, three tags moved.
- Left as gaps: distance checks on user-supplied comps, pending-to-number conversion, the 5,000 to 5,500 sqft band.
