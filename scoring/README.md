# Scotchmans Creek Golf Scoring App

Mobile-first prototype at `/scoring/`, separate from the club's member booking pages.

## Course configuration
- Club: Scotchmans Creek Golf Club.
- Venue: Malvern Valley Public Golf Course, 1 Golfers Drive, Malvern East, Victoria.
- Format: 18 holes.
- Tee profiles: Men's White tees and Men's Blue tees.
- Par: 67 for both published scorecard sets.
- White provisional figures: Scratch 65, Slope 113 (Victorian Golf League competition listing).
- Blue provisional figures: Scratch 65.8, Slope 106 (GolfMarket listing; other public sources omit or conflict on blue ratings).
- These are provisional reference values only. Confirm both sets against the current authorised Golf Australia CONNECT tee record / course operator before official competition scoring.
- Hole pars and stroke indexes are loaded from published Malvern Valley scorecard data and applied to both tee selections; verify the current club scorecard, tee-specific pars and stroke indexes before official use.

## Australian Rules of Handicapping (January 2026)
- Calculates 18-hole Daily Handicap using the Australian WHS reference formula:
  `((GA Handicap × Slope Rating ÷ 113) + (Scratch Rating − Par)) × 0.93 × Consistency Factor`
- Consistency Factors: Men/Boys 0.9986; Women/Girls 1.0483.
- Result rounded to nearest whole number.
- Daily Handicap strokes are allocated by hole Stroke Index, including plus handicaps.
- Individual Stableford, Par/Bogey, gross Stroke and Nett Stroke scoring displays.
- Chapman/Pinehurst allowance reference: 60% low + 40% high Daily Handicap; team implementation remains disabled until partner handicaps and competition settings are configured.

## Shared group scoring
- A player can create a shared room and invite up to three other players (four total) using a shareable URL or QR code.
- Each player joins with a display name and GA Handicap, then enters their own hole-by-hole gross scores.
- Scores are stored in Supabase and the group leaderboard refreshes every three seconds. Player sessions are retained in that browser so a refresh can reconnect.
- The room link is a bearer invite: anyone with the link can attempt to join until the four-player limit is reached. Share it only with the intended group.
- Room data is accessed through the scoring-room Edge Function; scoring tables have RLS enabled and direct client table access is revoked. A database trigger enforces the four-player maximum even when players join simultaneously.
- This is a shared recreational scoring feature, not an official marker attestation or Golf Australia score submission workflow.

## Important limits before official club use
1. Confirm the men's white tee Scratch Rating 65, Slope 113 and Par 67 against the current authorised Golf Australia CONNECT tee record. Public sources conflict, and the VGL fixture listing is a useful cross-check, not a substitute for the authorised current rating record.
2. Confirm all 18 pars and Stroke Index values against the current course scorecard.
3. Confirm competition-specific handicap allowances, local rules, countback and scoring procedures with the club committee.
4. Implement secure member authentication, marker verification and score attestation for official competition use. Shared recreational group scoring is implemented separately.
5. Obtain written permission and supported integration documentation from Golf Australia CONNECT and MiClub/MiScore before accessing Golf IDs, handicaps, submitting scores or importing statistics.
6. This app does not calculate or issue a GA Handicap, update an official handicap record, or submit scores to Golf Australia.

## Deployment
`https://scotchmansbackup.github.io/Scotchmansbackup/scoring/`
