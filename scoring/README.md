# Scotchmans Creek Golf Scoring App

A mobile-first web prototype at `/scoring/`, kept separate from the club's main booking/member pages.

## Current prototype
- Hole-by-hole score entry for 18 holes.
- Stableford point calculation using editable player handicap.
- Gross/net totals and local round history.
- Satellite basemap with phone geolocation and user-selected target distance.
- Local-device leaderboard view based on rounds saved in that browser.
- GolfID field for a future authorised account-linking workflow.

## Important setup required before club use
1. Replace the sample par and stroke-index arrays in `index.html` with verified Scotchmans Creek hole data for each tee.
2. Configure verified green front/centre/back and hazard coordinates. GPS target measurement currently works by selecting a target on the map; it does not yet know the course's greens or hazards.
3. Add a secure backend (e.g. Supabase) for accounts, member permissions, competitions, score synchronisation and live leaderboards. Current round history is browser-local only.
4. Confirm the club's competition committee approval and rules for electronic scorecards.
5. Obtain written MiClub/MiScore integration permission and supported API documentation before importing MiStats or submitting competition scores. Do not collect Golf Australia or MiScore passwords.
6. Implement Golf Australia GolfID linking only through an authorised OAuth/API flow if one is made available to the club. The current GolfID field is a local profile placeholder, not an authentication integration.

## Scoring scope
Stableford is calculated locally using the entered playing handicap and sample stroke indexes. The UI includes format selection for Par, Stroke, Nett Stroke and Chapman Pairs, but those formats require their dedicated scoring workflows and verified handicap allowances before official use. Treat this as a demonstration, not an approved competition scoring product.

## Deployment
The file is served by GitHub Pages at:
`https://scotchmansbackup.github.io/Scotchmansbackup/scoring/`

The main club site is not overwritten.