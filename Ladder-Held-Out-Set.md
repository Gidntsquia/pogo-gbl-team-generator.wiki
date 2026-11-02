# Ladder Held-Out Set

A test set of 1000 real Season 28 ladder teams, built from streamer VODs, used to score every team the search produces.

## Question

Can the search be judged on teams it never saw? The curated community file is what the search trains against, so a score against it says little about the ladder. The ask (Oct 25) was a held-out set of real opponent teams, weighted by how often each one showed up, with a streamer's own team counted once.

## What was run

- The VOD scraper read Open Great League and Great League Mega Edition battles from 117 sources (Twitch VODs and YouTube streams of homeslicehenry, pokemango, reis2occasion, jonkus, meweedle and itsryuga), 1411 battles in all. Windows OCR reads the opponent's name boxes; a second pass reads move text to tell regional forms apart; a violet-flame test and close-up views decide shadow forms. The scraper now lives in [pogo-vod-team-scraper](https://github.com/Gidntsquia/pogo-vod-team-scraper).
- Each distinct team (three species, shadow marked, lead = first mon sent out) gets a weight equal to the number of sightings. 885 of the 1000 teams were seen once, 82 twice, 23 three times, and the heaviest team 8 times. Total weight 1166.
- `data/ladder-review.json` records the review app's Right / Wrong / Unsure marks. The one Unsure team was accepted as Right on Oct 30, which made the set exactly 1000 (it was 999 before).
- Accuracy gate: `verify-vod` against hand-labelled battles on VOD 2902611695 reached 100 % exact-team and 100 % shadow on 24 battles.

## Result

- Reliability of the set as a test (split-half, Spearman-Brown corrected, 479 finalists, interim 511-opponent version): r_full 0.70 for Open plus Mega Great League, 0.54 for Open Great League alone. The target was 0.80, so the set is a usable ruler for differences of a few points and not for fractions of a point.
- Sampling noise of one fixed team against the 1000 teams: sd 1.39 pt, 26 % of the variance of a bank run's top-1 score.
- A ladder team is left out of a run's score when the run's search saw its species triple (50-130 of 999 per run).

The ten most-seen teams (* = shadow):

| team (lead first) | sightings |
|---|---|
| annihilape* / carbink / furret | 8 |
| cramorant / piloswine / quagsire* | 6 |
| araquanid / corviknight / persian* | 5 |
| araquanid / hydreigon* / melmetal | 5 |
| altaria / melmetal / ninetales* | 4 |
| altaria / melmetal / sableye_mega | 4 |
| araquanid / mimikyu / ursaluna* | 4 |
| annihilape* / dunsparce / melmetal | 4 |
| araquanid / stunfisk / thievul | 4 |
| azumarill / dunsparce / talonflame* | 4 |

## Verdict

Accepted as the Season 28 test set. It is count-weighted, never resampled, and fixed in `data/ladder-teams-s28.json`. In the GL8 run (see [Fitness Ladder Crux](Fitness-Ladder-Crux)) the same teams became the training opponents, so those scores are in-sample.

## Where the data lives

- `data/ladder-teams-s28.json` (teams, sources, partial battles, unmatched names); format on the scraper's wiki page Output-Format.
- `data/ladder-review.json`, `out/ladder-heldout/` (reliability, check, examples), `out/ladder-opt-s28/heldout.json`.
- Archive PLAN/EVAL: 2026-10-25 ladder-held-out-two-part, 2026-10-26 scrape-1500 (three workers), 2026-10-28 audit-scrape-1500, 2026-10-30 unsure-team-and-noise-method.
