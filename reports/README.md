# IMD PICKS research — Stage 1 (statistics specialist)

Question: statistical win/total probabilities, before looking at odds, for 4 events (UFC Padilla–Hooper, WPG@ANA, BUF@SEA, SAC@DEN), with one primary forecast and one alternative per event.
Deliverable: `reports/specialist-stats.md` (also copied to `artifacts/specialist-stats.md`).
Limits: the data are a 2026-12-06T23:15Z snapshot. There is no odds, EV or tiering in this stage. Goalies and Jokić status are unconfirmed, the ESPN UFC feed returned 404, and no advanced metrics (xG/GSAx, pace/ratings) were observed. Nothing here guarantees any outcome.

# Stage 2 (markets specialist)

Question: price the Stage 1 forecasts (DraftKings via ESPN feeds, one book, 2026-12-06 ~23:19Z), compute implied/no-vig/EV and apply the request's tiers.
Deliverable: `reports/specialist-markets.md` (also copied to `artifacts/specialist-markets.md`).
Limits: one book only. No props, team totals or UFC method prices were observed. NHL goalies are projected, not confirmed. Jokić's status was not verified. EV uses a 50/50 blend of Stage 1 p and the market's no-vig p. The final reviewer has not run. Nothing here guarantees any outcome.
