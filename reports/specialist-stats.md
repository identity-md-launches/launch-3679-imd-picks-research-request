# IMD PICKS — Stage 1 of 3: Statistics specialist report

Request: 4 events (UTC). Role: statistics specialist only. This stage predicts; it does not price, pick bets, or assign tiers.
Data pulled: 2026-12-06T23:15:59Z (UTC) unless noted.
Primary data source (ESPN public summary API, one per event):
- E1 UFC: `https://site.api.espn.com/apis/site/v2/sports/mma/ufc/summary?event=401937587` → **returned HTTP 404**; fell back to web sources listed in §1.
- E2: `https://site.api.espn.com/apis/site/v2/sports/hockey/nhl/summary?event=401892875`
- E3: `https://site.api.espn.com/apis/site/v2/sports/hockey/nhl/summary?event=401892876`
- E4: `https://site.api.espn.com/apis/site/v2/sports/basketball/nba/summary?event=401937102`

Legend: **[F]** fact read from a cited source. **[I]** my inference or model output. **[U]** unknown, still open.
Probabilities are full-win settlement probabilities (NHL moneyline includes OT/shootout, NBA includes OT, UFC uses the official result). Ranges are rough 80% credibility bands.

Independence note: the ESPN payloads include a DraftKings `pickcenter` block. I did **not** use those prices to set any p below. The lines I tested (6.5, ±1.5, ±14.5, 230.5) are the standard lines for these sports, and I have not recorded any odds here. Prices, EV and availability are for the markets specialist to check.

Calibration context (supplied settled record, not evidence about these events): stated mean 58.4% vs hit rate 72.7% (n small, Brier 0.216) points to some under-confidence. I did **not** apply a blanket upward shift. n=32/11 is too small, and the gap may come from pick selection. I flag it for the reviewer.

---

## 1. Chris Padilla vs Chase Hooper
UFC 335, T-Mobile Arena, Las Vegas. Lightweight, 3 rounds (rounds per one preview; ESPN 404). Starts 2026-12-12T23:00Z (from the request).

Facts
- [F] Booked lightweight bout at UFC 335 on 2026-12-12. AgentMMA (credits MMA Junkie), published 2026-11-12: https://agentmma.com/news/92776-chase-hooper-vs-chris-padilla-added-to-ufc-335-card (fetched 2026-12-06 ~23:20Z)
- [F] Padilla: 31 years old, 18-6-1, orthodox, 175 cm tall, 74" reach, 6.67 significant strikes landed per minute at 54%. Recent: R3 submission win over Nasrat Haqparast (2026-08-22), majority draw with MarQuel Mederos (2026-04), R2 TKO of Ismael Bonfim (2025-11). (same source)
- [F] Hooper: 27 years old, 17-5-1, southpaw, 185 cm tall, 74" reach, 4.44 significant strikes landed per minute at 49%, 2.5 takedowns and 2.2 submission attempts per 15 minutes. Recent: R1 submission win over Mitch Ramirez (2026-07-18), R1 TKO loss to Lance Gibson Jr. (2026-03). (same source)
- [F, single secondary source, unverified] Takedown defence: Padilla 83%, Hooper 55%. Hooper's UFC wins: 2 KO, 5 submission, 2 decision. Padilla "unbeaten in UFC 5-0-1". Source: search summary of https://gidstats.com/events/ufc_335-2026-12-13/chris_padilla_vs_chase_hooper.html and https://statsniper.com/leagues/ufc/fight/chase-hooper-vs-chris-padilla/ (not opened in full).
- [U] Weigh-in result (expected 2026-12-11), any late replacement, and the official round count from UFC.com.

Analysis [I]
- The style matchup is volume striker vs submission grappler. Padilla out-lands Hooper by about 2.2 significant strikes per minute. Hooper has been stopped by strikes as recently as 2026-03. Padilla's takedown defence (if the 83% holds) and his own submission win over Haqparast weaken Hooper's main path to victory.
- Hooper's path is an early takedown or scramble that leads to a submission. He has a height edge, but the reaches are equal, so reach is not a factor.
- I shrank the small UFC samples toward a 50/50 baseline and a typical lightweight finish rate of about 50%.
- Scenarios: (a) Padilla stays upright and keeps the fight standing (my estimate ~65%), Padilla wins ~80% of those. (b) Hooper takes the back or lands an early takedown (~35%), Hooper wins ~65% of those.

| Market | p (full) | range |
|---|---|---|
| Padilla to win (official result) | 0.62 | 0.52–0.70 |
| Hooper to win | 0.38 | 0.30–0.48 |
| Fight does NOT go the distance | 0.60 | 0.50–0.70 |
| Padilla by KO/TKO | 0.30 | 0.22–0.38 |
| Hooper by submission | 0.25 | 0.18–0.33 |

- **Primary forecast:** Padilla to win, p 0.62 (0.52–0.70).
- **Alternative:** Fight does not go the distance, p 0.60 (0.50–0.70).
- Key evidence: Padilla's striking volume and reported takedown defence line up against Hooper's 2026-03 TKO loss. Limitation: ESPN's event feed returned 404, so the stats come from secondary aggregators, and there is no weigh-in yet.

## 2. Winnipeg Jets vs Anaheim Ducks
Jets at Ducks. Starts 2026-12-07T01:00Z.

Facts (E2 ESPN URL above, 23:15Z)
- [F] Records: WPG 14-12-5 (33 points in 31 games, .532, road 7-6-3). ANA 13-15-2 (28 points in 30 games, .467, home 6-7-2). ANA lead the season series 1-0 (game 2026-10-10Z).
- [F] Team per game: WPG GF 3.06, GAA 3.19, PP 22.1%, PK 75.0%, 27.0 shots for / 28.4 against. ANA GF 3.80, GAA 3.80, PP 34.7%, PK 77.2%, 26.7 shots for / 25.6 against.
- [F] Goalies listed: WPG Skinner (21 GP, .888 SV%), Daws (12 GP, .899). ANA Dostal (16 GP, .851), Husso (9 GP, .854). ESPN marks no starter. **Starters: [U] not confirmed.**
- [F] Last 5 (ESPN dates): WPG 1-4 (L 2-3 at VGK, dated 2026-12-06). ANA 2-3 (W 7-4 vs SEA, dated 2026-12-05).
- [F] Injuries: WPG DeMelo, Namestnikov, Bjugstad on IR. ANA none listed.
- [I] Rest: the WPG at VGK game dated 12-06 is most likely a 12-05 local night game, which would put **WPG on a back-to-back with travel**. ANA likely had one day off. This is inferred from ESPN's date stamps and is not confirmed.

Analysis [I]
- I do not have 5v5 xG or GSAx (not observed; Natural Stat Trick and MoneyPuck were not checked in time). Using goal-based form instead: ANA run a very high-event game (7.6 total goals per game in their games), with a strong PP and very poor goaltending. Shrinking toward league average (~.900 SV%, ~3.0 GF) pulls both teams toward even.
- On a WPG back-to-back, Daws is the more likely starter, though that is not confirmed. His .899 is the best SV% among these four goalies but comes from 12 GP.
- Scenarios: ANA ML 0.50 if Skinner starts on rest-adjusted fatigue, 0.53 if Daws starts with tired skaters. The Dostal/Husso choice barely changes this (both ~.85).
- Projected goals: ANA ~3.4, WPG ~3.2, total ~6.6 (shrunk from a raw ~6.9).

| Market | p (full) | range |
|---|---|---|
| ANA ML (incl. OT/SO) | 0.52 | 0.45–0.58 |
| WPG ML | 0.48 | 0.42–0.55 |
| WPG +1.5 | 0.70 | 0.64–0.76 |
| ANA −1.5 | 0.30 | 0.24–0.36 |
| Over 5.5 goals (incl. OT) | 0.65 | 0.58–0.71 |
| Over 6.5 goals | 0.49 | 0.42–0.56 |
| ANA team total over 3.5 | 0.42 | 0.35–0.49 |

- **Primary forecast:** Over 5.5 total goals, p 0.65 (0.58–0.71).
- **Alternative:** ANA moneyline, p 0.52 (0.45–0.58). This is close to a coin flip.
- Key evidence: ANA's GF/GA of 3.80/3.80, PP 34.7% and sub-.855 goaltending, plus a probable WPG back-to-back. Limitation: no xG/GSAx was observed, the starting goalies are unconfirmed, and the rest status is inferred.

## 3. Buffalo Sabres vs Seattle Kraken
Sabres at Kraken. Starts 2026-12-07T01:00Z.

Facts (E3 ESPN URL above, 23:15Z)
- [F] Records: BUF 13-11-5 (31 points in 29 games, .534, road 8-4-5). SEA 13-12-2 (28 points in 27 games, .519, home 8-6-1). First meeting this season.
- [F] Team per game: BUF GF 3.21, GAA 3.28, PP 16.9%, PK 72.8%. SEA GF 3.15, GAA 3.52, PP 18.1%, PK 67.5%, 24.5 shots for / 29.3 against.
- [F] Goalies listed: SEA Daccord (17 GP, .876), Grubauer (.894, **on IR since 2026-11-28**), Kokko (1 GP). BUF Luukkonen (17 GP, .887), Ellis (10 GP, .873), Lyon (5 GP, .897). **Starters: [U].**
- [F] Injuries: SEA Catton, McMann, Grubauer, McCann on IR. BUF Samuelsson (IR 2026-12-05), Ostlund, Kozak, Grzelcyk on IR.
- [F] Last 5: BUF 3-2 (W 4-0 at CGY dated 12-04, W 6-4 at VAN dated 12-05). SEA 2-3 (L 4-7 at ANA dated 12-05).
- [I] Rest: both teams most likely played on 12-04 local, so neither is on a back-to-back (inferred). BUF are at the end of a four-game western road trip (EDM, CGY, VAN, SEA).

Analysis [I]
- SEA are outshot by ~4.8 per game, have the weakest PK of the four NHL teams (67.5%), and are missing three forwards plus their best-SV% goalie. BUF have slightly better underlying goal numbers and are in better recent form.
- Home ice (~+4 percentage points) and BUF's road-trip fatigue partly offset this.
- Scenarios: BUF ML 0.55 if Luukkonen starts against Daccord, 0.51 if Ellis starts against Daccord, 0.49 if Kokko starts for SEA.
- Projected goals: BUF ~3.3, SEA ~3.0, total ~6.3.

| Market | p (full) | range |
|---|---|---|
| BUF ML (incl. OT/SO) | 0.54 | 0.47–0.60 |
| SEA ML | 0.46 | 0.40–0.53 |
| SEA +1.5 | 0.71 | 0.65–0.77 |
| BUF −1.5 | 0.29 | 0.23–0.35 |
| Over 5.5 goals | 0.62 | 0.55–0.68 |
| Over 6.5 goals | 0.45 | 0.38–0.52 |
| BUF team total over 2.5 | 0.63 | 0.56–0.69 |

- **Primary forecast:** BUF team total over 2.5 goals, p 0.63 (0.56–0.69).
- **Alternative:** BUF moneyline, p 0.54 (0.47–0.60).
- Key evidence: SEA's 67.5% PK and shot deficit, with Grubauer and three forwards on IR. Limitation: starters are unconfirmed, the road-trip fatigue is not quantified, and no xG/GSAx was observed.

## 4. Sacramento Kings vs Denver Nuggets
Kings at Nuggets. Starts 2026-12-07T02:00Z.

Facts (E4 ESPN URL above, 23:15Z)
- [F] Records: SAC 2-19 (road 1-7, last 10 1-9, 5-game losing streak). DEN 11-9 (home 4-4, last 10 5-5, 3-game losing streak).
- [F] Season per game: SAC 106.2 PTS / 119.2 OPP (−13.0), FG 45%, 3P 33%, 16.9 TO. DEN 114.2 / 115.2 (−1.0), FG 48%, 3P 35%, 13.9 TO.
- [F] Last 5: DEN lost at TOR, DET and PHI by 13–16 points (latest dated 12-03). SAC lost all five by 8–19 points (latest at PHX, dated 12-03).
- [F] Injuries (ESPN, 23:15Z): DEN Spencer Jones out. SAC Zach LaVine out, Ben Simmons out.
- [F] ESPN Matchup Predictor: DEN 87.3%. This is a third-party model, not my estimate.
- [U] Nikola Jokić's availability is not listed as out, but I did not verify it on the NBA injury report. DEN's −1.0 margin is unusually weak and could reflect missed games. Pace, offensive/defensive ratings, usage and rotation minutes were **not observed** (only box averages were available).
- [I] Rest: both teams' last game is dated 12-03, so both have ~2–3 days of rest and there is no back-to-back.

Analysis [I]
- Net margins shrunk ~30% toward 0 for the 21- and 20-game samples: SAC −9.1, DEN −0.7. With home court +2.5, the projected DEN margin is about +11 (scenario band +8 to +14). I used a margin SD of 12.5.
- Scenarios: if Jokić plays with normal minutes, margin about +12 to +13. If he is out or limited, about +5 (DEN ML ~0.65).
- Projected total: ~227 ((106.2+115.2)/2 + (114.2+119.2)/2 ≈ 227.4).

| Market | p (full, incl. OT) | range |
|---|---|---|
| DEN ML | 0.82 | 0.74–0.88 |
| SAC ML | 0.18 | 0.12–0.26 |
| DEN −14.5 | 0.40 | 0.32–0.48 |
| SAC +14.5 | 0.60 | 0.52–0.68 |
| DEN −9.5 | 0.55 | 0.47–0.62 |
| Under 230.5 | 0.57 | 0.49–0.64 |

- **Primary forecast:** DEN moneyline, p 0.82 (0.74–0.88).
- **Alternative:** SAC +14.5, p 0.60 (0.52–0.68).
- Key evidence: SAC's −13.0 per-game margin, 1-9 last 10 and LaVine out, against a home DEN side. Limitation: DEN's 3-game skid and −1.0 margin are unexplained, Jokić's status was not verified, and no pace/rating data was used. A high p here does not mean the pick has value.

---

## Disagreements / open questions for markets specialist and reviewer
1. My NBA margin (~+11) may be lower than a market line near DEN −14.5. The ESPN predictor (87.3%) is also above my 0.82. The cause could be Jokić-related form noise in the shrinkage. Please check Jokić's status and whether a −14.5 line is consistent with an 11-point projection.
2. NHL: all goalie starters are unconfirmed. Please re-check the starter reports before T−60 minutes (2026-12-07T00:00Z) and revise E2/E3 using the scenario rows above.
3. E2 WPG back-to-back is inferred from ESPN date stamps. Please confirm with the WPG schedule.
4. UFC: the ESPN event endpoint returned 404. Please confirm the bout status, round count and weigh-in on UFC.com after 2026-12-11.
5. The calibration under-confidence signal was not applied numerically. Reviewer's call.

## Agent
- Role: statistics specialist (Stage 1 of 3). This is the only agent that ran in this stage. The markets specialist and final reviewer have **not** run yet.
- Model: Claude Opus 5.5 (`claude-opus-5-5`), Claude Code.
- Searches done: four ESPN summary API calls, one web search (UFC bout), one page fetch (AgentMMA). No paywalls, logins or geo restrictions were bypassed.
- Gaps: no NHL 5v5 xG/GSAx, no NBA pace/ratings/usage/rotation minutes, unconfirmed goalies, Jokić status unverified, UFC stats from secondary sources only, rest status inferred. Odds were deliberately not used for p, so no prices are reported here ("not observed" for this stage).
