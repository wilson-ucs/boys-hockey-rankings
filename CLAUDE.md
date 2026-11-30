# Boys Hockey Rankings

A static tournament tracker for the Chicago Jets (CSDHL) 11U AA, the boys'
counterpart of `../girls-hockey-rankings`. One page, `index.html`, with the
same tabs and features as that site's tournament page: Jets, Brackets,
Schedule, Analysis, Ask and the keyed score entry (`?edit=jets2026`).

**Most of what is true of the girls' tournament page is true here**, because
the generator is a copy of that one. Read `../girls-hockey-rankings/CLAUDE.md`
before changing page behaviour. The same rules apply: `index.html` is build
output, `events/*.json` are hand-maintained data, patch scripts go in a file
with `r'''` strings, and `grep -c $'\b' index.html` must be 0.

The repo is meant to be public, like the girls' one: teams and ratings only,
no personal information about children or families.

## Score updates go live without asking

The owner's standing instruction (29 November): when asked to update scores,
read the tournament site, update the event file, rebuild, check the page in a
browser, then push, open a pull request and **merge it without asking**. The
site is GitHub Pages from `main`, so it is not updated until the merge. This
covers score and schedule updates only; anything else (ratings refreshes, new
tournaments, generator changes, these notes) still waits for the owner's yes.

## Layout

| Path | What it is |
|---|---|
| `index.html` | **Generated.** The tournament page. |
| `build/build_page.py` | Copy of the girls' generator, derived by `derive_from_girls.py`. |
| `build/derive_from_girls.py` | Turns a fresh copy into this site's generator. Every replacement asserts its count. |
| `build/ratings.py` | Writes `ratings.json` from the captured MHR list. |
| `build/mhr_11u_<date>.tsv` | MHR's USA 11U list, all teams, as captured. |
| `build/results.py` | Builds `results.json` from `events/index.json`. `STORM` is `'Chicago Jets'`. |
| `events/` | One file per tournament plus `index.json`. |

## Taking a fix from the girls' site

    cp ../girls-hockey-rankings/build/build_page.py build/
    python build/derive_from_girls.py
    python build/build_page.py

If an assertion fails, the girls' page changed under a replacement; update
the replacement rather than editing the derived file by hand.

## Ratings

MHR rates 11U and 12U as **one Peewee pool on one scale**: the 12U list is
pinned at 99.99, the 11U list tops out near 95, and a 2015 team playing a 12U
schedule appears on the 12U list (Allegheny Badgers (#2) 11U A). So both are
used as published, with no offset. There is no projection: every team starts
from MHR's number with a band of sqrt(8 / games played), and the page adjusts
for games entered since `live.asOf`. Only teams on the 11U list carry a rank
(`na`), so the Analysis tab's ranks are MHR's USA 11U ranks.

Refresh: copy the 11U list into a new `mhr_11u_<date>.tsv` (the built-in
browser gets past Cloudflare; read every row of the table, all pages), add a
`TWELVE_U[<date>]` entry for every 12U-only team from the USA 12U list
(`v=124`), and run `python build/ratings.py`. Never edit or delete an older
tsv: **every week is kept**, as on the girls' site. `ratings.json` carries
`snapshots` and each team's `snaps[date]`, and the page reads the week in
force on the day it is asking about. With only the newest week, a refresh
would put a past tournament's seeds and Analysis on MHR's later number, which
already holds that tournament's games -- counting them twice.

**Then compare each team's ledger games with what MHR counted**, exactly as
the girls' CLAUDE.md describes. MHR is slow to receive tournament scores: on
11 November it had 13 of CCM Chicago's 59 games on neither team's page (most
of Sunday's), and those carry `"mhrMissing": "2026-11-11"`. A game on one
side's MHR page only is MHR filing it under a different team (see below) and
is left unmarked, or that side would count it twice.

**At AA a missing game may never arrive.** AA teams keep their MHR results up
far less than AAA teams do; there is less at stake in a ranking (the owner,
21 November). On 18 November all 13 were still on neither page, checked team
by team. **Such a game carries `"mhrMissingFrom": "<snapshot>"`** instead of
`mhrMissing`: it stays in the ledger for that snapshot and every later one
until the marker is taken off by hand, so a refresh nobody re-marks no longer
drops it. (Re-marking with `mhrMissing` did exactly that once: tagging the 13
`"2026-11-18"` took them out of the 11 November week, and the Jets read 84.43
for it instead of the published 84.16.)

The risk runs the other way now: if MHR does add one, keeping it counts it
twice. `python build/ratings.py` lists every open marker with each team's MHR
game count at marking and now. After each refresh, open the MHR page of any
team whose count has grown and look for the dates; take the marker off only
for a game MHR now shows.

**MHR disagrees with two of our 12U identities.** The Hawks' and Northwest
Chargers' CCM games are filed against Twin Bridges Lightning **(#2)** 12U A3,
and the Hawks' game against Naperville Sabres **12U A1**, where our file has
(#1) A3 and 12U A2 (named by the Jets). Chicago Stallions 12U A2 has no CCM
game on MHR at all. Unresolved: ask the owner before changing them.

**A club with several 12U teams and no 11U team cannot be identified from MHR
alone**, because nothing on the list marks the 2015 roster. Those teams carry
`mhrName: null`, `basis: "unranked"` and the division's average as
`ratingForPrediction` with a 2.5 band, and their `note` lists the candidates.
When the owner says which team it is, set `mhrName`, `rating`, `band` and
`ratingForPrediction` from `ratings.json` (adding the team to `TWELVE_U`).

**A capped blowout lowers the favourite, and that is deliberate.** A margin
counts at most 7 goals (`ADJ_CAP`), so a team 12 goals better that wins 17-0
is credited with 7 and drops -- the Jets went 84.20 to 83.99 on 6 November.
MHR does the same, and the owner's decision is to match MHR: do not add an
exemption for maxed-out wins. Enter the score the tournament posts (it caps
at 7 too), not the true one.

## Crossover playoffs

200x85's pooled formats pair pools rather than mirroring a seeding:
`rules.crossPairs` names the pools that meet (`[["A","D"],["B","C"]]`) and
`rules.crossPlaces` maps a finishing place, from 0, to the place it meets
across (`[3, 2, 1, 0, 4, 5]` is 1v4, 2v3, and 5th and 6th against the like
finisher). `simulate()`'s `partner()` reads them for the next-opponent guess.
This exists only in this copy; `derive_from_girls.py` adds it.

## Where each tournament's data came from

| Event | Source | How |
|---|---|---|
| CCM World Invite Chicago (2015 Ribcor) | my.200x85.com (Regystra), division 990 | built-in browser, page text |
| Geneva Silver Stick Regional (12U A) | silverstick.org, tournament 33085, division 33094 | built-in browser, page text |

The 200x85 schedule prints `HOME` then `VISITOR`, and the file keeps that
order. Playoff slots are named for places (`B1st` v `C4th`) and game winners,
and the file carries them as labels with no teams until they fill.

silverstick.org is the same platform as scgha.com: it prints `Away @ Home`, so
the second team is the file's home, and the game ids are the site's numbers.
Its rinks are printed only as `North` and `South`, and the file keeps that.
The Silver Stick round robin is win 2, tie 1, loss 0 with no overtime, so the
file sets `rules.tiesStand` (see the girls' CLAUDE.md). Geneva Cyclones "12U
A" is read as MHR's 12U A1, not the A2; the team's `note` says so.

**silverstick.org's schedule may never show a score.** At Geneva, Friday's and
Saturday's appeared on the schedule and division pages, but Sunday's never did.
Each game page (`/Tournaments/<t>/Games/<id>/`) has a Box Score panel that is
an iframe of GameSheet (`gamesheetstats.com/seasons/<s>/games/<g>`), and that
holds the final. GameSheet sits behind Cloudflare, which refuses a plain fetch
(403 challenge), and the session's safety check refuses a headless browser
there. So when the schedule shows no score for a game that has been played, get
the GameSheet link from the game page's iframe and ask the owner for a
screenshot of the box score (they sent phone screenshots on 29 November).
GameSheet prints `VISITOR` then `HOME`, matching the file's away and home.
silverstick.org is on the boys-hockey-rankings environment's allowed hosts.
gamesheetstats.com is on that list too, but adding it did not help.
