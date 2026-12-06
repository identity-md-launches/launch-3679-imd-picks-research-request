# IMD PICKS — Stage 2 of 3: Markets specialist report

Request: 4 events (UTC). Role: markets specialist. This stage prices the Stage 1 forecasts, checks availability, line movement and settlement rules, and proposes tiers. It builds on `reports/specialist-stats.md`, reuses its facts and does not repeat its searches.
Prices observed: 2026-12-06T23:18:46Z–23:19:05Z (UTC). Goalie projections observed: 23:19:48Z.

Legend: **[F]** fact read from a cited source. **[I]** inference or calculation by me. **[U]** unknown, still open.

## Sources and method
- **Odds source [F]:** ESPN's odds feed (core API) for each competition. Every price comes from **one book, DraftKings (ESPN provider id 100)**, at one observation time. For each event all sides of a market share the same line and full-game period, and each item gives both the **open** and the **current** price.
  - E1: `https://sports.core.api.espn.com/v2/sports/mma/leagues/ufc/events/600061401/competitions/401937587/odds`
  - E2: `https://sports.core.api.espn.com/v2/sports/hockey/leagues/nhl/events/401892875/competitions/401892875/odds`
  - E3: `https://sports.core.api.espn.com/v2/sports/hockey/leagues/nhl/events/401892876/competitions/401892876/odds`
  - E4: `https://sports.core.api.espn.com/v2/sports/basketball/leagues/nba/events/401937102/competitions/401937102/odds`
- **Quote URLs (DraftKings event pages, taken from the ESPN feed; I did not open them because DraftKings is geo-restricted, and I did not try to get around that):** E2 `https://sportsbook.draftkings.com/event/35142799`, E3 `https://sportsbook.draftkings.com/event/35142801`, E4 `https://sportsbook.draftkings.com/event/35139491`. E1: the ESPN feed gave no DraftKings deep link, so the quote URL is the ESPN odds URL above.
- **Snapshot drift [F]:** the ESPN *summary* `pickcenter` (cached) showed ANA −155 / WPG +130 at 23:18:46Z, while the core feed showed ANA −148 / WPG +124 seconds later. I use the core feed and note this as evidence of how quickly prices are moving.
- **Fallbacks (one each) [F]:** the ESPN UFC summary returned 404, as it did in Stage 1. My fallback was the ESPN UFC scoreboard for 2026-12-12, which gave the event id 600061401 and confirmed the bout, 3 rounds and a 23:00Z start, followed by the core odds feed. For goalies, a web search found nothing, so my fallback was Daily Faceoff `https://www.dailyfaceoff.com/starting-goalies/2026-12-06`. For Jokić, a web search found only articles from 2024–25 and no current report. I logged that gap and did not retry.
- **Not observed:** any second book, NHL team totals (so the Stage 1 primaries "BUF TT o2.5" and "Over 5.5" have no price), UFC method/distance/round props, NBA player props, and alternate lines. I report all of these as "not observed" and give no EV for them.
- **Probability used for EV [I]:** *blended p* = ½ × (Stage 1 stats p, after applying Stage 1's own goalie scenarios to the projected starters) + ½ × (DraftKings no-vig p). The calibration record shows stated p ran low (58.4% stated vs 72.7% hit), but that record comes from earlier picks and a small n. The model also disagrees with the market by 5–10 points on every positive-EV side, so I shrink toward the market rather than trust a single model. I show EV at the raw stats p and at the blended p. **Tiers use the blended p.** All EVs are for straight win/loss markets: there are no push or half lines here, since all lines are x.5 and the bets are moneylines. EV = p × odds − 1.
- **Tier rule (from the request):** HIGH PROBABILITY means p ≥ 0.65 and EV ≥ +1%. BEST VALUE means EV ≥ +3% and p ≥ 0.40. Anything else is NO BET.

## Settlement rules (verify on the book before acting) [F/I]
- UFC moneyline: settles on the official result as announced. A draw or no contest usually voids/refunds a 2-way moneyline at DraftKings [I, general house rule, not re-read today]. Stage 1 noted Padilla's 2026-04 majority draw, so a draw is possible but rare.
- NHL moneyline, puck line and totals: DraftKings' standard markets include OT and shootout. A shootout-winning goal counts as one goal for the winner in totals and spreads [I, standard rule, not re-read today]. A regulation (60-minute) market would be a different market and is not used here.
- NBA moneyline, spread and total: full game including OT.

---

## 1. Chris Padilla vs Chase Hooper (UFC 335, LW, 3 rounds, 2026-12-12T23:00Z)
Facts
- [F] ESPN scoreboard: competition 401937587, format 3 rounds, start 2026-12-12T23:00Z. Main event "UFC 335: Oliveira vs. Lopes".
- [F] DraftKings: Padilla −238 (1.420), Hooper +195 (2.950). Open was −225 / +185 (1.44 / 2.85). Padilla's no-vig p moved from 0.664 to 0.675, so the market moved toward Padilla.
- [U] Weigh-ins on 2026-12-11. Method, distance and round prices were not observed.

| Outcome | dec | implied | no-vig | stats p (range) | EV@stats | blended p | EV@blend | tier |
|---|---|---|---|---|---|---|---|---|
| Padilla ML | 1.420 | 0.704 | 0.675 | 0.62 (0.52–0.70) | −12.0% | 0.648 | −8.1% | NO BET |
| Hooper ML | 2.950 | 0.339 | 0.325 | 0.38 (0.30–0.48) | +12.1% | 0.352 | +4.0% | NO BET (p < 0.40) |
| Fight does not go distance (Stage 1 alt., p 0.60) | not observed | — | — | 0.60 | — | — | — | no EV |

- **Primary forecast:** Padilla wins, p ≈ 0.65 (blended). **Alternative:** fight does not go the distance, p 0.60 (Stage 1), not priced.
- **Pick:** none. **Event verdict: NO BET.** Padilla's price is shorter than any reasonable p. Hooper shows positive EV but is below the p ≥ 0.40 floor, and its EV range crosses zero (−7.8% to +18.7%).
- Key evidence: the market (no-vig 0.675) and Stage 1 (0.62) agree that Padilla is the favourite, and the price has moved further toward him. Limitation: no weigh-in yet, the UFC stats come from secondary sources, and prop prices were not observed.

## 2. Winnipeg Jets at Anaheim Ducks (2026-12-07T01:00Z)
Facts
- [F] Daily Faceoff (23:19:48Z) lists **Skinner (WPG) vs Dostal (ANA)** with no "Confirmed" or "Likely" label, while other games on the same page carry one. So these are projected starters, **not confirmed**.
- [F] DraftKings: ANA −148 / WPG +124 (open −142 / +120). Puck line ANA −1.5 +164 / WPG +1.5 −198 (open +170 / −205). Total 6.5: Over −135 / Under +114 (unchanged from open). ANA's no-vig p moved from 0.564 to 0.572, a small move toward ANA.
- [I] Stage 1's scenario for a Skinner start puts ANA at 0.50, so I use 0.50/0.50 for the stats ML. The Over −135 at 6.5 means the market expects a high-scoring game, which agrees with Stage 1's projected total of ~6.6.

| Outcome | dec | implied | no-vig | stats p (range) | EV@stats | blended p | EV@blend (range) | tier |
|---|---|---|---|---|---|---|---|---|
| ANA ML | 1.676 | 0.597 | 0.572 | 0.50 (0.43–0.57) | −16.2% | 0.536 | −10.2% | NO BET |
| **WPG ML** | 2.240 | 0.446 | 0.428 | 0.50 (0.43–0.57) | +12.0% | 0.464 | **+3.9%** (−3.9% to +11.8%) | BEST VALUE (marginal) |
| WPG +1.5 | 1.505 | 0.664 | 0.637 | 0.70 (0.64–0.76) | +5.3% | 0.668 | +0.6% | NO BET |
| ANA −1.5 | 2.640 | 0.379 | 0.363 | 0.30 | −20.8% | 0.332 | −12.5% | NO BET |
| Over 6.5 | 1.741 | 0.574 | 0.551 | 0.49 | −14.7% | 0.521 | −9.3% | NO BET |
| Under 6.5 | 2.140 | 0.467 | 0.449 | 0.51 | +9.1% | 0.479 | +2.6% | NO BET |
| Over 5.5 (Stage 1 primary, 0.65) | not observed | — | — | 0.65 | — | — | — | no EV |

- **Primary forecast:** Over 5.5 goals, p 0.65 (Stage 1; not priced). **Alternative:** WPG moneyline, p 0.46 (blended).
- **Pick (provisional): WPG ML @ 2.24 (DraftKings, 23:19Z), p 0.46, EV +3.9%, confidence LOW, risk HIGH.** Why: on a Skinner-vs-Dostal projection the stats model sees a coin flip, and ANA's goaltending (.851/.854 SV%) is the weakest of the four teams. Warnings: the starters are not confirmed. WPG is probably on a back-to-back (inferred in Stage 1). The price moved slightly against WPG. The EV is only just above the 3% bar and its range crosses zero. If Daws starts for WPG, Stage 1's scenario puts ANA at 0.53, which drops the blended WPG p to 0.449 and EV to about +0.6%, giving **NO BET**.
- Key evidence: ANA's 3.80 GA per game and sub-.855 goalies make a 57% favourite price look rich. Limitation: no xG/GSAx, goalies unconfirmed, single book.

## 3. Buffalo Sabres at Seattle Kraken (2026-12-07T01:00Z)
Facts
- [F] Daily Faceoff lists **Luukkonen (BUF) vs Daccord (SEA)**, unlabelled, so **not confirmed**.
- [F] DraftKings: BUF −166 / SEA +140 (**open −148 / +124**). Puck line SEA +1.5 −175 / BUF −1.5 +145 (open −198 / +164). Total 6.5: Over −118 / Under −102 (open −110 / −110). BUF's no-vig p moved from 0.572 to 0.600, **a 2.8-point move toward BUF**, and the total moved toward the Over.
- [I] Stage 1's Luukkonen-vs-Daccord scenario gives BUF 0.55. The market (0.60) is more bullish on BUF than Stage 1.

| Outcome | dec | implied | no-vig | stats p (range) | EV@stats | blended p | EV@blend (range) | tier |
|---|---|---|---|---|---|---|---|---|
| BUF ML | 1.602 | 0.624 | 0.600 | 0.55 (0.48–0.61) | −11.9% | 0.575 | −7.9% | NO BET |
| SEA ML | 2.400 | 0.417 | 0.400 | 0.45 (0.39–0.52) | +8.0% | 0.425 | +2.0% | NO BET |
| **SEA +1.5** | 1.571 | 0.637 | 0.609 | 0.70 (0.64–0.76) | +10.0% | 0.655 | **+2.8%** (−1.9% to +7.6%) | HIGH PROBABILITY (marginal) |
| BUF −1.5 | 2.450 | 0.408 | 0.391 | 0.30 | −26.5% | 0.345 | −15.4% | NO BET |
| Over 6.5 | 1.847 | 0.541 | 0.517 | 0.45 | −16.9% | 0.484 | −10.7% | NO BET |
| Under 6.5 | 1.980 | 0.505 | 0.483 | 0.55 | +8.9% | 0.516 | +2.2% | NO BET |
| BUF team total o2.5 (Stage 1 primary, 0.63) | not observed | — | — | 0.63 | — | — | — | no EV |

- **Primary forecast:** BUF team total over 2.5, p 0.63 (Stage 1; not priced). **Alternative:** SEA +1.5, p 0.655 (blended).
- **Pick (provisional): SEA +1.5 @ 1.571 (DraftKings, 23:19Z), p 0.655, EV +2.8%, confidence LOW, risk MODERATE.** Why: about 23% of NHL games are decided by one goal in OT/SO, and SEA is at home, which keeps +1.5 live in many outcomes. Warnings: the line has moved **against** SEA since open (−198 → −175 on this side, so the price improved only because the market rates SEA lower). The p of 0.655 sits only just above the 0.65 floor, and a small downward revision gives NO BET. Empty-net goals make −1.5/+1.5 outcomes depend on game state.
- **Disagreement [I]:** Stage 1 leans BUF (ML 0.55, BUF TT o2.5). The market leans BUF even more. This pick (SEA +1.5) is not a contradiction, because both views put BUF winning by one goal or SEA winning inside the +1.5 cover. Still, I would accept the reviewer downgrading it to NO BET.

## 4. Sacramento Kings at Denver Nuggets (2026-12-07T02:00Z)
Facts
- [F] DraftKings: DEN −880 / SAC +600 (**open −640 / +466**). Spread DEN −14.5 −112 / SAC +14.5 −108 (open −14.5 at −110/−110). Total **230.5** O −112 / U −108 (**open 228.5**). DEN's moneyline no-vig p moved from 0.830 to 0.863.
- [F] ESPN injuries (23:18Z): DEN Spencer Jones out. SAC LaVine out, Simmons out. **Jokić is not listed.** [U] An official NBA injury report for this game was not found. The web search returned only articles from 2024–25.
- [I] The market's −14.5 implies a margin about 3.5 points larger than Stage 1's +11. The moneyline move without a spread move is consistent with the spread staying at 14.5 while the price on that number shifted.

| Outcome | dec | implied | no-vig | stats p (range) | EV@stats | blended p | EV@blend (range) | tier |
|---|---|---|---|---|---|---|---|---|
| DEN ML | 1.114 | 0.898 | 0.863 | 0.82 (0.74–0.88) | −8.7% | 0.841 | −6.3% | NO BET |
| SAC ML | 7.000 | 0.143 | 0.137 | 0.18 | +26.0% | 0.159 | +11.1% | NO BET (p < 0.40) |
| DEN −14.5 | 1.893 | 0.528 | 0.504 | 0.40 | −24.3% | 0.452 | −14.4% | NO BET |
| **SAC +14.5** | 1.926 | 0.519 | 0.496 | 0.60 (0.52–0.68) | +15.6% | 0.548 | **+5.5%** (−2.2% to +13.2%) | BEST VALUE |
| Over 230.5 | 1.893 | 0.528 | 0.504 | 0.43 | −18.6% | 0.467 | −11.6% | NO BET |
| Under 230.5 | 1.926 | 0.519 | 0.496 | 0.57 | +9.8% | 0.533 | +2.6% | NO BET |

- **Primary forecast:** DEN wins, p 0.84 (blended). A high p does **not** mean value: EV is −6.3%. **Alternative:** SAC +14.5, p 0.55 (blended).
- **Pick (provisional): SAC +14.5 @ 1.926 (DraftKings, 23:19Z), p 0.55, EV +5.5%, confidence LOW–MODERATE, risk MODERATE.** Why: a 14.5-point NBA spread needs a blowout, and DEN's −1.0 season margin and three straight double-digit losses do not support that strongly. Warnings: Jokić's status is unverified, and if he is fully available the market's 14.5 may be right. The moneyline moved toward DEN. SAC are 2-19 on a 5-game skid, and garbage-time variance cuts both ways.
- Key evidence: Stage 1 projects DEN by about 11 (SD 12.5) against a 14.5 line. Limitation: no pace or offensive/defensive ratings, single book, injury report not verified.

---

## Ranking (strongest first, markets view) [I]
1. **E4 SAC +14.5**: BEST VALUE, EV +5.5%. Overall risk MODERATE. Warning: Jokić status.
2. **E2 WPG ML**: BEST VALUE (marginal), EV +3.9%. Overall risk HIGH. Warning: goalies unconfirmed, back-to-back. Drops to NO BET if Daws starts.
3. **E3 SEA +1.5**: HIGH PROBABILITY (marginal), EV +2.8%, p 0.655. Overall risk MODERATE. Warning: the line moved against SEA.
4. **E1 Padilla–Hooper**: NO BET. The forecast (Padilla) stands, but there is no value at −238.

## Parlay correlation [I]
- E2 and E3 start at the same time and are separate games, so they have roughly no correlation. Combining two LOW-confidence marginal edges multiplies the uncertainty: about 0.46 × 0.655 ≈ 0.30 at a combined 3.52, for a nominal EV of about +7% that rests entirely on two fragile inputs. **I do not recommend a parlay.** These are single-book prices at one moment. They are quotes, not guaranteed executable odds, and a parlay at another book would be priced differently.
- Within one event, SAC +14.5 and Under 230.5 are positively correlated (a low-scoring game tends to keep the margin smaller), so stacking them in a same-game parlay would double-count the same thesis.

## Calibration note [I]
The settled record (n=32 main picks, 75% hit vs 64.8% forecast) suggests under-confidence. I did not shift p upward, because the 50/50 market blend is the larger and safer correction for single-model disagreement. Reviewer's call.

## Facts vs inferences vs open questions
- Facts: every price, open/current value and timestamp above, the projected goalies (unlabelled), and the ESPN injury lists.
- Inferences: blended p, EV, tiers, settlement-rule summaries not re-read today, the interpretation of line movement.
- Open: (1) NHL starters confirmed? Re-check about T−60 min (≈00:00Z). (2) Jokić status on the official NBA injury report. (3) UFC weigh-in on 2026-12-11, plus method/distance prices. (4) Prices for NHL team totals and Over 5.5 (Stage 1 primaries) were not observed. (5) No second book was checked, so line shopping is not done.

## Disagreements recorded
- Stage 1 vs market: E3 BUF ML 0.55 vs 0.60 no-vig. E4 DEN margin +11 vs −14.5. E2 ANA 0.50–0.52 vs 0.572.
- Stage 1's E2/E3 primaries (Over 5.5, BUF TT o2.5) could not be priced. My candidate picks come from the priced markets instead.

## Agent
- Role: markets specialist (Stage 2 of 3). This is the only agent that ran in this stage. The statistics specialist ran in Stage 1 (its report is reused here). The final reviewer has **not** run yet.
- Model: Claude Opus 5.5 (`claude-opus-5-5`), Claude Code.
- Activity: 3 ESPN summary re-fetches (pickcenter), 1 UFC summary (404), 1 UFC scoreboard, 4 ESPN core odds calls, 2 web searches (Jokić, goalies: no current results), 1 Daily Faceoff page. No logins, paywalls or geo restrictions were bypassed. DraftKings pages were not opened.
- Gaps: single book, no props or team totals, goalies and Jokić unconfirmed, settlement rules summarised from general knowledge rather than re-read.
- Nothing here guarantees any outcome or profit.
