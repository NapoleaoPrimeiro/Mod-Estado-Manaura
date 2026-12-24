# Make long shots thrilling, keep football believable

People keep playing when they feel they are getting better, always have a clear next goal, and are never punished for playing. For your game, that means quick matches, a full free career with no energy timer, and shots the player controls. My main recommendation is to **keep the club manager game and add 4–6 short "you take the shot" moments per match, with an option to auto-play them**. That is still your decision. All the main shot types can come from one ball model with a few numbers: speed, angle, spin and wobble. One honest warning: **a real knuckleball is not faster than a normal laces shot**. It averaged 25.8 m/s against 28.3 m/s in one lab study ([Asai group](https://www.researchgate.net/figure/a-d-Straight-shot-b-e-knuckling-shot-and-c-f-curve-shot-at-impact-a-b-c_fig3_251716767)). Making it your fastest shot is a good arcade choice, but it is a choice, not realism. So ship two modes: "Realistic" (slower knuckle) and "Arcade" (knuckle at about 122 km/h). In both, long shots should score sometimes, never nearly always.

## How far to trust this report

**The researchers could not open most web pages.** Most linked facts were read as search-result extracts, not full pages. Check a page before you quote its exact number in public.

| Wording used here | What it means |
|---|---|
| A linked claim | Reported by that source, usually read as an extract |
| "Calculated" | Worked out from open match data for this project |
| "Simulated" | Output of a small ball-flight model, not a real measurement |
| "Estimate" | An informed guess with no direct measurement behind it |
| "Suggestion" | A design idea to test with players |

No study was found that tests what keeps people playing *football* games specifically. That part borrows from other games and from player reviews.

## People stay for progress, control and fair treatment

Most players leave any mobile game fast. The middle-of-the-pack game keeps about **20% of players on day 1, 3.8% on day 7 and 0.8% on day 30**. The top quarter reaches 28%, 7% and 1.8% ([GameAnalytics](https://www.gameanalytics.com/benchmarks-hub)). Those cover all game types. No solid football-only Android figure was found, and [another source](https://voxbooster.com/blog/mobile-game-retention-rate-statistics-2026) reports much higher averages, so use one source and stick to it.

| What helps | Evidence | What to do (suggestion) |
|---|---|---|
| Not getting stuck | In a large puzzle-game experiment, easier levels for players about to quit gave one more play day and ten more rounds in a month ([study](https://www.ayeletisraeli.com/lab/papers/Ascarza_Netzer_Runge_IJRM25.pdf)) | After several losses, openly offer an easier setting. Hidden help feels rigged |
| Right challenge, clear goals, control | Moderate link with being "in the zone" ([28-study review](https://instituteofcoaching.org/resources/challenge%E2%80%93skill-balance-and-antecedents-flow-meta-analytic-investigation)) | Show one near goal (win this match) and one far goal (promotion) |
| Praise for skill | Positive feedback raised motivation; expected prizes lowered it ([128-study review](https://pubmed.ncbi.nlm.nih.gov/10589297/)). [Other researchers](https://link.springer.com/doi/10.1007/BF03392017) say the harm from prizes is small | Say "27 m, top corner!" before you hand out coins |
| Short sessions | A typical session lasts about 3 minutes ([GameDev Reports](https://gamedevreports.substack.com/p/gameanalytics-mobile-and-pc-game)) | Matches of 2–4 minutes, autosave, instant resume |
| Learning by doing | Tutorials barely helped in two simple games but did help in a complex one ([study of 45,000+ players](https://grail.cs.washington.edu/wp-content/uploads/2015/08/andersen2012tio.pdf)) | A first shot within a minute, then one new shot at a time |

A caution: feeling good and playing longer are not the same thing. One [preprint](https://research.tilburguniversity.edu/en/publications/all-bang-little-buck-need-related-experiences-are-weakly-linked-w/) found that satisfied players were not much more likely to come back. Fun is necessary, but the career has to give a reason to return.

Player reviews are clear about what pushes people away. *Score! Hero* players complain most about **energy running out** ([App Store](https://apps.apple.com/za/app/score-hero/id847492141)). *OSM* players complain about too many ads ([App Store](https://apps.apple.com/uz/app/id400201466?l=en-gb)). *Football Manager 26 Mobile* posters mention repetition after a few seasons ([SI forum](https://community.sports-interactive.com/forums/topic/599514-fm26-mobile-is-the-worst-fm-mobile-game-ever/)). These are self-selected voices, so they show what hurts, not how many people feel it.

### Ads and Pro: remove friction, never create it

The best model found is *Retro Goal*. Its whole career became free and ad-free, with an optional paid "unlimited" version ([New Star Games](https://www.newstargames.com/post/08-feb-2023-retro-goal-goes-free-to-play)). Do not count on reward videos to bring players back. A [large experiment](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4230559) found they lowered engagement on average, with moderate use better than heavy use.

My suggestion is one clearly labelled button after a match ("watch to double match income"), a low daily limit, and no button at all when offline. Pro should be one permanent purchase that gives those rewards without watching, plus extra ways to play: tournaments, difficulty, season length and weather. Avoid energy timers, paid coins, random paid packs and streaks that punish a day off. Forced full-screen ads at the start of a level or during play also break [Google Play policy](https://support.google.com/googleplay/android-developer/answer/9857753?hl=en).

## Let the manager take the big shots

This is the open decision. Here is how the options compare.

| Option | Good | Bad |
|---|---|---|
| Manager only | Cheapest to build, deep, works at any speed | Every shot type becomes just an animation. The player never *feels* a knuckleball |
| Full match control | Most freedom | Needs passing, defending, AI and many controls on a small screen |
| **Manager + playable shots (recommended)** | Your squad choices create chances, and your skill finishes them | Both halves must be good, and player skill can break the balance |

The designer of *New Star Soccer* and *Retro Goal* lets people play only the attacks, because he finds defending less fun ([Nintendo Life](https://www.nintendolife.com/features/from-retro-bowl-to-retro-goal-how-new-star-games-returned-to-its-grass-roots)). *Retro Goal* averaged 74 on [OpenCritic](https://opencritic.com/game/14031/b), from only four reviews. The same studio's *New Star Manager* scored 58 on [Metacritic](https://legacy.prod.metacritic.com/game/switch/new-star-manager), also from four. So the mix can work, but it is not automatically a hit.

You also asked for people to *enjoy shooting from far*. That needs a finger on the ball, so manager-only does not fully deliver it. Three rules protect the manager side (suggestions). Player ratings limit power, accuracy and which shots are unlocked. Tactics decide how many moments you get and what kind. "Auto-play" gives fair average results, so nobody is forced to shoot.

A quick balance check: give five moments, two near 11 m, one at the box edge and two from long range. With the Arcade averages later in this report, that is about 0.8 goals. The match engine adds about 0.6 from the team's other shots, which lands near a normal 1.4 per team.

**Test before you commit.** Build only the shot screen first. If people keep taking shots with no career attached, add it. If they do not, stay manager-only and use the catalogue for match animations.

## Real football is low-scoring and full of failed attacks

The basics are general knowledge, to check against the Laws: 11 players a side, two 45-minute halves, 3 points for a win and 1 for a draw. A player is offside if they are in the opponents' half, nearer the goal line than both the ball and the second-last opponent when the ball is played to them, and then get involved. There is no offside directly from a throw-in, goal kick or corner.

Behind that, a match is about 193 possessions, and **only 12% end in a shot** (calculated from 1,517 league matches in 2015/16, [StatsBomb open data](https://github.com/statsbomb/open-data)). Tactics matter because they change that figure. Winning the ball in the final third led to a shot 24.5% of the time, against 9.2% when starting from your own third. That is the reason teams press high. The price is tired legs and space behind.

| Per match, both teams | Aim for | Basis |
|---|---|---|
| Goals | 2.5–2.8 (Germany is higher, 3.2) | Calculated, [2025–26 results](https://github.com/openfootball/football.json) |
| Home win / draw / away win | 44% / 25% / 31% | Calculated, five big European leagues 2025–26 |
| Same, Brazil Série A 2025 | 50% / 26% / 24% | Calculated, stronger home advantage |
| Shots / on target | 25 / 8 | Calculated, 2015/16 |
| Corners | 10 | Calculated, 2015/16 |
| Fouls / yellow cards | 22–30 / 4–5 | Leagues and data companies count differently |
| Penalties | 1 every 4 matches | Calculated, 2015/16 |
| Pass success | 77%, or 68% under pressure | Calculated; probably higher in top leagues today |

Other effects worth building in: teams a man down scored about 0.74 goals per 90 minutes against 1.18 with equal numbers, though weaker teams also get more red cards. Losing teams shoot more. The first scorer won 69.5% of the time (all calculated from the same data). Sprinting drops late in matches, so substitutes should feel fresh ([Mohr et al.](https://www.researchgate.net/publication/10673250_Match_performance_of_high-standard_soccer_players_with_special_reference_to_development_of_fatigue)).

The newest rules make good small features. In 2026/27, a slow throw-in goes to the other team and a slow goal kick becomes a corner, both after a visible five-second countdown ([IFAB](https://downloads.theifab.com/downloads/changes-to-the-laws-of-the-game-202627?l=en)). A keeper who holds the ball longer than eight seconds also gives away a corner.

For the career, use 20 teams, 38 matches, promotion and relegation, and one cup. Offer a 10–12 team short season for phones (suggestion). Brazil's 2026 Série B sends two teams up directly and has 3rd–6th play for the other two places ([Terra](https://www.terra.com.br/esportes/futebol/brasileiro-serie-b/cbf-divulga-tabela-da-serie-b-2026-com-playoffs-e-sem-penaltis,326151f5600127e8f643c1b50aabd269ot0wcmta.html)). That keeps mid-table seasons alive, so it is worth copying.

## Long shots score 2–5%, so sell the drama

Different sources give different rates because they count different things.

| Where and when | Long shots scored | What is counted |
|---|---|---|
| World Cup 2022 | 2.3% (12 of 532) | One short tournament, [secondary site](https://socceranalytics.net/articles/long-shots-vs-inside-the-box-world-cup.html) |
| Four leagues, 2015/16 | 3.0% | Outside the box, **no** direct free kicks (calculated) |
| Same data | 3.4% | Outside the box, **with** direct free kicks (calculated) |
| Premier League 2024/25, part-season | 4.2% | With direct free kicks ([Premier League](https://premierleague.com/news/4272809)) |
| Premier League 2025–26 | 5.4%, highest on record | Extract does not say if free kicks count ([Opta](https://theanalyst.com/articles/best-premier-league-facts-of-the-2025-26-season-opta)) |

These mostly fit together. Twelve goals is a tiny sample: the World Cup rate could be anywhere from about 1.3% to 3.9% by luck alone (calculated), so it does not contradict the 3.0–3.4%. The Premier League rise looks real. Teams there now take fewer long shots, probably only the better ones. **Use the 2015/16 data for the shape by distance and 5% as the top of "realistic".**

| Distance, central, with the foot | Real average (calculated) | Arcade average (suggestion) | Arcade, clean hit with space (suggestion) |
|---|---|---|---|
| 11 m | 20% | 25% | 35% |
| 16.5 m (box edge) | 9% | 13% | 20% |
| 20 m | 5% | 9% | 14% |
| 25 m | 3% | 6% | 10% |
| 30 m | 1–2% | 3% | 6% |

Keep the numbers falling with distance. If far shots beat close ones, nobody builds an attack. EA has met the opposite problem too: it cut trivela accuracy by up to 30% in FIFA 23 after players called it overpowered ([CharlieIntel](https://charlieintel.com/fifa-23-update-4-nerfs-toxic-trivela-shot-full-patch-notes/210924)), then [boosted long-range power shots](https://www.ea.com/games/ea-sports-fc/fc-26/news/pitch-notes-fc26-title-update-1-5-0) in FC 26. My reading is that players hate certainty more than power.

At 5–10%, most long shots still fail, so the miss must be fun too. In real play about 30% are blocked, 44% miss or hit the post and 25% are on target (calculated). In Arcade, cut the blocks and add fingertip saves, spilled rebounds, corners and loud post hits (suggestion).

### Why distance needs movement, not only power

A keeper needs at least 0.6 s to dive to a side and up to 1.0 s for a top corner ([penalty review](https://link.springer.com/article/10.1007/s12662-018-0506-3)). A straight 108 km/h shot takes 0.6 s from 16.5 m, 0.75 s from 20 m and about 1.0 s from 25 m (simulated). So from 25 m a good keeper can reach almost everything unless the ball moves or he sees it late. Curl helps for a real reason: expert keepers move toward where the ball is *first heading*, not where it will bend ([Dessing & Craig](https://pmc.ncbi.nlm.nih.gov/articles/PMC2950839)).

Build it the same way. Let your keeper follow the ball's current direction with a 0.15–0.20 s delay (estimate). Curl, dip and wobble then beat him in plain sight, with no hidden dice.

## The full shot catalogue

These are starting values for a skilled professional. "Measured" means the default is close to lab results for that kick. "Estimate" means no good speed data was found. Aim error is my suggestion: how far a typical hit lands from the target at 20 m, or at the shot's normal range if shorter.

| Shot | Use it when | Speed km/h: default (range) | Launch angle | Spin, turns per second | Aim error | Basis |
|---|---|---|---|---|---|---|
| **Laces drive** | Clear sight, 16–30 m | 108 (97–122) | 5–16° | Back 4 | 1.0 m | Measured |
| **Low driven** | Across the keeper, wet pitch | 104 (90–115) | 0–4° skids; up to 9° | 0–2 | 0.9 m | Estimate |
| **Placed side-foot** | Inside the box, one-on-one | 79 (58–94) | 0–10° | Side 0–3 | 0.4 m | Estimate for match use |
| **Finesse / inside curl** | Box edge, far post | 90 (79–101) | 10–20° | Side 7 | 0.7 m | Measured |
| **Trivela (outside foot)** | Strong foot, awkward angle | 94 (79–104) | 6–16° | Side 6, opposite way | 1.0 m | Estimate |
| **Knuckleball, Realistic** | Central, 22–35 m | 101 (90–115) | 10–18° | Under 0.7 | 1.3 m + wobble | Slightly above lab average |
| **Knuckleball, Arcade** | Central, 22–35 m | **122 (up to 130)** | 10–15° | Under 0.7 | 1.2 m + wobble | Gameplay choice |
| **Dipping shot** | Over a wall, keeper off his line | 97 (86–108) | 14–22° | Top 6 | 1.1 m | Estimate |
| **Chip / lob** | Keeper off his line | 58 (47–65) | 35–55° | Back 4 | 0.8 m | Estimate |
| **Panenka** | Penalty, keeper dives early | 45 (40–47) | 25–35° | Back 2 | 0.3 m | Estimate |
| **Volley** | Ball in the air | 104 (86–119) | 0–15° | Top 2 | 1.5 m | Estimate |
| **Half-volley** | Just after the bounce | 101 (86–119) | 3–18° | Top 2 | 1.3 m | Estimate |
| **First-time shot** | Cut-back, no control touch | 90% of the chosen shot | Same | Same | ×1.3 | Estimate |
| **Toe poke** | Crowded box, no room to swing | 83 (65–97) | 0–12° | Small, random | 1.2 m | Estimate |
| **Bicycle kick** | High cross behind the body | 68 (50–86) | −10 to 10° | 0–4 | 1.8 m | Estimate |
| **Scorpion kick** | Ball behind you, showpiece | 43 (29–54) | 0–30° | 0–3 | 2.0 m | Estimate |
| **Rabona** | Ball on the wrong foot | 68 (54–83) | 8–25° | Side 5 | 1.4 m | Estimate |
| **Backheel** | Very close, surprise | 36 (22–47) | 0–5° | 0–2 | 0.8 m | Estimate |
| **Power header** | Cross inside 11 m | 54 (43–65) | −20 to 0° | 0 | 0.9 m | Estimate |
| **Glancing header** | Near post | 75% of the cross speed | 0–10° | Side 2 | 1.0 m | Estimate |
| **Looping header** | Keeper committed | 36 (29–43) | 30–50° | Back 1 | 1.0 m | Estimate |
| **Diving header** | Low cross | 58 (43–72) | −5 to 5° | 0 | 1.2 m | Estimate |

Set pieces reuse the same shots.

| Set piece | Values |
|---|---|
| Free kick | Curl at 94 km/h with 8 turns per second, or dipping, knuckle, driven, or low under a jumping wall |
| Placed penalty | 76 km/h (65–86) |
| Power penalty | 108 km/h (101–119), with more misses |
| Stutter penalty | Placed values, but you may change side once, late |
| Olimpico (goal straight from a corner) | About 90 km/h, 25° and 9 turns per second of side spin. In simulation this bends about 9 m and comes in low |

Real penalties score about 75–80% of the time. The 75% is calculated from 2015/16; an older [Opta figure](https://de.slideshare.net/TheWoolster/woolcock-opta-pro-analytics-forum-with-links) is 80.3%.

Two safety limits. Do not use the famous 210 km/h Ronny Heberson shot as a real maximum. It is repeated by lists such as [this one](https://whatculture.com/sport/10-hardest-football-shots-ever-registered?page=11), but no original measurement was found. Harry Kane's tracked **128 km/h** led the Bundesliga in 2025/26 when that page was published ([Bundesliga](https://www.bundesliga.com/de/bundesliga/news/shot-speed-top-5-kane-adeyemi-bakayoko-gnabry-coufal-35130)), so 130 km/h is a sensible top speed.

### The knuckleball recipe

Real knuckleballs barely spin, so air pushes them around unevenly. They drift by **about 0.2 m, one ball width** ([Darbois Texier et al.](https://orbi.uliege.be/handle/2268/173917)). They are hard to read, which is likely why they *feel* so fast; that last link is my inference.

| Setting | Realistic | Arcade |
|---|---|---|
| Speed | 0.93 × the player's laces speed | 1.13 × laces speed, capped at 130 km/h. Cap laces at 115 so the knuckle stays fastest |
| Time from 25 m, high shot (simulated) | 1.07 s | 0.86 s (laces drive: 1.00 s) |
| Sideways push | 1–2 newtons, 2 cycles per second | 4 newtons, 2 cycles per second |
| Drift at 25 m (simulated) | 0.1–0.2 m on average, 0.3 m at most | 0.4 m on average, 0.6 m at most |
| Direction | Random, saved with the shot for replays | Same |
| Mistimed hit | Gains 2–3 turns of spin and becomes an easier normal shot | Same |

One trap for the coder: if the wobble only starts in the last 40% of the flight, it needs about **twice the push** for the same drift, so roughly 8 newtons in Arcade (simulated). Late wobble is more exciting, but start with smooth full-flight wobble because it is easier to tune.

Keep it special and fair (suggestions). A player must unlock it. It needs a longer run-up that defenders can block. It needs the right power zone, such as 75–90% of the bar. *eFootball* is reported to use a similar idea, with a skill plus a 50–65% power zone ([efootballlab](https://efootballlab.com/skills/knuckle-shot)). Do not let the player bend it after the kick.

### One finger can hit all of them

*New Star Soccer* shows the way: drag to set aim and power, then tap the spot on a big ball where you strike it ([148Apps](https://148apps.com/reviews/star-soccer-review)). It suits touch and mouse equally. My suggested map follows.

| Input | Shot |
|---|---|
| Tap centre | Laces drive; gentle power gives a placed shot |
| Tap centre in the marked power zone | Knuckleball, if unlocked |
| Tap left or right side | Finesse or trivela, depending on the foot |
| Tap low | Chip; Panenka on a penalty |
| Tap high | Low driven |
| Tap high, then swipe up | Dipping shot |
| Ball height and body position decide | Volley, half-volley, bicycle, scorpion, headers |
| "Trick" button, only when it fits | Rabona, backheel, toe poke |

### Make contact feel heavy

In a 3,018-person test, both **no effects and extreme effects made the game worse** than moderate ones ([summary](https://improbable.com/tag/rpg/)). A study of action games points to a tiny freeze on impact, matching sound and camera control as what sells a hit ([arXiv](https://arxiv.org/abs/2208.06155v3)). Neither tested football.

Start with a 40–80 ms freeze on power and knuckle shots, a deep thump, a trail and a small camera push. Save slow motion and the biggest crowd roar for long-range goals, and show distance and km/h on screen. Always include an off switch for shake and flashes, as [Xbox guidelines](https://learn.microsoft.com/en-us/gaming/accessibility/xbox-accessibility-guidelines/117) advise for shake.

## Numbers for whoever codes the ball

The model tracks ground position and height separately. Draw the shadow at the ground position and the ball above it. The bigger the gap, the higher the ball. Show curl as a bent trail, and show a knuckle as a ball that hardly rotates.

| Setting | Start value | Basis |
|---|---|---|
| Ball mass / radius | 0.43 kg / 0.11 m | Middle of [Law 2](https://www.thefa.com/-/media/files/thefaportal/governance-docs/laws-of-the-game/2025-26/law-2---the-ball.ashx) |
| Goal | 7.32 × 2.44 m | Standard size |
| Air drag | About 0.20 when fast, 0.47 when slow, changing near 15 m/s | Fitted to studies that disagree |
| Curl force | Rises with spin, levels off at 0.30 | Fitted; [Carré et al.](https://eprints.whiterose.ac.uk/11156/1/paper_2.pdf) report about 0.26 |
| Upward speed kept per bounce | 0.60 | From turf test ranges |
| Forward speed kept per bounce | 0.75 dry, 0.85 wet | Estimate |
| Rolling slowdown | 0.7 m/s² fast pitch, 1.5 slow pitch | Estimate |

```
// x forward, y sideways, z height; spin w in rad/s (1 turn/s = 6.28)
Sp = R*|w| / |v|
Cd = 0.20 + 0.27/(1 + exp((|v|-15)/1.2)) + 0.25*Sp
CL = 0.30*(1 - exp(-Sp/0.15))
k  = 0.5*1.2*0.038/0.43
a  = gravity - k*Cd*|v|*v + k*CL*|v|^2*unit(w x v) + knuckle_push/0.43
knuckle_push = A*sin(2*pi*f*t + random_phase)   // sideways, plus a smaller vertical one
```

Update at least 120 times per second and check the whole path between steps, or fast shots will pass through posts. Let the code find the launch angle from where the player aims, then add the aim error. In simulation, a finesse shot at 90 km/h with 7 turns per second ends about 2.6 m away from its starting line after 20 m. If that looks silly, lower the curl force by 20%.

Run thousands of computer-only matches, log goals by shot type and distance, and compare them with the tables above. For matches you do not show, random goals around a home average of 1.54 and an away average of 1.23 gave 44.5% / 25.1% / 30.4%, almost the same as real big-five results (calculated).

## Conclusion

Realism and fun pull against each other in only a few places: how often long shots score, how much the knuckle wobbles, and how fast it flies. Put those in one small settings file, and "Realistic" and "Arcade" become two sets of numbers in one game, not two games. Keep everything else, such as scorelines, keeper reach and tired legs, honest in both.

The riskiest unknown is not physics. It is whether *your* players want to take the shots themselves. A rough shot screen with three shots (laces, finesse, knuckle), one keeper and good sound will answer that before you spend months on the career. Watch whether people press "again" from 25 m after a miss. If they do, you have your game.
