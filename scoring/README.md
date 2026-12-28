# Scotchmans Creek Golf Scoring App

Mobile-first prototype at `/scoring/`, separate from the club's member booking pages.

## Course configuration
- Club: Scotchmans Creek Golf Club.
- Venue: Malvern Valley Public Golf Course, 1 Golfers Drive, Malvern East, Victoria.
- Format: 18 holes.
- Tee profile: Men's White tees.
- Par: 67.
- Provisional published tee ratings used by the prototype: Scratch 65, Slope 113. The Victorian Golf League lists these figures for a men's white-tee competition at Malvern Valley. They must be confirmed against the current Golf Australia CONNECT tee record / course operator before official competition scoring.
- Hole pars and stroke indexes have been loaded from a published 18-hole white-tee scorecard; they must be checked against the current course scorecard before official use.

## Australian Rules of Handicapping (January 2026)
- Calculates 18-hole Daily Handicap using the Australian WHS reference formula:
  `((GA Handicap × Slope Rating ÷ 113) + (Scratch Rating − Par)) × 0.93 × Consistency Factor`
- Consistency Factors: Men/Boys 0.9986; Women/Girls 1.0483.
- Result rounded to nearest whole number.
- Daily Handicap strokes are allocated by hole Stroke Index, including plus handicaps.
- Individual Stableford, Par/Bogey, gross Stroke and Nett Stroke scoring displays.
- Chapman/Pinehurst allowance reference: 60% low + 40% high Daily Handicap; team implementation remains disabled until partner handicaps and competition settings are configured.

## Important limits before official club use
1. Confirm the men's white tee Scratch Rating 65, Slope 113 and Par 67 against the current authorised Golf Australia CONNECT tee record. Public sources conflict, and the VGL fixture listing is a useful cross-check, not a substitute for the authorised current rating record.
2. Confirm all 18 pars and Stroke Index values against the current course scorecard.
3. Confirm competition-specific handicap allowances, local rules, countback and scoring procedures with the club committee.
4. Implement secure member authentication, shared competition database, marker verification and score attestation.
5. Obtain written permission and supported integration documentation from Golf Australia CONNECT and MiClub/MiScore before accessing Golf IDs, handicaps, submitting scores or importing statistics.
6. This app does not calculate or issue a GA Handicap, update an official handicap record, or submit scores to Golf Australia.

## Deployment
`https://scotchmansbackup.github.io/Scotchmansbackup/scoring/`
