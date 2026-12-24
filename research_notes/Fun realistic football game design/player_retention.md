# What keeps people playing a mobile game (single-player offline football)

**Read first, evidence quality:** The session's network settings blocked opening web pages (investgame.net, gamedevreports.substack.com, pocketgamer.biz, research.tilburguniversity.edu, gameanalytics.com all failed). Every finding below was read as a search-result summary or excerpt, not in the full page. Links are to the underlying pages. Confidence tags: **[A]** peer-reviewed or official policy; **[B]** first-party vendor/developer data or statement; **[C]** secondary blog, preprint, or self-selected user reviews. Collected 24 Dec 2026.

## What are current D1/D7/D30 retention benchmarks, especially for sports and management games on Android?

### Takeaway
The median mobile game keeps about 20-22% of players on day 1, just under 4% on day 7 and about 0.7-0.8% on day 30. Top-quartile Android games reach about 25-27% on day 1. No verifiable sports- or management-specific Android benchmark was found, so any "sports average" should be presented as unverified.

### Cited Findings
- [B] GameAnalytics hub, mobile, November 2026: D1 P25/P50/P75/P95 = 12.56% / 20.33% / 28.02% / 40.36%; D7 = 2.01% / 3.78% / 7.00% / 15.81%; D30 median about 0.80%, top quarter 1.80%. All genres. — [GameAnalytics Benchmarks Hub](https://www.gameanalytics.com/benchmarks-hub)
- [B] GameAnalytics 2026 report (full-year 2025 data; 16K+ live mobile games, min. 1k MAU, iOS + Android, 9 regions): median D1 about 22%, D7 just under 4%, D30 0.68-0.79%; top 10% about 40% D1. — [GameDev Reports summary (sponsored post)](https://gamedevreports.substack.com/p/gameanalytics-mobile-and-pc-game); [GameAnalytics report page](https://www.gameanalytics.com/reports/2026-mobile-pc-gaming-benchmarks)
- [C] Platform gap: top-quartile D1 is 31-33% on iOS and 25-27% on Android (attributed to GameAnalytics; seen second-hand only). — [GameDev Reports](https://gamedevreports.substack.com/p/gameanalytics-mobile-gaming-benchmarks)
- [C] **Conflict:** a blog attributes to Adjust a 2025 gaming-app *average* of 27% D1, 13% D7, 8% D14, 5% D30, far above GameAnalytics on D7/D30. — [VoxBooster](https://voxbooster.com/blog/mobile-game-retention-rate-statistics-2026)
- [C] Mintegral (ad network) reported that 75% of India's mobile games have below 3% D30 retention (headline, Sept 2026). — [MediaNews4U](https://www.medianews4u.com/75-of-indias-mobile-games-record-below-3-day-30-retention-mintegral-report/)
- [C] Nearest genre figure: Android racing games D1 about 20.13%, D7 about 4.02%. Not football. — [Asohot](https://www.asohot.com/blog/mobile-game-retention-rate-strategies/)
- [C] **Unusable as is:** one page has rows labelled "Sports" with 25.6% / 14.6% / 6.0% and 19.17% / 3.68% / 0.88% for D1/D7/D30, but platform, year and source could not be established. The two rows differ about sevenfold at D30. — [Spreadcast](https://spreadcast.app/resources/app-retention-benchmarks)

### Inferences
- The GameAnalytics/Adjust gap probably reflects population and method (median across many small games versus an average weighted to larger, paying clients). Neither is "wrong"; pick one source and keep to it.
- Reasonable working targets for a small Android game, not industry standards: D1 20% is typical and 25%+ is good; D7 4% is typical and 7%+ is good; D30 0.8% is typical and 1.8%+ is good. These are the P50 and P75 values above, with D1 lowered for Android.
- For an offline game without analytics, Google Play Console data and reviews may be the only signals. With a few hundred installs, a 2-3 point change in D1 is noise.

### Gaps
- No primary AppsFlyer, Adjust or Sensor Tower table for sports/football/management games on Android was found.
- No retention benchmark for premium or offline-only games was found.

## What does motivation research show about why players stay? What is well evidenced versus popular claim?

### Takeaway
Research supports competence, clear goals, sense of control and suitable challenge as drivers of *enjoyment*. Evidence that they predict *how long or how often* people play is much weaker. The strongest behavioural evidence found is for easing difficulty for players about to quit.

### Cited Findings
**Well supported**
- [A] Large randomised field experiment, free-to-play mobile puzzle game (Ascarza, Netzer, Runge; IJRM 2025): players predicted to churn were given increasingly easy puzzles, versus a randomised holdout. Treated players averaged one more play day and ten more rounds within a month. Purchases of extras within a round fell, but overall spending rose through retention. — [Paper PDF](https://www.ayeletisraeli.com/lab/papers/Ascarza_Netzer_Runge_IJRM25.pdf); [ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S0167811625000060); [Columbia brief](https://business.columbia.edu/research-brief/digital-future/easier-games-more-revenue)
- [A] Flow meta-analysis (Fong, Zaleski & Leach; 28 studies): challenge-skill balance has a *moderate* relationship with flow and a smaller one with intrinsic motivation. Clear goals and sense of control were also robust contributors. — [Institute of Coaching summary](https://instituteofcoaching.org/resources/challenge%E2%80%93skill-balance-and-antecedents-flow-meta-analytic-investigation)
- [A] Rewards meta-analysis (Deci, Koestner & Ryan 1999; 128 studies): expected tangible rewards reduced later free-choice engagement (engagement-contingent d = -0.40, completion-contingent -0.36, performance-contingent -0.28). Positive feedback raised it (d = +0.33). — [PubMed](https://pubmed.ncbi.nlm.nih.gov/10589297/)
- [A] That result is disputed: Cameron and Pierce argued the undermining effect is small, and rewards for low-interest tasks can *raise* motivation. — [Cameron, Banko & Pierce](https://link.springer.com/doi/10.1007/BF03392017)

**Supported, with limits**
- [A] Goal gradient (effort rises near the goal), coffee cards: two bonus stamps cut time to ten purchases from 15.6 to 12.7 days (Kivetz et al. 2006). — [Kivetz et al. PDF](https://home.uchicago.edu/ourminsky/Goal-Gradient_Illusionary_Goal_Progress.pdf)
- [A] ETH Zurich work replicated the goal gradient, but it disappeared under some psychological conditions. — [ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S0022103119306705)
- [C] The related "endowed progress" car-wash result reportedly has no registered replication. — [The Why We Project](https://www.thewhyweproject.com/articles/the-endowed-progress-effect-at-work)

**Popular claim, weaker than usually stated**
- [C, preprint] "All BANG, little buck": repeated self-reports paired with logged play. Need satisfaction was robustly linked to how players feel, but weakly or not at all to subsequent play, session length or return latency. The authors say self-determination accounts may overestimate its role in behaviour. — [Tilburg University](https://research.tilburguniversity.edu/en/publications/all-bang-little-buck-need-related-experiences-are-weakly-linked-w/)
- [A] Tyack and Mekler (2024) criticise games research on self-determination theory for inconsistencies, unfounded claims and underspecified propositions. — [arXiv](https://arxiv.org/html/2405.12639v1)

### Inferences
- *Competence:* make shots feel earned and explain misses ("leaned back", "keeper read it"). Informational praise is safer than handing out currency for everything.
- *Autonomy:* real choices such as club, tactic, transfer and shot type, with visible consequences.
- *Goal gradient:* always show one near goal (next match, points to promotion, one more goal for a record) and one far goal. The show-progress use is honest; faking progress is not.
- *Difficulty:* after repeated losses, offer an easier setting or slightly kinder opponents, and say so. Hidden help can feel scripted, a common football-game complaint. The experiment was in a puzzle game, so transfer to football is an assumption.
- Long-shot "knuckleball" goals plausibly work as rare, skill-based highlights, but no study found tests this. They should be learnable, not random.

### Gaps
- No controlled retention study on football or sports games.
- Fong's exact coefficients were not seen.

## Which features do successful football games use to keep players, and what do players complain about?

### Takeaway
Common hooks are quick matches, a season or career arc, and club or player growth. The clearest complaints are energy limits, ad load, repetition after several seasons, and AI that feels unfair. The Retro Goal and New Star titles are the best models for a small team.

### Cited Findings
- **Retro Goal** [B]: launched in 2021 with a paywall past a limit in career mode. On 8 Feb 2023 the whole career became free and stayed ad-free, with an optional paid "unlimited" version. — [New Star Games](https://www.newstargames.com/post/08-feb-2023-retro-goal-goes-free-to-play); [developer post on X](https://x.com/newstargames/status/1623345830814969856)
- Paid extras include 500 bonus in-game "Bux", a Global Championship tournament, extra difficulty and season-length options; other reports add weather and a Hall of Fame. — [Pocket Gamer](https://www.pocketgamer.com/retro-goal/free-to-play/); [GamingonPhone](https://gamingonphone.com/news/retro-goal-a-retro-style-football-game-goes-free-to-play-on-mobile/)
- Trade press headlined the change as a win for free-to-play; its figures could not be read. — [PocketGamer.biz](https://www.pocketgamer.biz/f2p-scores-a-win-with-retro-goals-monetisation-strategy-changes/)
- **Retro Bowl** (same studio, American football) reached number one in the US charts with zero user-acquisition spend. — [PocketGamer.biz interview](https://www.pocketgamer.biz/interview/77507/new-star-games-simon-read-retro-bowl-making-of/)
- [C] Its defence is automated and only attack is played, credited with fitting short sessions; an unlimited version costs about $1. — [Grokipedia (low reliability)](https://grokipedia.com/page/Retro_Bowl); [Wikipedia](https://en.wikipedia.org/wiki/Retro_Bowl)
- **New Star Soccer** [B]: creator Simon Read called keeping the Android version paid a big mistake; the free iOS version had 30x more downloads. Older (about 2013) but directly on point. — [MCV](https://mcvuk.com/development-news/not-making-new-star-soccer-android-f2p-a-big-mistake/)
- **New Star Manager** [C]: some reviewers say they must buy energy every couple of games, *even after paying to remove ads*. — [App Store](https://apple.co/2L1oLfI)
- **Score! Hero / Hero 2** [C]: the most frequent complaint is energy running out, forcing waits, unskippable ads or payment; some say they uninstalled over it. Keeper and defender AI and poor teammate decisions also recur. Some praise it as a football-themed puzzle game. — [App Store](https://apps.apple.com/za/app/score-hero/id847492141); [JustUseApp reviews](https://justuseapp.com/en/app/1498948092/score-hero-2022/reviews)
- **OSM** [C]: ad frequency is the main complaint; one reviewer says it is not pay-to-win unless you invest heavily, and strategy usually matters more than squad value. — [App Store](https://apps.apple.com/uz/app/id400201466?l=en-gb)
- OSM users have also filed complaints about a disputed match result and uncredited purchases. — [Sikayetvar](https://www.sikayetvar.com/en/online-soccer-manager-osm-us)
- **Football Manager 26 Mobile** [C]: forum complaints cite repetition after a few seasons, midfield roles that play alike, crashes and little new content. Self-selected posters; others were positive. — [SI Community](https://community.sports-interactive.com/forums/topic/599514-fm26-mobile-is-the-worst-fm-mobile-game-ever/); [disappointment thread](https://community.sports-interactive.com/forums/topic/595843-fm-26-mobile-is-a-disappointment/)
- It requires a Netflix membership. — [App Store Japan](https://apps.apple.com/JP/app/id6446123740)
- **Brasfoot** [B/C]: rated about 4.4 from roughly 39-40 thousand Google Play ratings. — [AppBrain](https://www.appbrain.com/app/brasfoot/com.brasfoot.v2020); [Google Play](https://play.google.com/store/apps/details?id=com.brasfoot.v2020&hl=en_US)
- Its core loop is running a club, buying and selling players, choosing tactics and entering competitions; requests include signing free agents, better per-country markets and online play. One older review (Brasfoot 18) says you rarely lose with a strong team. — [Nota do Game](https://notadogame.com/brasfoot/ratings/android?language=pt); [StoreSpy](https://storespy.net/app-profile/android/us/game/brasfoot-18/com.brasfoot.app)

### Inferences
- "No energy, works offline, no forced ads" is a real selling point, because it answers the most repeated complaints directly.
- Copy the Retro Goal structure: complete free career; Pro sells *more ways to play* (tournaments, difficulty, season length, weather, customisation), not relief from annoyance.
- Fight mid-career repetition with changing context: promotion and relegation, ageing squad and youth, board goals, rivalries, new clubs, records.
- Roles and tactics must produce visibly different play. Brasfoot's rating suggests depth and speed can matter more than graphics, though ratings are not retention.

### Gaps
- No usable evidence on Soccer Manager.
- Complaint evidence is mainly iOS and forums, not a systematic Google Play sample; frequency is not quantified.
- No published retention figures for any of these games.

## What onboarding and session length practices reduce early quitting?

### Takeaway
Get players into a match quickly and teach by doing. Long tutorials have little measured benefit in simple or familiar games. A typical mobile session is only about 3 minutes, so a match or meaningful step should fit in that.

### Cited Findings
- [A] Andersen et al. (CHI 2012; 45,000+ players, 8 tutorial designs, 3 games): in the complex game (Foldit) tutorials raised play time by up to 29% and progress by up to 75%. In the two simpler, more conventional games the effect was negligible. The authors say tutorial investment may not be justified where mechanics can be found by experimenting. — [Paper PDF](https://grail.cs.washington.edu/wp-content/uploads/2015/08/andersen2012tio.pdf)
- [B/C] Median session about 3.1-3.5 minutes (2025), or 2.7-3.6 across regions; top 25% about 5.2 minutes; top 1% about 22 minutes. — [GameDev Reports](https://gamedevreports.substack.com/p/gameanalytics-mobile-and-pc-game); [Interactive Catalyst](https://interactive-catalyst.com/blog/mobile-game-retention-benchmarks)
- [C] **Conflict** on daily playtime: a median of about 12 minutes versus about 22 minutes in another post. — [Gamigion](https://www.gamigion.com/2026-mobile-pc-gaming-benchmarks-report-by-gameanalytics/); [AppAgent](https://appagent.com/blog/mobile-game-retention-benchmarks/)
- [B] Cookie Cats A/B test (90,189 players): moving a forced wait gate from level 30 to level 40 *lowered* D7 retention from 19.0% to 18.2%; D1 was 44.8% versus 44.2%. — [Notebook](https://thiagogsdsa.github.io/ab_testing_game); [DataCamp project](https://datacamp.com/projects/184)

### Inferences
- First session: one tap to a playable chance, first goal within about a minute, then one new control at a time (placed shot, power, curl, knuckleball). Shorter prompts beat a manual. The one-minute target is a design judgement, not a sourced number.
- Football rules and basic shooting are familiar, so they need little teaching. Special shots and tactics are the complex parts: give them an optional practice range and hints when first relevant.
- Aim for matches of about 2-4 minutes, instant resume, autosave after every event, and a natural stopping point after each match with the next fixture shown.
- Cookie Cats is often cited as proof that gates help. It compared gate *positions* in one puzzle game with no "no gate" arm, so it does not justify energy timers. The gap is under one point.

### Gaps
- No good data on where players quit in the first session of football games, and no sports-specific session length.

## Which monetization practices hurt retention or trust, how do rewarded ads affect retention, and what should be avoided?

### Takeaway
"Rewarded ads improve retention" is mostly vendor marketing built on self-selected users. The best independent evidence found shows a negative *average* effect on engagement, with moderate use better than heavy use. Keep rewarded ads optional, few and tied to something the player wants; let Pro remove all friction permanently.

### Cited Findings
**Rewarded ads**
- [A-/working paper] Large randomised field experiment (Kim, Chen & Ram): rewarded ads had a *negative* average effect on app engagement, strongly dependent on how much the user wants the reward, with an inverted-U between ad frequency and engagement. — [SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4230559)
- [B] Match-3 test by a Soomla co-founder: doubling exposure to rewarded video doubled ad revenue with negligible retention impact. The author says higher retention among viewers is selection: engaged players watch more. — [GameAnalytics blog](https://gameanalytics.com/?p=5278)
- [B, marketing] Vendor claims that do **not** show causation: Netmarble/AdMob, opted-in users had 3x retention; Tapjoy, 53% D30 among users who watched one video in week one. — [AdMob](https://admob.google.co.in/home/resources/hardcore-gaming-publisher-netmarble-triples-user-retention-with-admob-rewarded-video-ads/); [GamesBeat](https://gamesbeat.com/?p=139366)
- [B, marketing] Unity developer survey: fewer than 1 in 10 developers saw any retention drop after adding rewarded video. Self-reported. — [Unity](https://blog.unity.com/games/new-study-reveals-the-future-of-mobile-game-monetization)

**Forced ads**
- [B] Industry tests report interstitials did not harm retention, though revenue gains were lower than expected in one set. Vendors have an interest. — [PocketGamer.biz](https://www.pocketgamer.biz/what-five-in-game-ad-experiments-taught-us-about-player-behaviour-and-revenue/); [Appodeal](https://appodeal.com/success-stories/20-arpu-retention-strategies-3-successful-games/)
- [A, policy] Google Play bans unexpected full-screen interstitials, including at the start of a level or during play. Explicitly opted-in rewarded ads are exempt. — [Policy](https://support.google.com/googleplay/android-developer/answer/9857753?hl=en); [FAQ](https://support.google.com/googleplay/android-developer/answer/12271244?hl=en-GB)

**Manipulative or legally risky tactics**
- [A, regulator; reported by law firm] EU consumer authorities (CPC Network) issued seven non-binding principles on virtual currency on 21 March 2025, covering clear pricing, pre-contract information and protection of children. They apply to currency bought with real money, not currency only earned in play. — [Linklaters](https://techinsights.linklaters.com/post/102k6t4/game-changer-eu-introduces-consumer-protection-guidance-for-in-game-virtual-curr); [Reed Smith](https://www.reedsmith.com/articles/qas-on-the-eu-consumer-protection-authorities-joint-guidance-paper/)
- The parallel Star Stable action alleged missing real-money prices, time pressure, direct appeals to children and undisclosed paid influencers. — [GamesMarket](https://www.gamesmarket.global/en/business/case-of-star-stable-online-conflict-ahead-eu-commission-and-cpc-set-sights-on-games-industry-1870db4b2004d7d284e1c833a28c1f38)
- [C] Commonly named dark patterns: daily rewards and streaks, pay-to-skip timers, premium currencies hiding prices, limited-time scarcity, guild obligations. Loot-box spending is linked in surveys to problem-gambling severity. — [ORF](https://www.orfonline.org/expert-speak/dark-patterns-online-gaming-and-the-pocket-panopticon)
- An empirical study found denser use of such tactics in mobile games. — [ResearchGate](https://www.researchgate.net/publication/390642492_Dark_Patterns_in_Games_An_Empirical_Study_of_Their_Harmfulness)

### Inferences
- **Do:** rewarded ads only on a clearly labelled button; good placements are after a match (for example doubling match income). Set a low daily cap. Everything must be reachable without ads. If offline, hide the button rather than showing an error.
- **Do:** one Pro purchase with its price in local currency, permanent, restorable, that removes ads *and grants the ad rewards without watching*. New Star Manager complaints show the damage when a buyer still meets a paywall.
- **Avoid:** energy timers, forced interstitials around matches, paid currency, random paid packs, streaks that punish absence, fake countdowns or discounts, near-miss tricks, guilt-worded "no" buttons, paying to undo a loss, and making the match harder to sell help.
- **Acceptable alternative to streaks:** a welcome-back note or challenge that waits for the player.
- Retry-by-ad during a match may break immersion and tempt designers to create failures; test carefully or skip.

### Gaps
- Full text of Kim, Chen & Ram (app type, sample, effect size, peer-review status) was not read; verify before quoting numbers.
- No evidence found on how a one-time Pro purchase affects retention.
- UK CMA and US FTC primary documents were not retrieved. This is not legal advice.
