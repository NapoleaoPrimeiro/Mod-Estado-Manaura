# How Real Football Works: Rules, Numbers and Season Structure for a Match Simulation

Evidence labels used throughout:
- **[Computed]** = calculated for these notes from open raw data, not quoted from a publication. Two datasets: (a) *StatsBomb open data*, every 2015/16 match in the Premier League, La Liga, Serie A (380 each) and Ligue 1 (377): 1,517 matches and 37,888 shots; (b) *openfootball* results for 2023-24 to 2025-26. Regulation time only.
- **[Snippet]** = read as a search-result extract; the full page could not be opened (network restrictions). Wording is reliable at headline level, but check before quoting verbatim.
- StatsBomb data is ten seasons old. Use it for *shapes* (distance curves, ratios, state effects) and the newer Opta figures for *current levels*.

## What are the rules a game must model (Laws in force, late 2026)?

### Takeaway
The 2026/27 Laws (in force since 1 July 2026) add time-wasting penalties a game can use directly: 5-second countdowns on throw-ins and goal kicks, 10 seconds for a substituted player to leave, and one minute off the pitch after treatment. The goalkeeper 8-second rule (corner to the opponent) remains.

### Cited Findings
**New in 2026/27**
- The edition takes effect 1 July 2026; competitions starting earlier could adopt it sooner [Snippet] — [IFAB law changes](https://www.theifab.com/law-changes/latest/)
- Delayed throw-in: visible five-second countdown; if the ball is not in play at the end, the throw-in goes to the opponents. Delayed goal kick: same countdown; penalty is a corner kick to the opponents [Snippet] — [IFAB law changes PDF, July 2026](https://downloads.theifab.com/downloads/changes-to-the-laws-of-the-game-202627?l=en), [Premier League summary](https://www.premierleague.com/en/news/4688755/whats-new-in-202627-laws-of-the-game)
- Substituted players have 10 seconds to leave. If they overrun, the replacement cannot enter until the first stoppage after one minute of running clock [Snippet] — [IFAB](https://www.theifab.com/law-changes/latest/)
- Players treated on the pitch, or who cause an injury stoppage, must stay off for one minute after the restart, with exceptions [Snippet] — [IFAB](https://www.theifab.com/law-changes/latest/). Reported exceptions include goalkeeper injuries, serious head injuries and cases where the offender was cautioned or sent off [Snippet] — [Rules Delta](https://www.rulesdelta.com/delta/ifab-2025-26-to-2026-27/)
- VAR may now review a red card resulting from a clearly wrong second yellow [Snippet] — [IFAB](https://www.theifab.com/law-changes/latest/). Competitions may also opt to correct a clearly wrong corner award if this causes no delay [Snippet] — [IFAB law changes PDF](https://downloads.theifab.com/downloads/changes-to-the-laws-of-the-game-202627?l=en)
- If advantage is played on a denial of an obvious goal-scoring opportunity (DOGSO) and a goal follows, the caution is no longer given [Snippet] — [Concacaf](https://www.concacaf.com/competitions/concacaf/news/concacaf-confirms-implementation-of-the-ifab-2026-27-laws-of-the-game-amendments)
- Covering the mouth when speaking to an opponent is prohibited, and leaving the pitch in protest at a decision is a sending-off [Snippet] — [IFAB Circular 33](https://downloads.theifab.com/downloads/circular-33?l=en)

**Already in force**
- Goalkeeper holding the ball more than eight seconds: corner to the opponents [Snippet] — [IFAB law changes PDF](https://downloads.theifab.com/downloads/changes-to-the-laws-of-the-game-202627?l=en)
- Up to five substitutes, set by the competition. In top-division and senior international matches each team has three stoppages to make them, plus half-time. Unused substitutes and stoppages carry into extra time, and competition rules may allow one extra substitute there [Snippet, 2025/26 text] — [IFAB Law 3](https://www.theifab.com/laws/latest/the-players/)
- Optional concussion substitute: one per team, outside the normal allowance; the opponent then gets one additional substitution [Snippet] — [IFAB Circular 28](https://downloads.theifab.com/downloads/circular-28?l=en)
- Half-time may not exceed 15 minutes; a short drinks break (about one minute) is allowed at half-time of extra time [Snippet] — [IFAB 2025/26 Laws](https://downloads.theifab.com/downloads/laws-of-the-game-2025-26-single-pages?l=en)

**Time actually played**
- Premier League early 2025-26: ball in play 54.7% of match time. The lowest full season in the previous ten was 55.7% (2022-23). After four matchdays the average was 54 min 21 s [Snippet, partial season] — [Opta Analyst](https://theanalyst.com/articles/premier-league-ball-in-play-are-we-seeing-less-football-2025-26)
- 16.5% of 2025-26 Premier League games had a result-altering goal in second-half stoppage time [Snippet] — [Opta Analyst](https://theanalyst.com/articles/best-premier-league-facts-of-the-2025-26-season-opta)

### Inferences
- A match clock of about 97-100 minutes with 54-56 minutes of live ball is the realistic target. A shortened game should cut dead time first.
- The countdowns suit a small on-screen timer, and make time-wasting a real tactic with a real cost.

### Gaps
- Not retrieved this session, so *general background knowledge to check against the Laws*: 11 a side with a minimum of 7; two 45-minute halves; extra time 2 x 15 minutes; shoot-out of five kicks each, then sudden death; penalty spot 11 m, goal 7.32 x 2.44 m, box 16.5 m deep; two yellows equal a red. Offside means being in the opponents' half, nearer the goal line than both the ball and the second-last opponent, when a team-mate plays the ball, and then becoming involved. No offside directly from a throw-in, goal kick or corner. DOGSO is a red card, normally reduced to yellow in the box when the defender was trying to play the ball and a penalty is given.
- Accidental double touch by a penalty taker is addressed in the current Laws, but the search did not give the consequence.
- Which optional rules (concussion substitutes, corner review) the CBF uses was not found.

## What are typical per-match numbers in professional leagues?

### Takeaway
Target about 2.5-2.8 goals, 24-26 shots, 8-8.5 on target, 10 corners, 22-30 fouls, 4-5 yellows and one penalty every four matches (both teams combined). Brazil differs mainly through stronger home advantage and fewer away goals.

### Cited Findings
**Goals and results by league** [Computed] — [openfootball](https://github.com/openfootball/football.json)

| League, season | Matches | Goals/match | Home goals | Away goals | Home % | Draw % | Away % | 0-0 % | Over 2.5 % |
|---|---|---|---|---|---|---|---|---|---|
| Brazil Série A 2025 | 380 | 2.52 | 1.53 | 1.00 | 50.3 | 26.1 | 23.7 | 7.1 | 46.1 |
| Brazil Série A 2026 (277 of 380 loaded) | 277 | 2.67 | 1.52 | 1.15 | 46.9 | 27.8 | 25.3 | 5.8 | 51.6 |
| Premier League 2024-25 | 380 | 2.93 | 1.51 | 1.42 | 40.8 | 24.5 | 34.7 | 4.2 | 56.6 |
| Premier League 2025-26 | 380 | 2.75 | 1.53 | 1.22 | 42.6 | 27.4 | 30.0 | 7.1 | 55.0 |
| La Liga 2025-26 | 380 | 2.70 | 1.57 | 1.12 | 48.9 | 24.5 | 26.6 | 3.9 | 50.0 |
| Serie A 2025-26 | 380 | 2.43 | 1.28 | 1.15 | 38.9 | 26.1 | 35.0 | 9.5 | 45.8 |
| Bundesliga 2025-26 | 306 | 3.24 | 1.78 | 1.46 | 43.8 | 24.5 | 31.7 | 3.9 | 63.7 |
| Ligue 1 2025-26 (305 of 306) | 305 | 2.83 | 1.59 | 1.24 | 46.2 | 24.3 | 29.5 | 7.5 | 52.8 |
| Big five pooled 2025-26 | 1,751 | 2.77 | 1.54 | 1.23 | 44.0 | 25.4 | 30.6 | - | - |

- Brazil 2025 is independently confirmed: 959 goals, 191 home wins, 99 draws, 90 away wins; most common score 1-0 (53 times) [Snippet] — [zerozero](https://www.zerozero.pt/edicao/brasileirao-serie-a-2025/194851/estatisticas). **Conflict:** Centauro reports 918 goals in 369 matches (2.49), evidently an incomplete count — [Centauro](https://www.centauro.com.br/arena/artigo/futebol/resumo-brasileirao-2025)
- Commonest scores, Brazil 2025: 1-0 (13.9%), 1-1 (12.1%), 2-1 (9.7%), 2-0 (8.7%), 0-0 (7.1%). Premier League 2025-26: 1-1 (12.4%), 2-1 (9.7%), 0-1 (8.2%), 2-0 (7.6%), 0-0 (7.1%) [Computed] — [openfootball](https://github.com/openfootball/football.json)

**Match events, both teams combined, 2015/16** [Computed] — [StatsBomb open data](https://github.com/statsbomb/open-data)

| Per match | Premier League | La Liga | Serie A | Ligue 1 | Pooled |
|---|---|---|---|---|---|
| Shots | 26.1 | 24.1 | 26.3 | 23.4 | 25.0 (SD 5.9) |
| Shots on target | 8.4 | 8.5 | 8.3 | 8.2 | 8.3 |
| xG (StatsBomb) | 2.56 | 2.58 | 2.42 | 2.32 | 2.47 |
| Passes attempted | 970 | 961 | 983 | 993 | 977 (SD 98) |
| Pass completion | 76.6% | 75.8% | 77.4% | 77.0% | 76.7% |
| Corners | 10.8 | 10.1 | 10.4 | 9.5 | 10.2 (SD 3.5) |
| Fouls (StatsBomb definition) | 25.0 | 31.9 | 33.3 | 29.7 | 30.0 (SD 7.2) |
| Yellow cards | 3.2 | 5.5 | 5.1 | 3.9 | 4.4 (SD 2.2) |
| Red cards | 0.16 | 0.29 | 0.34 | 0.31 | 0.27 |
| Offsides | 3.9 | 4.9 | 4.7 | 4.3 | 4.5 |
| Penalties taken | 0.24 | 0.26 | 0.32 | 0.24 | 0.26 |
| Throw-ins | 46 | 46 | 44 | 49 | 46 |
| Goal kicks | 17 | 16 | 18 | 16 | 17 |
| Crosses (completed) | 25 (6.9) | 25 (7.0) | 25 (6.9) | 25 (6.7) | 25 (6.9) |
| Dribbles (completed) | 36 (21) | 38 (21) | 31 (17) | 33 (18) | 34 (19) |
| Substitutions forced by injury | 0.28 | 0.39 | 0.60 | 0.52 | 0.45 |

**Recent Premier League figures**
- 2024/25: about 22.0 fouls and 4.2 yellows per match; 83 penalties in 380 games (0.22 per match) [Snippet] — [Medium season wrap](https://medium.com/sports-things/11-moderately-interesting-statistics-to-wrap-up-the-2024-25-premier-league-season-120609dec459). Another table gives 21.9 fouls, 10.2 corners, 4.33 cards and 3.5 offsides [Snippet] — [PerformanceOdds](https://www.performanceodds.com/league_stats_overall/12325/). Both are secondary sources
- Direct free-kick attempts are down to 0.8 per game, and 21.3% of goals are headers (part-season, page labelled 2026/27) [Snippet] — [Premier League](https://www.premierleague.com/ar/news/4729254/more-comebacks-and-quicker-restarts-five-trends-from-202627-so-far)
- Set-piece goals rose sharply: 80 after 11 matchweeks of 2025/26 against 64 a year earlier [Snippet] — [Premier League](https://www.premierleague.com/en/news/4461547/10-things-we-have-learned-from-first-11-matchweeks-of-2025-26-premier-league-season)

**Brazil**
- 2025 cards: 4.93 per match (2.42 home, 2.52 away) [Snippet, betting site] — [Melhor Aposta Brasil](https://melhorapostabrasil.com/dicas/estatisticas-importantes-para-apostas-no-brasileirao/)
- League-average shot conversion was 9.3% [Snippet, mid-season 2025] — [Flamengo](https://www.flamengo.com.br/noticias/futebol/flamengo-lidera-a-tabela-e-as-estatisticas-do-brasileirao-2025)
- Among 31 leagues studied by CIES, Brazil's Série A had the lowest distance covered per player [Snippet, older study] — [CIES Monthly Report 68](https://football-observatory.com/IMG/sites/mr/mr68/en/)

**Injuries**
- 23.2 injuries per 1,000 match hours at elite European clubs, 2013/14 (club range 9.1-47.9) [Snippet] — [UEFA Elite Club Injury Study](https://www.uefa.com/MultimediaFiles/Download/uefaorg/Medical/02/19/04/32/2190432_DOWNLOAD.pdf). **Conflict:** a meta-analysis cited second-hand gives 36 per 1,000 hours — [secondary citation](https://oaji.net/articles/2023/4752-1705478306.pdf) (attribution to this specific page not confirmed)
- Hamstring injuries, 2001/02-2021/22: 4.99 per 1,000 match hours against 0.52 in training; 24% of all injuries; median lay-off 13 days (IQR 7-22) [Snippet] — [Ekstrand et al.](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9985757/)

**When goals come** [Computed, 2015/16] — [StatsBomb open data](https://github.com/statsbomb/open-data)
- Goals by period: 0-15 min 13.1%, 15-30 14.3%, 30-45+ 16.9%, 45-60 16.4%, 60-75 16.4%, 75-90+ 23.0%. Shots rise the same way, from 13.4% to 21.7%. The third and sixth blocks include stoppage time.

### Inferences
- 22 players x 1.6 h = about 35 player-hours, so 23-36 injuries per 1,000 h gives roughly 0.8-1.3 time-loss injuries per match. That exceeds the 0.45 forced substitutions because many are reported afterwards.
- Possession: use pass share. The dominant side has a median 57% of passes; one match in ten exceeds 67% [Computed] — [StatsBomb open data](https://github.com/statsbomb/open-data).
- Suggested Brazil preset: home 1.53 / away 1.05-1.15 goals, about 5 cards, slower tempo.

### Gaps
- No reliable league-wide 2025 average found for Brazilian shots, fouls, corners, passes, penalties or ball-in-play time. Published figures are for single clubs and conflict.
- StatsBomb and Opta count fouls differently (25.0 against about 22), and Premier League seasons differ. Do not mix them.
- No recent all-league averages for passes or xG; modern top leagues probably complete more passes than the 76.7% above.

## What is the probability of scoring by distance, angle, body part and situation?

### Takeaway
A shot from 11 m with the foot scores about one time in five, from the edge of the box one in 11, from 25 m one in 35 and beyond 30 m one in 100. Long shots are 32-42% of shots but only about 14% of goals, their use has fallen from 48% to under 32% of shots, and their conversion has recently reached a record 5.4%.

### Cited Findings
**Long-shot trend, Premier League (Opta)**
- Share of shots from outside the box: record high 48.2% in 2005/06, record low 31.7% in 2024/25 (part-season), when there were 8.3 such shots per match. Conversion 14.7% inside and 4.2% outside, direct free kicks included [Snippet] — [Premier League](https://premierleague.com/news/4272809)
- 2025-26: 7.8 outside-box shots per game (lowest since 2003-04), scoring 5.4% of the time (highest on record) [Snippet] — [Opta Analyst](https://theanalyst.com/articles/best-premier-league-facts-of-the-2025-26-season-opta)
- Older Opta split (undated): outside box 3.4%, direct free kicks 6.8%, headers 11.1%, central box 16.3%, penalties 80.3% [Snippet] — [Opta Pro Forum deck](https://de.slideshare.net/TheWoolster/woolcock-opta-pro-analytics-forum-with-links)

**Everything below** [Computed, four leagues, 2015/16] — [StatsBomb open data](https://github.com/statsbomb/open-data)

*Foot shots, open play and indirect set plays*

| Distance to goal centre | Shots | Goal % | On target % | Blocked % | Missed/post % |
|---|---|---|---|---|---|
| 0-4 m | 160 | 76.9 | 85 | 3 | 11 |
| 4-6 m | 516 | 44.8 | 61 | 10 | 29 |
| 6-8 m | 936 | 34.9 | 54 | 14 | 31 |
| 8-11 m | 2,319 | 21.6 | 45 | 21 | 34 |
| 11-14 m | 3,514 | 16.1 | 42 | 25 | 32 |
| 14-16.5 m | 3,525 | 11.2 | 38 | 29 | 32 |
| 16.5-20 m | 5,086 | 5.9 | 31 | 33 | 36 |
| 20-23 m | 4,268 | 3.9 | 27 | 34 | 39 |
| 23-26 m | 3,863 | 2.6 | 27 | 33 | 41 |
| 26-30 m | 3,434 | 1.2 | 24 | 28 | 49 |
| 30-35 m | 1,442 | 1.0 | 19 | 23 | 58 |
| 35 m+ | 473 | about 1.3 | 21 | 14 | 65 |

*Headers:* 0-4 m 45.5%, 4-6 m 24.6%, 6-8 m 14.7%, 8-11 m 7.3%, 11-14 m 3.8%, 14-16.5 m 2.1%. Overall 10.7%, 16.1% of shots and 16.9% of goals.

*Angle matters separately (foot, 11-16.5 m).* Visible goal angle under 12 degrees: 2.7%; 12-20: 8.9%; 20-30: 14.7%; 30-45: 19.4%.

*Situations*

| Situation | Share of shots | Goal % | Share of goals (excl. own goals) |
|---|---|---|---|
| Inside box, non-penalty | 57.0% | 14.0 | 78.3% |
| Outside box, no direct free kicks | 37.3% | 3.0 | 11.0% |
| Outside box, with direct free kicks | 42.0% | 3.4 | 14.0% |
| Direct free kick, all | 4.6% | 6.5 | 2.9% |
| Direct free kick 16-20 / 20-24 / 24-28 / 28-32 m | - | 16.0 / 8.4 / 5.7 / 4.1 | small samples (81 / 391 / 687 / 393) |
| Penalty | 1.1% | 75.0 (400 taken) | 7.8% |
| Phase starting from a corner | 16.0% | 8.6 | 13.4% |
| Phase from a free kick (incl. direct) | 20.7% | 9.1 | 18.5% |
| Phase from a throw-in | 17.7% | 8.8 | 15.2% |
| Counter-attack | 4.5% | 15.5 | 6.8% |
| One-on-one with keeper (foot) | 3.2% | 25.8 | 8.2% |

- Corners: 10.2 per match yield 4.0 shots and 0.34 goals, so about one goal per 30 corners including second phases.
- Technique (foot): normal 8.7%, half-volley 9.8%, volley 12.3%, lob 19.3%, overhead 9.1%, backheel 11.8%. These reflect where they are attempted, not intrinsic quality.
- Average flight speed of on-target non-header shots (distance / event duration; coarse, and lower than launch speed): median 86 km/h at 22-28 m and 89 km/h at 28-40 m; 90th percentile 108 km/h.

*Ready-to-use formula* fitted to those shots, with d = metres to goal centre and a = visible goal angle in radians (central shot: a = 2*atan(3.66/d)); P = 1/(1+e^-z):
- Foot: z = -0.845 - 0.1257*d + 1.358*a. Central: 6 m 47%, 11 m 20.5%, 16.5 m 8.9%, 20 m 5.4%, 25 m 2.7%, 30 m 1.4%.
- Header: z = -1.631 - 0.1810*d + 1.224*a. Central: 6 m 20%, 11 m 5.5%.

### Inferences
- A long shot fails in three ways: about 30% blocked, 44% missed or post, 25% on target. Of those on target from outside the box roughly one in eight scored (3.0/25.1). Making long shots *feel* good therefore means more shots that hit the target, force a save or rebound, and are not blocked, with goals still rare.
- If the design wants players to shoot from distance, a realistic ceiling for average conversion is about 5% (2025-26 Premier League). For fun, 8-12% for a well-executed specialist strike (space, good power, strong foot) is a deliberate departure from reality, though close to real close-range free kicks.
- Rising conversion alongside fewer attempts suggests teams now take only the better long shots. Reward space and set-up rather than distance itself.

### Gaps
- StatsBomb distances do not separate knuckleball, curled or dipping shots, so no conversion by spin type was found here (covered by the shot-physics research).
- 75% penalty conversion in 2015/16 is on the low side against the older Opta 80.3%; 76-80% is a reasonable target range.

## How do formations, roles, pressing, lines, counters and fatigue affect play?

### Takeaway
The strongest effects to simulate are score state, red cards, pressure on the passer, pass length, chance quality on counters, and falling high-intensity running late on. Formation effects on running are real but smaller and depend on position.

### Cited Findings
**Quantities from event data** [Computed, 1,517 matches, 2015/16] — [StatsBomb open data](https://github.com/statsbomb/open-data)
- *Possession chain:* 193 possessions per match (both teams), averaging 17 s and 4.7 passes; 11.8% end with a shot and 1.3% with a goal.
- *Possession length:* 0-3 passes 10.3% reach a shot; 4-6 11.1%; 7-9 13.7%; 10+ 18.0%.
- *Where it starts (regular play and counters):* own third 9.2% shot / 1.1% goal; middle third 12.6% / 1.4%; final third 24.5% / 2.3%. High regains more than double the chance of a shot.
- *Pressing:* median PPDA (passes allowed per defensive action) 14.3; middle half of teams 11.4-18.5; most intense 5% below 8.6. Computed with StatsBomb events, so not identical to Opta or Understat PPDA.
- *Pressure on the passer:* completion 78.3% unpressed, 68.3% pressed. Middle third 84.1% to 71.5%. 15.6% of passes are made under pressure.
- *Pass length:* under 10 m 77.7%, 10-20 m 86.6%, 20-30 m 78.0%, over 30 m 51.8%. By zone: own third 73.8%, middle 82.0%, final 67.9%.
- *Score state (equal numbers):* per team per 90 min, leading 10.9 shots and 1.44 goals; level 11.6 and 1.09; trailing 12.9 and 1.11. Trailing teams shoot more, leading teams score more per shot. Partly selection: better teams lead more.
- *Red cards:* a team a man down manages 7.4 shots and 0.74 goals per 90; a man up, 17.5 and 2.28; even, 11.8 and 1.18.
- *First goal:* the first scorer won 69.5%, drew 20.1%, lost 10.4%.

**Published studies**
- A 2026 study finds scoring intensity falls over 30% after a red card, and trailing teams run 10-20% higher [Snippet] — [arXiv 2605.16066](https://arxiv.org/html/2605.16066v1). Another multiplies the opponent's intensity by about 1.44 [Snippet] — [arXiv 2312.04338](https://arxiv.org/html/2312.04338). A third finds a home red raises away scoring 60% and cuts home scoring 17% [Snippet] — [Titman et al.](https://pdfs.semanticscholar.org/9f5b/709623e292004ca029a6d64be12f4f6c488a.pdf). The direction agrees; the sizes conflict
- Liverpool's league-leading 2024-25 PPDA was 9.89; 10-13 is described as ordinary for the Premier League [Snippet, blogs] — [techlawnews](https://www.techlawnews.com/premier-league-lowest-ppda-teams/), [robatdasorvi](https://www.robatdasorvi.com/chapters/football/gegenpressing-explained-why-every-team-copies-it-and-most-get-it-wrong)
- Champions League: centre-backs ran 144 m more high-intensity distance in 3-5-2 than in 4-3-3 [Snippet] — [Science and Medicine in Football](https://www.tandfonline.com/doi/full/10.1080/24733938.2022.2123952)
- Bundesliga 2018/19: centre-backs and full-backs worked hardest in 3-4-3 and 3-5-2; strikers did more high-intensity running in 4-3-3 than in 4-4-2 or 4-5-1 [Snippet] — [PLOS ONE](https://journals.plos.org/plosone/article?id=10.1371%2Fjournal.pone.0265501). A systematic review also finds more running in three-defender shapes, with position-dependent and sometimes small effects [Snippet] — [review](https://www.researchgate.net/publication/360806596_The_influence_of_tactical_formation_on_physical_and_technical_match_performance_in_male_soccer_A_systematic_review)
- High-intensity running falls 14-45% in the last 15 minutes [Snippet] — [Mohr et al.](https://www.researchgate.net/publication/10673250_Match_performance_of_high-standard_soccer_players_with_special_reference_to_development_of_fatigue). In the Premier League the fall was about 20% for wide midfielders, and not significant for attackers [Snippet] — [Bradley et al.](https://www.researchgate.net/publication/23801521_High-intensity_running_in_English_FA_Premier_League_Soccer_Matches)
- Substitutes covered 25% more high-intensity ground in the last 15 minutes than players who started [Snippet] — [Mohr et al.](https://www.academia.edu/20610474/Match_performance_of_high_standard_soccer_players_with_special_reference_to_development_of_fatigue)
- MLS: central midfielders cover the most ground (10.5 km +/- 1.0); full-backs and wide midfielders the most high-speed (about 600 m) and sprint distance (about 225 m) [Snippet] — [PMC12551844](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12551844/)

### Inferences (design proposals, not sourced facts)
- *Press slider:* maps to target PPDA from about 9 (extreme) to 20 (passive). Higher press means more pressed passes (minus 10-13 points of completion) and more high regains, but extra stamina cost and space behind.
- *Line height:* a high line increases offsides won and compresses midfield, but makes counters more dangerous (15.5% against 9.8% conversion in regular play).
- *Mentality by score:* trailing AI raises shot volume about 10-20% and commits players forward; leading AI drops and counters.
- *Red card:* multiply the short-handed side's attack by about 0.6-0.8 and the opponent's by 1.4-1.9. The raw data effect (0.63 and 1.93) overstates the cause because weaker teams get more reds.
- *Stamina:* reduce sprint capacity, not walking or passing, by about 20-30% by minute 90. Fresh substitutes get about +25% late intensity.

### Gaps
- No quantified causal source found for defensive line height or for win rate by formation. Formation should shift positioning and workload, not give a flat bonus.
- No verified elite total-distance range by position was retrieved beyond the MLS figure.

## How are match results modelled statistically?

### Takeaway
Independent Poisson goals with home and away rates already reproduces real result splits to within about a point. Dixon-Coles adds a small low-score correction, Elo is the simplest way to update team strength, and score-dependent or possession-based models suit a live match.

### Cited Findings
- Dixon-Coles: Poisson goals with attack, defence and home terms, plus a parameter rho that adjusts only 0-0, 1-0, 0-1 and 1-1 [Snippet] — [DataFC tutorial](https://urazakgul.github.io/datafc-blog/posts/en/post3/better-predictions-for-football-matches-how-does-the-dixon-coles-model-work.html); R implementation — [goalmodel](https://github.com/opisthokonta/goalmodel)
- Fitted for these notes [Computed] on [openfootball](https://github.com/openfootball/football.json):

| League, season | Home multiplier | rho | SD attack (log) | SD defence (log) |
|---|---|---|---|---|
| Brazil 2025 | 1.53 | +0.02 | 0.23 | 0.25 |
| Premier League 2024-25 | 1.06 | -0.03 | 0.28 | 0.23 |
| Premier League 2025-26 | 1.24 | -0.16 | 0.23 | 0.21 |
| La Liga 2025-26 | 1.40 | -0.01 | 0.28 | 0.16 |
| Serie A 2025-26 | 1.11 | +0.01 | 0.32 | 0.23 |
| Bundesliga 2025-26 | 1.22 | -0.03 | 0.31 | 0.18 |
| Ligue 1 2025-26 | 1.27 | 0.00 | 0.28 | 0.20 |

- Rho ranged from -0.16 to +0.06 across the 11 league-seasons fitted, so one season does not pin it down. Negative rho raises 0-0 and 1-1 and lowers 1-0 and 0-1 (follows from the formula; one search summary stated the opposite).
- Check [Computed]: Poisson with 1.54 / 1.23 gives 44.5% / 25.1% / 30.4%, against the real big-five 2025-26 split of 44.0 / 25.4 / 30.6. With 1.53 / 1.00 it gives 49.6 / 25.7 / 24.7, against Brazil 2025's 50.3 / 26.1 / 23.7.
- World Football Elo: expected result = 1/(10^(-dr/400)+1), adding 100 points for the home team; new = old + K*(W - We). K runs from 20 (friendlies) to 60 (World Cup finals), times 1.5 for a two-goal win, 1.75 for three, 1.75+(N-3)/8 for four or more [Snippet] — [eloratings.net](https://eloratings.net/about)
- ClubElo uses the same formula with a home bonus that adapts by country [Snippet] — [ClubElo](http://clubelo.com/System); K = 20 [Snippet] — [arXiv 2403.07669](https://arxiv.org/pdf/2403.07669)
- Dixon and Robinson (1998) model goals as a birth process whose rates depend on the current score and time [Snippet, described by a later paper] — [arXiv 2312.04338](https://arxiv.org/html/2312.04338)
- Simulating the remaining fixtures 10,000 times gives a distribution of final tables [Snippet] — [R-bloggers](https://www.r-bloggers.com/2026/12/football-league-simulation-in-r-poisson-monte-carlo/)

### Inferences
- **Use two engines with one set of ratings.** (1) Background fixtures: home goals ~ Poisson(exp(mu + home + att_h - def_a)), away goals ~ Poisson(exp(mu + att_a - def_h)), rho about -0.05. Draw team attack and defence from normals with SD of about 0.28 and 0.21. (2) Played match: a possession chain of about 193 possessions, tuned to 11.8% shots, 10% conversion, and the pass and pressure tables above.
- Calibrate by running thousands of AI-v-AI matches and comparing means *and* spreads: goals 2.5-2.8, shots 25 +/- 6, corners 10 +/- 3.5, yellows 4.4 +/- 2.2, draws 25%, 0-0 in 4-9%.
- A strong favourite must still lose sometimes: with Poisson goals, upsets need no extra randomness.

### Gaps
- The original 1997 Dixon-Coles paper was not opened, so no published rho value is quoted.

## How do promotion, relegation, cups, transfers, ageing and youth work, simplified?

### Takeaway
The standard template is a 20-team double round robin (38 matches, 3/1/0 points) with three or four up and down, one knockout cup alongside, two transfer windows, and careers peaking at about 25-28 depending on position. Brazil's 2026 structure has several new features worth copying.

### Cited Findings
**Brazil, 2026**
- Série A: 20 clubs, home and away, 28 January to 2 December 2026, with a World Cup break; bottom four relegated [Snippet] — [Centauro](https://www.centauro.com.br/arena/artigo/futebol/brasileirao-2026), [Correio Braziliense](https://blogs.correiobraziliense.com.br/dribledecorpo/brasileirao-2026-comecara-em-janeiro-entenda-o-novo-calendario-da-cbf/)
- Série B, new in 2026: only the top two go up directly. Third plays sixth and fourth plays fifth over two legs for the other two places. No extra time or penalties: an aggregate tie goes to the better league finisher. Bottom four relegated [Snippet] — [Terra](https://www.terra.com.br/esportes/futebol/brasileiro-serie-b/cbf-divulga-tabela-da-serie-b-2026-com-playoffs-e-sem-penaltis,326151f5600127e8f643c1b50aabd269ot0wcmta.html), [Revista Oeste](https://revistaoeste.com/esporte/playoffs-serie-b-2026-confrontos-datas-mandos-campo/)
- Copa do Brasil grew from 92 to 126 clubs, with Série A clubs entering in the fifth round; state championships were cut from 16 to 11 dates; Série D grew from 64 to 96 clubs [Snippet] — [SBT News](https://sbtnews.sbt.com.br/noticia/esportes/cbf-anuncia-mudancas-no-calendario-do-futebol-nacional), [CBF](https://www.cbf.com.br/a-cbf/noticias/informes-cbf/a/cbf-anuncia-novo-calendario-do-futebol-profissional-masculino)
- Windows: 5 January-3 March and 20 July-11 September [Snippet] — [CBF](https://www.cbf.com.br/a-cbf/noticias/informes/a/cbf-oficializa-datas-do-calendario-do-futebol-do-brasil-profissional-masculino-de-2026). Extra domestic windows were reported for 4-27 March (players from state championships) — [A Tarde](https://atarde.com.br/esportes/cbf-amplia-janela-de-transferencias-nas-series-a-e-b-do-brasileirao-1380627) — and 9-17 July (Série A only) — [Terra](https://www.terra.com.br/esportes/futebol/mercado-da-bola/cbf-abre-janela-extraordinaria-e-antecipa-inscricoes-para-reforcos-nacionais-no-brasileirao,af40440c16877d1988e95c562967cbb6r8auupb6.html) [Snippet]

**England, 2026-27**
- Championship: top two promoted; the play-offs expand from four to six teams (3rd to 8th). Fifth plays eighth and sixth plays seventh, with third and fourth going straight to the semi-finals [Snippet] — [Sky Sports](https://www.skysports.com/football/news/13515549/championship-play-offs-efl-confirms-expansion-from-four-to-six-teams-from-2026-27-season-onwards)
- Three clubs were relegated from the 2025-26 Premier League [Snippet] — [Wikipedia](https://en.wikipedia.org/wiki/2025%E2%80%9326_Premier_League)
- Windows: 15 June-1 September 2026 and 1 January-1 February 2027 [Snippet] — [Premier League](https://www.premierleague.com/en/news/4664145/when-does-summer-2026-premier-league-transfer-window-open-and-close)

**Points targets** [Computed] — [openfootball](https://github.com/openfootball/football.json)
- Champion / 4th / 17th / last: Brazil 2025 79 / 67 / 43 / 17; Premier League 2025-26 85 / 65 / 41 / 20; La Liga 2025-26 94 / 69 / 42 / 29; Serie A 2025-26 87 / 71 / 38 / 18. (From results only, ignoring any points deductions.)

**Ageing**
- Peaks: forwards about 25, defenders about 27, midfielders 25-27 [Snippet] — [Dendir 2016](https://journals.sagepub.com/doi/10.3233/JSA-160021). A Swedish study also finds forwards earliest and goalkeepers latest [Snippet] — [preprint](https://www.ida.liu.se/~patla00/publications/ISACE24-preprint.pdf). Goalkeepers and centre-backs can hold their peak to about 31 [Snippet] — [Frontiers 2019](https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2019.00076/full). Award nominations suggest 27-28 overall, 26-31 by position [Snippet] — [Frontiers 2021](https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2021.661523/full). **Conflict:** a non-peer-reviewed analysis puts strikers latest, at 28.5, and full-backs and wingers at 26 — [Macro-Football](https://macro-football.com/other/aging/)

**Youth**
- CIES defines club-trained as at least three seasons at the club between ages 15 and 21. Such players take 4.9% of minutes in Italy's Serie A (Sept 2025) [Snippet] — [CIES on X](https://x.com/CIES_Football/status/1972595958807675196) — and almost 20% in La Liga (undated) — [CIES](https://football-observatory.com/Minutes-by-club-trained-Athletic-Club-shows-the)
- Nationally eligible under-21s played 2.4% of Premier League minutes, 1.9% in Serie A, 7.8% in Ligue 1 and 17.7% in Australia's A-League in 2025 [Snippet] — [CIES](https://www.cies.ch/research/news/news-detail/article/best-development-leagues-for-young-domestic-players)
- Foreign players take only about a tenth of minutes in Brazil's Série A [Snippet, undated and probably older] — [CIES](https://football-observatory.com/Exclusive-CIES-Football-Observatory-analysis-of)

### Inferences (design proposals)
- *Career curve:* fast growth from 16 to 22, slow growth to the peak, plateau of 2-4 years, then decline that hits pace and stamina first and passing and positioning last. Peak: wingers and full-backs 25-26, forwards 25-27, midfielders 26-27, centre-backs 27-29, goalkeepers 29-31.
- *Youth intake:* one yearly batch of a few 15-17-year-olds with a hidden potential range; most never become starters, matching the small real share of club-trained minutes.
- *Season loop for a Brazil-flavoured game:* short state cup (11 dates), 38-round league, and cup rounds in midweek. Two leagues with four up and four down, plus the 3rd-6th play-off, keeps mid-table meaningful late on.
- *Shorter season option:* 10-12 teams twice (18-22 matches) with two up and two down keeps the shape at playable length.

### Gaps
- Bundesliga relegation play-off rules, UEFA and Premier League home-grown quotas, and squad-size limits were not retrieved.
- **Conflict:** sources disagree on the Série B end date and the exact number of Copa do Brasil clubs (126 in 2026; 128 mentioned for 2027).
- No numeric yearly decline rate for ageing players was extracted.
