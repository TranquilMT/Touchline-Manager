# Touchline 8 — Football Manager

**Android preview · 0.27.0 · build 41**

Build your club from the touchline: choose the team, handle matchday decisions, develop players, negotiate deals and manage the club's finances.

[Download the latest release](https://github.com/TranquilMT/Touchline-Manager/releases/latest)

## 0.27.0 — Match scoring balance

- Quick simulation places keepers in the goal channel and shifts their starting position with the shooter’s angle.
- Balanced, accurate finishers can aim wider. Rushed or off-balance strikes target more central areas, giving a well-positioned goalkeeper a better chance.
- Kick-offs after goals put players back in their own half before play resumes. Both teams’ lineups, fitness and positional strengths inform simulated possession, and attacking instructions only affect the managed club.
- Includes the 0.26.0 matchday redesign, 2D default, sharper Estella 3D broadcast, rain splashes and player rating calibration. Manchester United starts Senne Lammens at 84 with Karl Darlow at 75.

## 0.26.0 — Matchday and squad ratings

- Mobile matchday uses one scoreboard and Pitch, Team, Stats and Feed sections. Play, speed and simulation remain accessible across sections.
- The tactical 2D pitch is the default. Estella offers a sideline broadcast camera, a closer shot view and up to 2× device-pixel rendering with MSAA.
- Rain appears as small splashes over the pitch. Replay, half-time talks, substitutions, tactics and interactive kicks remain accessible.
- United starts Senne Lammens at 84. Karl Darlow is rated 75 and becomes the first backup when both are fit. Appearance-based calibration changes 1,792 estimated ratings across the 5,169-player database. Historical statistics remain the source snapshot and missing totals stay unknown.
- Live shot selection, goalkeeper reach and fatigue use the v0.25.0 match AI logic. The fast simulation creates fewer repeated chances.

## What’s new in 0.24.0

- **Off-ball tactics** apply to the live pitch. Wide play sends the ball-side fullback on an overlap, forwards hold their runs until the pass, and high and deep lines change defensive depth.
- **Defensive tracking and recovery** follow nearby runners and react when an attacker gets goal-side.
- **Finishing and saves** account for shooting angle, body movement, pressure, keeper position, reach and visibility. Parries, defender blocks and woodwork can all create live second balls.
- **Replay consistency** comes from the same recorded ball path and keeper movement. Commentary and match stats use the resolved shot event.
- **Officiating and injuries** include VAR, pass-time offside lines, card and send-off sequences, injury types and recovery estimates. Free kicks offer four plans and three wall instructions.

The release includes the signed Android preview, the complete source archive and SHA-256 checksums. Use the named source archive for the full project. Android installation uses the existing preview app ID and signer.

## What can you do in the game?

### Manage a club
- Start a career with an existing club or create your own club identity.
- Choose from a database of 204 clubs, 5,169 named players and 10 divisions.
- Pick your starting XI and bench manually, or use automatic squad selection.
- Set formations, mentality, pressing and tactical instructions.
- Follow league tables, results, domestic cups and the Champions Cup.
- Track simulated World Cup, European Championship, AFCON and AFC Asian Cup tournaments.

### Take control on matchday
- Keep the same possession, shooter and ball origin from live pitch to shot camera.
- Watch throw-ins, corners, goalkeeper goal kicks, fouls, cards and offside assistants.
- Follow pass-time offside evidence and recover loose balls after rebounds.
- Use synchronized 1×, 2× and 4× movement; live play pauses during manual replays.
- Hear event-timed passing, shooting, referee, woodwork, VAR and crowd sounds.
- Watch the moving live pitch with ball carriers, support runs, pressing, passes and interceptions.
- See chances from the goal-facing view with shooting, keeper dives, catches, parries and net movement.
- Aim penalties and free kicks by tapping or dragging on the goal.
- Choose power and technique, and touch the ball to control curl and lift.
- Set your goalkeeper direction and wall instructions when defending a set piece.
- Pause, change match speed, make substitutions or simulate to full time.
- Deliver half-time team talks and adjust your approach.
- Review goal chances, misses, saves, woodwork and positional VAR/offside checks.
- Follow commentary, momentum, match statistics and fan/bench reactions.

### Build and develop your squad
- Scout and compare players, then negotiate transfer fees, wages and contracts.
- Sell players and manage squad depth, fitness, injuries and suspensions.
- Review player attributes, Football IQ, morale, form and potential.
- Run targeted training for player development and short-term boosts.
- Bring in academy youngsters, develop them, promote them or release them.

### Run the club
- View detailed stadium illustrations for 30 major clubs across 28 venues, with four shared ground types for other clubs.
- Explore stadium artwork with zoom and stand names placed on architectural fascias.
- Lease food kiosks, a supporters’ bar and a stadium restaurant; collect home-match rent and sales shares.
- Open VIP access, set premium prices and track catering costs and income.
- Set ticket prices, sell season tickets and forecast attendance.
- Manage budgets, wages, sponsorships and upgrade costs.
- Improve the stadium, training facilities, medical centre and academy.
- Create kits and sign sponsorship placements for kits and stadium assets.

### Handle people and club stories
- Speak with players about form, confidence, roles and standards.
- Negotiate with agents through conversations with changing terms and patience.
- Attend pre-match and post-match press conferences and invite players to speak.
- Respond to fictional player, staff and club incidents.
- Read your inbox, respond to club matters and follow supporter reactions.

### Keep your career
- Save locally using multiple career slots.
- Export and import your career through Settings.
- Continue an existing preview-app career after installing a compatible update.

## Download and install

- Download **Touchline-8-0.13.0-preview.apk** from the latest release.
- This package updates previous 0.8.0–0.11.0 preview releases in place.
- It installs separately from 0.7.6 because the original 0.7.6 signing key is unavailable.
- Use the attached **Touchline-8-0.13.0-source-final.zip** for the complete application source.
- The release also includes SHA-256 checksums, detailed feature notes and stadium/tactical component previews.

## Current scope

Watched match events now share live possession and positions with the tactical pitch. Chance timing remains sampled; full-time fast simulation retains its seeded headless path. The wider feature programme remains in progress. Player attributes and parts of the roster data are game estimates.

Stadium backgrounds are static artistic interpretations of grounds and their surroundings, rather than surveyed replicas. Kenney CC0 turf, footballs, flags and referee cards are integrated into the tactical match view. Existing illustrated close-up goalkeeper and goalpost artwork is preserved.

The current build passes 101 automated tests, production compilation and database validation. Physical Android layout and touch testing remain ongoing. See the release notes and attached checklist for detailed progress and limitations.
