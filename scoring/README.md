# Scotchmans Creek Golf Scoring App

Mobile-first prototype at `/scoring/`, separate from the club's member booking pages.

## Australian Rules of Handicapping alignment (January 2026)

- Calculates 18-hole Daily Handicap using the January 2026 Australian WHS reference formula:
  `((GA Handicap × Slope Rating ÷ 113) + (Scratch Rating − Par)) × 0.93 × Consistency Factor`
- Applies the published Consistency Factor selected by the player category (Men/Boys 0.9986; Women/Girls 1.0483) and rounds to the nearest whole number.
- Applies the Daily Handicap to hole stroke indexes, including plus handicaps.
- Individual Stableford, Par/Bogey, gross Stroke and Nett Stroke scoring displays.
- Chapman/Pinehurst allowance reference: 60% low + 40% high Daily Handicap; team implementation is not enabled until both partner handicaps, tee details and the club's competition configuration are available.

## Still required before official club competition use

1. Load verified Scotchmans Creek hole pars and stroke indexes for each approved tee set. The existing 18-hole arrays are illustrative placeholders, not actual course data.
2. Obtain the official Slope Rating, Scratch Rating and Par for each tee/course combination from the club / Golf Australia course-rating records. Do not guess or reuse ratings between tees.
3. Confirm the competition committee's format-specific conditions, handicap allowances, countback rules, and scoring procedures.
4. Implement secure member authentication and a shared database for competition registration, live leaderboards, markers, score attestations and historical results.
5. Obtain written permission and supported integration documentation from Golf Australia CONNECT and MiClub/MiScore before accessing Golf IDs, handicaps, submitting scores or importing statistics.
6. Keep official GA handicap administration and score processing within Golf Australia CONNECT unless Golf Australia explicitly authorises this app/provider. The app does not calculate or issue a GA Handicap and does not submit scores to GA.
7. Apply the Australian Rules of Golf requirements for digital scorecards, including player/marker verification and correction workflows.

## Important limits

This is an Australian-rules-aligned calculation prototype, not Golf Australia-certified or authorised software. GA Handicap is entered by the player only to calculate a Daily Handicap; it must not be treated as an independently verified live handicap record. The current app saves scores in browser local storage only. No shared live leaderboard, GolfID authentication, MiScore import, official score submission, or handicap record update is connected.

## Deployment

`https://scotchmansbackup.github.io/Scotchmansbackup/scoring/`

The main club website has not been overwritten.
