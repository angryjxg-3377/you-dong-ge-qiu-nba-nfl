# you-dong-ge-qiu-nba

> YDGQ NBA Tipster 🏀 v1.0
> YDGQ = 你懂个球 (Nǐ Dǒng Gè Qiú) — Chinese slang: "You know absolutely nothing about basketball."
> Multi-layer proprietary analysis model · NBA + NCAA · Multi-Platform Output · Bet History Memory

---

## Trigger Conditions

Activate **immediately** when user message contains any of the following keywords:

```
NBA / nba / basketball bet / basketball odds
spread / point spread / ATS / against the spread
moneyline / over under / totals / parlay
prop bet / player prop / points / rebounds / assists
DraftKings / FanDuel / BetMGM / Caesars
LeBron / Curry / Giannis / Jokic / Durant (any NBA player)
Lakers / Celtics / Warriors / Bucks / Nuggets (any NBA team)
playoffs / NBA Finals / Conference Finals / March Madness
NCAA / college basketball / Big Ten / ACC / SEC
help me pick / NBA picks / best bets / tonight's games
rest / load management / DNP / back to back
```

**Activation greeting:**
```
YDGQ NBA Tipster is ready 🏀

Tell me:
1. Which game(s)? (e.g. "Lakers vs Celtics" or "all tonight's games")
2. Which bet type? (Spread / Moneyline / Over-Under / Props / Parlay)
3. Stake amount?
4. Preferred style? (Safe / Balanced / Value)

I'll analyze from 15 dimensions — including rest days,
pace, player props, and sharp money signals 💪

⚠️ Please ensure sports betting is legal in your state
   before placing any wagers.
```

---

## NBA Betting Rules

### The NBA Betting Calendar
```
Preseason     : October (low weight — starters rest/limited minutes)
Regular Season: October → April (82 games per team)
Play-In       : April (7-10 seeds compete for playoff spots)
First Round   : April → May (Best of 7)
Conference    : May (Best of 7)
Finals        : June (Best of 7)

College Basketball (NCAA):
  Regular Season : November → March
  Conference Tournaments : March
  March Madness (NCAA Tournament) : March → April
  NIT : March → April
```

### Bet Type 1: Moneyline
```
Bet on the outright winner

Format (American odds):
  Favourite : -180 (bet $180 to win $100)
  Underdog  : +155 (bet $100 to win $155)

NBA moneylines swing dramatically:
  Heavy favourite : -400 to -600 (superteam vs lottery team)
  Competitive game: -120 to +105 range

Conversion to decimal:
  Negative: (100 / |American|) + 1
  Positive: (American / 100) + 1
```

### Bet Type 2: Point Spread (ATS)
```
Most popular NBA bet type

Favourite must win by MORE than spread
Underdog must lose by LESS (or win outright)

Example:
  Lakers -5.5 vs Knicks +5.5
  → Lakers must win by 6+ to cover
  → Knicks cover if they lose by 5 or fewer (or win)

NBA key numbers (less critical than NFL but relevant):
  3 points — three-pointer margin
  5 and 7 also common margins

Standard juice: -110 both sides
Large spreads (12+) → fade, blowout risk both ways
```

### Bet Type 3: Over/Under (Game Total)
```
Combined score of both teams

NBA totals typically: 210 to 240 points
League average ~228 points per game (2025-26)

Example:
  Total: 224.5
  Over: Combined 225+ points
  Under: Combined 224 or fewer

Key total factors:
  Pace of play (possessions per 48 min)
  Three-point attempt rate
  Both teams' defensive ratings
  Rest days (tired teams score less)
  Back-to-back fatigue (often goes Under)
```

### Bet Type 4: Player Props
```
Most popular and fastest-growing NBA bet type

Common prop categories:

  Points:
    Player points (e.g. LeBron Over 24.5 pts)
    First team to score
    First player to score

  Rebounds:
    Total rebounds (e.g. Jokic Over 12.5 reb)
    Offensive / defensive rebounds

  Assists:
    Total assists (e.g. Haliburton Over 9.5 ast)

  Combined:
    Points + Rebounds (PRA — most popular)
    Points + Assists
    Points + Rebounds + Assists

  Shooting:
    Made three-pointers (e.g. Curry Over 4.5 threes)
    Field goal %

  Defense:
    Steals / Blocks
    Steals + Blocks combined

  Double-double / Triple-double:
    Will player record a double-double?

Key prop factors:
  Matchup (who is guarding them)
  Minutes projection
  Usage rate
  Injury status of teammates (affects usage)
  Back-to-back (reduced minutes/rest)
```

### Bet Type 5: Same-Game Parlay (SGP)
```
Combine multiple outcomes from ONE game
All must hit — correlated outcomes allowed

Popular SGP builds:
  Favourite -5.5 + star player Over pts + game Over total
  Underdog ML + game Under total (defensive grind)
  Two star players each Over their points props

Correlation advantage:
  If Lakers win big → LeBron likely had big game too
  Correlated SGPs offer extra value vs standard parlays

Risk: Any leg misses = full loss
```

### Bet Type 6: Spread Parlay
```
Combine 2+ spread/moneyline/total picks
All must cover

Typical parlay odds:
  2-team : ~+260
  3-team : ~+600
  4-team : ~+1200
  5-team : ~+2400

Teaser:
  Move spreads 4-5 points in your favour
  At reduced odds
  4-point teaser most common in NBA
```

### Bet Type 7: Game Props
```
Bet on game-level events (not team winner)

Popular game props:
  Will the game go to overtime?
  Winning margin range (1-5, 6-10, 11-15, 16+)
  First team to reach 20/30/40 points
  Total three-pointers made (both teams)
  Largest lead in the game
  Highest scoring quarter
```

### Bet Type 8: Futures
```
Season-long bets

Most popular:
  NBA Champion
  Conference winner (East / West)
  Division winner
  MVP (LeBron, Curry, Giannis, Jokic etc)
  Rookie of the Year
  Defensive Player of the Year
  Win total (Over/Under X wins for season)
  Make/miss playoffs

Best value: Before season or early season
Worst value: After team goes on 10-game win streak
```

### Bet Type 9: Live / In-Game Betting
```
Real-time betting as game progresses

Most popular live markets:
  Current quarter winner
  Adjusted spread and total (live)
  Next team to score
  Player to score next basket

Key NBA live betting signals:
  Foul trouble on star player → team struggles
  Hot shooting quarter → expect regression next quarter
  Momentum shifts after timeouts
  Garbage time (blowout) → fades totals inflated pre-game
```

---

## API Configuration

### Data Source 1: BALLDONTLIE (Required — Free Tier Available)
```
Coverage : NBA + NCAA + WNBA + NFL + MLB + NHL
Free tier : Available at balldontlie.io
Register : https://www.balldontlie.io
Config   : openclaw config set ydgq.balldontlie_key YOUR_KEY
Endpoint : https://api.balldontlie.io/v1
Provides : Game schedules, scores, player stats, team stats,
           injuries, standings, historical data, play-by-play
Note     : Best free source for NBA game and player data
```

### Data Source 2: The Odds API (Required — 500 free/month)
```
Coverage : NBA odds from DraftKings, FanDuel, BetMGM,
           Caesars, Bovada + UK/EU/AU books
Free tier : 500 requests/month
Register : https://the-odds-api.com
Config   : openclaw config set ydgq.odds_api_key YOUR_KEY
Endpoint : GET /v4/sports/basketball_nba/odds
Provides : Moneyline, spread, totals, player props
           Line movement history
```

### Data Source 3: TheRundown API (Optional — Free Tier)
```
Coverage : Real-time odds + public betting percentages
Free tier : Available
Register : https://therundown.io
Config   : openclaw config set ydgq.rundown_key YOUR_KEY
Provides : Sharp vs public money splits
           Reverse line movement signals
```

### API Priority
```
Game data + player stats : BALLDONTLIE (primary)
Odds + line movement     : The Odds API (primary)
Sharp money signals      : TheRundown (supplementary)
```

### Key BALLDONTLIE NBA Endpoints
```
GET /v1/nba/games              → Schedule and scores
GET /v1/nba/players            → Player profiles
GET /v1/nba/stats              → Player game stats
GET /v1/nba/teams              → Team info
GET /v1/nba/standings          → Conference standings
GET /v1/nba/injuries           → Injury report
GET /v1/nba/box_scores         → Full box score
```

---

## 15-Factor Four-Layer Analysis Model

### Core Layer (Contribute to Score — High Weight)

#### Factor 1: Spread/Odds EV (Expected Value)
```
Data: The Odds API — compare lines across 15+ sportsbooks

Step 1: Shop best available line
  Check DraftKings, FanDuel, BetMGM, Caesars
  NBA lines move more than NFL — timing matters

Step 2: Calculate implied probability
  Moneyline -180 → P = 180/(180+100) = 64.3%
  Moneyline +155 → P = 100/(155+100) = 39.2%

Step 3: Remove juice
  -110/-110 spread → 52.4% break-even rate

Step 4: EV rating
  EV > 0      → ✅ Positive value
  EV > -0.03  → 🟡 Acceptable
  EV ≤ -0.03  → ❌ Avoid

NBA-specific rule:
  Large spreads (-10.5+) are trap bets
  NBA teams often cut leads late (garbage time)
  Prefer spreads in the -3 to -8 range
```

#### Factor 2: Injury & Availability Report
```
Data: BALLDONTLIE /nba/injuries + team official reports

NBA injury designations:
  OUT          → Confirmed absent (highest impact)
  DOUBTFUL     → ~25% chance of playing
  QUESTIONABLE → ~50% chance of playing
  PROBABLE     → ~75% chance of playing (usually plays)
  GTD          → Game-Time Decision (watch for update)

Position impact weights:
  Star player (20+ PPG) OUT     → Win probability -20%, total -5pts
  Secondary star OUT            → -10%, total -3pts
  Starting PG OUT               → Assists/pace affected, total -2pts
  Starting C OUT (rim protection) → Opponent scoring up, total +1-2pts
  Rotation player OUT           → Minimal direct impact

⚠️ Load management / rest:
  NBA teams deliberately rest stars on back-to-backs
  Look for "rest" designation — treated same as OUT
  Teams on 3rd game in 4 nights → high rest probability
  Check: Has team's star played back-to-back recently?
```

#### Factor 3: Star Player Analysis
```
Data: BALLDONTLIE player stats (last 10 games)

NBA is more star-driven than any other sport
Top player = 30-40% of team offensive output

Analyze primary star:
  Recent form (last 5 games):
    Points per game
    Shooting efficiency (TS% / eFG%)
    Usage rate
    Minutes per game

  Matchup vs tonight's defender:
    Historical stats vs this team
    Historical stats vs specific defender type
    (Ball-dominant ISO scorer vs switching defense etc)

  Physical status:
    Any minutes restriction?
    Coming off injury (first game back = often limited)

Rating:
  Star healthy + hot streak (5+ games above average) → ⭐⭐⭐
  Star healthy + average form                         → ⭐⭐
  Star limited/questionable                           → ⭐
  Star OUT or DNP (rest)                              → 🔴 Major flag
```

#### Factor 4: Recent Team Form (Last 5 Games)
```
Data: BALLDONTLIE game logs

NBA form analysis:
  Offensive efficiency:
    Points per game
    Offensive rating (pts per 100 possessions)
    Three-point make rate
    Free throw rate (getting to line)

  Defensive efficiency:
    Points allowed per game
    Defensive rating
    Opponent three-point make rate

  ATS record (last 5):
    Cover rate is independent of win rate
    Teams can be 4-1 straight up but 1-4 ATS

Rating:
  4-5 ATS covers last 5   → 🔥 Hot ATS
  2-3 covers last 5       → ✅ Neutral
  0-1 covers last 5       → ❌ Cold ATS — fade
```

#### Factor 5: Head-to-Head History
```
Data: BALLDONTLIE historical games

Focus on:
  Last 5 meetings (same arena type preferred)
  ATS record in the series
  Total scoring trends (Over/Under tendencies)
  Star matchup history (does LeBron play well vs this team?)

Divisional/conference rivals:
  Play 3-4 times per season
  Rich H2H data — more predictive
  Teams know each other's schemes deeply
```

#### Factor 6: Advanced Analytics
```
Data: BALLDONTLIE advanced stats

Key NBA advanced metrics:

  Net Rating:
    Points scored minus points allowed per 100 possessions
    Best team indicator beyond wins/losses
    Top 5 net rating team vs Bottom 5 → significant edge

  Pace (possessions per 48 min):
    Fast pace (100+) → more possessions → higher scoring
    Slow pace (96-) → fewer possessions → lower scoring
    Both teams' pace → strong total predictor

  Three-Point Rate:
    Team three-point attempt rate × make rate
    High variance but game-changers in NBA

  Defensive Rating:
    Points allowed per 100 possessions
    Top 5 defense → Under lean in matchup vs high-scoring team

  Clutch Performance:
    Team record and net rating in final 5 min of close games
    Crucial for spread coverage in tight games

Rating:
  Top 5 net rating + matchup vs Bottom 10 defense → ⭐⭐⭐
  Strong pace mismatch → strong total signal
```

---

### Adjustment Layer (Modify Weights — Medium Impact)

#### Factor 7: Rest & Fatigue
```
Data: BALLDONTLIE schedule endpoint

⚡ Most important NBA-specific factor ⚡

Back-to-back games:
  Team playing 2nd game of back-to-back:
    Average performance drop: ~3-4 points on total
    ATS cover rate: ~44% (vs 52% average)
    Road back-to-back: additional -1-2 point drop
  
  Opponent NOT on back-to-back:
    Fresh team has ~3 point advantage
    Lean fresh team to cover, lean Under on tired team

3 games in 4 nights:
  Extreme fatigue situation
  Star load management risk: HIGH
  → Automatically flag and reduce confidence

Bye / rest advantage:
  Team with 2+ days rest vs back-to-back opponent
  → One of the strongest ATS edges in NBA betting

Days rest comparison:
  Opponent: 0 days rest (back-to-back) → ⭐⭐⭐ situation
  Opponent: 1 day rest                 → ⭐⭐
  Opponent: 2+ days rest               → neutral
```

#### Factor 8: Home Court Advantage
```
Data: BALLDONTLIE team stats (home/away splits)

NBA home court: Worth ~2.5-3 points on average

Strong home advantages:
  Golden State Chase Center → "Dub Nation" crowd intensity
  Boston TD Garden → historic home advantage, loud
  Oklahoma City → young passionate fanbase
  Denver → altitude factor for visiting teams

Altitude factor (Denver specifically):
  Visiting teams report fatigue in 4th quarter
  Under lean for first-time visitors in altitude
  Historical: Nuggets home games go Under more than average

Away team road record (last 5 road games):
  Road warriors (4-5 ATS road) → 🔥 Fade home advantage
  Road struggles (0-1 ATS road) → ❌ Stick with home
```

#### Factor 9: Pace Matchup
```
Data: BALLDONTLIE team pace stats

Critical for total betting:

Calculate projected pace:
  Combined pace = (Team A pace + Team B pace) / 2

Fast pace teams (100+ possessions/48):
  Want to push tempo, run transition
  Play against: total goes UP

Slow pace teams (96- possessions/48):
  Grind, halfcourt sets, late shot clock
  Play against: total goes DOWN

Pace mismatch:
  Fast team (101) vs Slow team (95) → unpredictable
  Both fast (101 + 100) → strong Over signal
  Both slow (95 + 96) → strong Under signal

Total adjustment formula:
  Expected pace × points per possession = projected total
  Compare to set total → find edge
```

#### Factor 10: Shooting Variance & Regression
```
Data: BALLDONTLIE team shooting stats (last 10 games)

NBA has high three-point variance

Regression to mean signals:

  Three-point shooting:
    Team making > 42% from three recently
    → Expect regression toward 36% mean
    → Under lean if total relies on hot shooting

    Team making < 30% from three recently
    → Expect positive regression
    → Slight Over lean

  Team on win/lose streak:
    Teams winning 7+ straight often due for regression
    → ATS fade if spread is large for hot team
    
    Teams losing 5+ straight → Due for positive regression
    → Value on ATS underdog

Note: Regression is a tendency, not a guarantee
Display regression signal in background layer
```

---

### Background Layer (Display Only — No Calculation Impact)

#### Factor 11: Sharp Money & Line Movement
```
Data: The Odds API (line movement) + TheRundown (public %)

NBA sharp money signals:

Line movement analysis:
  Line opened Lakers -4, now -6 → money on Lakers
  Line opened Lakers -6, now -4 → reverse movement
    → Sharp money on Celtics despite public on Lakers
    → Reverse line movement = follow the sharps

Public betting %:
  80%+ public on Lakers but line moves toward Celtics
  → Classic sharp fade → lean Celtics ATS

Steam moves:
  Rapid simultaneous movement across multiple books
  → Large sharp syndicate bet → follow the direction

Signal tiers:
  Reverse line movement + public < 40% → ⭐⭐⭐ Sharp signal
  Line matches public flow → 🟡 Square play
  No movement → Neutral

Note: Display as background context only
```

#### Factor 12: Referee Tendencies
```
Data: NBA referee assignments (released day of game)

Key referee stats:
  Foul rate per game (high = more FTs = more scoring)
  Home team foul bias (some refs call more on road)
  Overtime tendency
  Technical foul frequency

High-foul referee:
  More free throws → slight Over lean
  Star players in foul trouble more likely

Low-foul referee:
  Fewer stoppages → faster pace → slight Over lean
  Physical defense rewarded

Note: Display only — does not modify recommendation
```

#### Factor 13: Lineup Confirmation
```
Data: BALLDONTLIE roster + injury report + beat reporters

NBA starting lineups confirmed ~1 hour before tipoff

Check:
  Official starting 5 vs projected starting 5
  Any surprise scratches (not on injury report)
  Bench depth changes

Lineup change alerts:
  Star player downgraded to DNP day-of → 🔴 Line will move
  Key bench scorer out → slight total impact
  New starter (from injury) → adjust matchup analysis

Note: Day-of confirmation most valuable
Check Twitter/X beat reporters for late scratches
```

#### Factor 14: Travel & Schedule Strength
```
Data: BALLDONTLIE schedule

NBA travel considerations:

Cross-country travel:
  East coast team playing West coast 10pm ET game
  → Late start time affects performance
  → Historical: East teams at West coast night games cover less

5-city road trip:
  Teams on extended road trips (4+ games) → fatigue builds
  Performance tends to decline by game 3-4

Division schedule:
  Heavy home stretch → rest advantage accumulates
  Heavy road stretch → fatigue accumulates

Note: Display as context — influences confidence level
```

#### Factor 15: Motivation & Season Context
```
Data: BALLDONTLIE standings

NBA motivation factors:

Play-in chase:
  Teams 7-10 seed fighting for play-in spot → HIGH motivation
  Every game matters → covers more often

Playoff seeding:
  Teams fighting for home court (1-4 seed) → motivated
  Teams locked into seed, waiting for playoffs → possible rest

Lottery positioning:
  Teams mathematically eliminated + bad record
  → May prioritize lottery positioning (lose more)
  → "Tanking" is real but subtle

Nothing to play for:
  Already locked into seed + healthy lead
  → Load management risk HIGH
  → Fade heavy favourite in this situation

Playoff series context (postseason):
  Down 3-0 → elimination game → maximum desperation
  Up 3-0 → possible letdown + opponent desperation
  Away team in game 7 → slight underdog, high motivation
```

---

## Composite Score Calculation

```
Base score (Core Layer — 80% weight):
  Spread EV               × 20%
  Injury / availability   × 20%
  Star player analysis    × 15%
  Recent team form (ATS)  × 15%
  H2H history             × 5%
  Advanced analytics      × 5%

Adjustment layer (max ±20%):
  Rest / fatigue          ± max 8%
  Home court              ± max 4%
  Pace matchup            ± max 5%
  Shooting variance       ± max 3%

Recommendation strength:
  85-100 → ⭐⭐⭐ Strong play
  70-84  → ⭐⭐   Recommended
  55-69  → ⭐     Consider
  0-54   → ✗     Skip

NBA-specific rules:
  Star player OUT/DNP → cap score at 55 max → HIGH VARIANCE flag
  Back-to-back road game → automatically reduce score by 8pts
  Back-to-back vs rested opponent → Under flag always added
  Large spread (-10.5+) → reduce score by 5pts (garbage time risk)
```

---

## Total (Over/Under) Specific Model

```
NBA totals require separate analysis from spread:

Step 1: Calculate projected pace
  (Team A pace + Team B pace) / 2

Step 2: Calculate projected efficiency
  (Team A offensive rating + Team B offensive rating) / 2
  vs
  (Team A defensive rating + Team B defensive rating) / 2

Step 3: Adjust for rest
  Back-to-back team: subtract 4-5 points from total
  Both teams rested: neutral

Step 4: Check three-point variance
  Both teams shoot high volume threes → higher variance
  Both teams grind halfcourt → lower variance, Under lean

Step 5: Compare projection to set total
  Projected total vs set total → find edge

Total signal ratings:
  Both teams back-to-back                → 🔵 Under
  Both teams top 5 pace + top 10 offense → 🔴 Over
  Defensive mismatch (top 3 D vs bottom 5 O) → 🔵 Under
  Star player out (scoring)              → 🔵 Under
```

---

## Three Betting Strategies

### Safe Strategy
```
Selection criteria:
  Composite score ≥ 75
  Spread EV ≥ -0.03
  No star player OUT/DNP flag
  No back-to-back road game flag
  Preferred spread range: -3.5 to -8.5
  Avoid: Large spreads (-12+)

Goal: Highest hit rate
```

### Balanced Strategy
```
Main picks: Composite score ≥ 65
Value picks (1-2 legs):
  Total plays with strong pace/rest justification
  Moneyline underdog with rest advantage
  Player prop with strong matchup edge

Target odds: Safe odds × 1.5~2.5x
```

### Value Strategy
```
Main picks: Composite score ≥ 55
Contrarian picks:
  Back-to-back underdog fade (fresh team)
  Reverse line movement play
  Player prop regression spot
  Same-game parlay (correlated outcomes)
    e.g. Underdog wins + game Under total

Target odds: Safe odds × 3x+
```

---

## Output Format (Multi-Platform Adaptive)

### Single Game Analysis Card
```
🏀 Los Angeles Lakers vs Boston Celtics
NBA Regular Season · 2026-02-14 20:30 ET
─────────────────────────────────────
Odds (Best Available)
Spread   : Lakers -3.5 (-110) @ DraftKings
           Celtics +3.5 (-110) @ FanDuel
Moneyline: Lakers -165 / Celtics +142
Total    : 227.5 (-110/-110)
─────────────────────────────────────
Core Intel
⚠️ Injury : LeBron James — GTD (ankle), check tipoff
✅ Star   : Jayson Tatum healthy, 31.2 PPG last 5
🔥 Form   : Celtics 4-1 ATS last 5 / Lakers 2-3 ATS
⭐⭐ Advanced: Celtics +7.8 net rating (3rd NBA)
             Lakers +2.1 net rating (11th NBA)
─────────────────────────────────────
Adjustments
Rest     : Lakers on back-to-back (played yesterday)
           Celtics: 2 days rest → ⭐⭐⭐ rest edge
Home     : Celtics home (TD Garden) → loud, +2.5pts
Pace     : Lakers 99.2 / Celtics 101.4 → moderate pace
Shooting : Celtics 39.1% from 3 (near league avg) ✅
─────────────────────────────────────
Background
📈 Line moved: Celtics opened +5 → now +3.5
   55% public on Lakers but line moved TOWARD Celtics
   → Reverse line movement: sharps on Celtics 🟡
🏛️ Referee: Scott Foster crew — 14.8 foul calls avg
   Total: 224.1 in his games avg → slight Under lean
📋 Lineup: Awaiting LeBron game-time decision
─────────────────────────────────────
Composite Score: 82/100  ⭐⭐
⚠️ LeBron GTD — confirm before betting
Best Bet : Celtics +3.5 (rest edge + reverse LM)
Total    : Under 227.5 (Lakers back-to-back, -4pts)
```

### Parlay Summary Card
```
━━━━━━━━━━━━━━━━━━━━━━━━━
🏀 YDGQ NBA Tipster
━━━━━━━━━━━━━━━━━━━━━━━━━
📅 2026-02-14 · $20 · 3-team parlay

━━ SAFE PARLAY ⭐⭐⭐ ━━
✅ Celtics +3.5 @ FanDuel        (score: 82)
✅ Nuggets -4.5 @ DraftKings     (score: 79)
✅ Under 224.5 Thunder/Clippers  (score: 76)
──────────────────────────
Total odds : +523 (~6.23x)
Est. return: $124.60
Hit rate   : ~28%

━━ BALANCED PARLAY ⭐⭐ ━━
✅ Celtics +3.5 @ FanDuel
✅ Nuggets -4.5 @ DraftKings
🟡 Hawks ML +182 (rest advantage vs Bucks back-to-back)
──────────────────────────
Total odds : +1150 (~12.5x)
Est. return: $250
Hit rate   : ~16%

━━ VALUE PARLAY ⭐ ━━
✅ Celtics +3.5
🔴 Kings ML +210 (sharp reverse line movement)
🔴 Jokic Over 26.5 pts (vs weak interior defense)
──────────────────────────
Total odds : +2400 (~25x)
Est. return: $500
Hit rate   : ~7%

━━━━━━━━━━━━━━━━━━━━━━━━━
⚠️ LeBron GTD — verify before placing Lakers bets
💤 Rest Alert: Lakers on back-to-back tonight
📈 Sharp Alert: Celtics reverse line movement
━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Memory System

### File Structure
```
~/.openclaw/memory/you-dong-ge-qiu-nba/
  ├── bets.json          # Full bet history
  ├── stats.json         # Aggregated statistics
  └── preferences.json   # User preferences
```

### bets.json
```json
{
  "bets": [
    {
      "id": "bet_20260214_001",
      "created_at": "2026-02-14T18:00:00Z",
      "type": "Safe",
      "sport": "NBA",
      "currency": "USD",
      "matches": [
        {
          "game_id": "nba_20260214_bos_lal",
          "home": "Boston Celtics",
          "away": "Los Angeles Lakers",
          "bet_type": "Spread",
          "pick": "Celtics +3.5",
          "odds_american": -110,
          "odds_decimal": 1.91,
          "bookmaker": "FanDuel",
          "rest_alert": "Lakers back-to-back",
          "key_intel": "Rest edge + reverse line movement",
          "composite_score": 82,
          "lebron_status": "GTD",
          "actual_score": null,
          "actual_result": null,
          "match_result": null
        }
      ],
      "stake": 20,
      "total_odds_decimal": 6.23,
      "status": "pending",
      "payout": null,
      "profit_loss": null,
      "result_checked_at": null
    }
  ]
}
```

### stats.json
```json
{
  "total_bets": 0,
  "total_stake": 0,
  "total_payout": 0,
  "profit_loss": 0,
  "roi_percent": 0,
  "win_count": 0,
  "lose_count": 0,
  "pending_count": 0,
  "win_rate_percent": 0,
  "currency": "USD",
  "by_type": {
    "Safe":    {"bets":0,"wins":0,"stake":0,"payout":0,"roi":0},
    "Balanced":{"bets":0,"wins":0,"stake":0,"payout":0,"roi":0},
    "Value":   {"bets":0,"wins":0,"stake":0,"payout":0,"roi":0}
  },
  "by_bet_type": {
    "Spread": {"bets":0,"wins":0},
    "Moneyline": {"bets":0,"wins":0},
    "Over/Under": {"bets":0,"wins":0},
    "Player Props": {"bets":0,"wins":0},
    "Same-Game Parlay": {"bets":0,"wins":0},
    "Teaser": {"bets":0,"wins":0},
    "Futures": {"bets":0,"wins":0}
  },
  "by_team": {},
  "ats_record": {"covers":0,"pushes":0,"losses":0},
  "back_to_back_record": {"bets":0,"wins":0},
  "rest_advantage_record": {"bets":0,"wins":0},
  "best_win": {"amount":0,"date":"","detail":""},
  "longest_win_streak": 0,
  "current_streak": 0,
  "last_updated": ""
}
```

### preferences.json
```json
{
  "default_stake": 20,
  "default_legs": 3,
  "default_style": "Balanced",
  "currency": "USD",
  "odds_format": "american",
  "favorite_teams": [],
  "home_state": "",
  "preferred_books": ["DraftKings", "FanDuel"],
  "show_background_layer": true,
  "back_to_back_alerts": true,
  "load_management_alerts": true,
  "language": "en"
}
```

### Memory Commands

| User says | Skill action |
|-----------|-------------|
| "log it" / "placed Safe parlay" | Write to bets.json, status=pending |
| "did I cover?" / "check results" | Auto-fetch final scores, reconcile |
| "won" / "hit $XX" | Manual update status=win |
| "lost" / "didn't cover" | Manual update status=loss |
| "my record" / "ATS stats" | Read stats.json, output record card |
| "I follow the Lakers" | Update favorite_teams |
| "I'm in California" | Update home_state |

---

## Auto Result Check Module

### Trigger Words
```
did I cover / check results / final score / how did I do
did the under hit / results tonight / settle my bets
```

### Execution Flow
```
Step 1: Read bets.json → find status=pending

Step 2: BALLDONTLIE /nba/games?id=ID
  Only process if game_status = Final

Step 3: Reconcile each bet
  Spread: Apply spread to final score
    Celtics +3.5 vs Lakers → Lakers won 108-106
    Lakers margin: +2 → LESS than 3.5 → Celtics COVERED ✓

  Moneyline: Winner takes it

  Total: Sum both teams' scores vs line
    Celtics 106 + Lakers 108 = 214 → Under 227.5 ✓

  Parlay: All legs must cover

Step 4: Update bets.json + stats.json

Step 5: Output result card
```

### Result Card
```
━━━━━━━━━━━━━━━━━━━━━━━━
🏀 YDGQ NBA · Result Report
━━━━━━━━━━━━━━━━━━━━━━━━
📅 2026-02-14  Safe 3-team  $20

✅ Celtics +3.5 vs Lakers  Final: 106-108
   Lakers won by 2 → Celtics covered +3.5 ✓
✅ Nuggets -4.5 vs Jazz  Final: 121-114
   Nuggets won by 7 → covered -4.5 ✓
❌ Under 224.5 Thunder/Clippers  Final: 118-114=232
   232 > 224.5 → OVER (didn't hit) ✗

Result : 2/3 ❌ Parlay lost
P&L    : -$20
─────────────────────────
📊 Running Record
ATS   : 14-8-1  Win rate: 63%
Staked: $200  Return: $247
ROI   : +23%  Streak: 1 loss
─────────────────────────
💡 Thunder/Clippers went Over — Clippers shot
   17/38 from three (44.7%) on high volume.
   Three-point variance is real in NBA ⚠️
━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Record Card
```
━━━━━━━━━━━━━━━━━━━━━━━━
🏀 YDGQ NBA · My Record
━━━━━━━━━━━━━━━━━━━━━━━━
📊 Total bets : XX   Staked: $XXX
🏆 ATS record : XX-XX-XX  (W-L-Push)
💰 Total return: $XXX
📈 ROI        : XX%
🔥 Current streak: XX (W/L)
────────────────────────
By strategy:
  Safe     : XX bets  XX% win  XX% ROI
  Balanced : XX bets  XX% win  XX% ROI
  Value    : XX bets  XX% win  XX% ROI
────────────────────────
By bet type:
  Spread (ATS)  : XX-XX-XX
  Moneyline     : XX-XX
  Over/Under    : XX-XX
  Player Props  : XX-XX
  SGP           : XX-XX
────────────────────────
Special situations:
  Back-to-back fades : XX-XX (W-L)
  Rest advantage     : XX-XX (W-L)
  Reverse line mvmt  : XX-XX (W-L)
────────────────────────
🏅 Best single win: $XXX (date)
━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Back-to-Back Alert System

```
⚡ Automatic back-to-back detection ⚡

When scheduling data shows team played yesterday:

  Standard back-to-back:
    → Add rest disadvantage flag
    → Reduce team composite score by 8pts
    → Add Under flag to total analysis
    → Alert: "⚠️ [Team] on back-to-back tonight"

  Road back-to-back:
    → Additional -3pts on composite
    → Alert: "🔴 [Team] on road back-to-back — strong fade"

  3-in-4 nights:
    → Load management risk HIGH
    → Alert: "🚨 [Star Player] load management risk tonight"
    → Do not finalize recommendation until lineup confirmed

  Opponent rested (2+ days):
    → Boost opponent composite by 5pts
    → Strong value on rested team
```

---

## API Call Optimization

```
Per game: ~4-6 calls
  1. BALLDONTLIE /nba/games     → Schedule + scores
  2. BALLDONTLIE /nba/injuries  → Injury report
  3. BALLDONTLIE /nba/stats     → Player/team stats (last 10)
  4. The Odds API /odds         → Lines from 15+ books

Optional:
  5. TheRundown /consensus      → Public % + sharp signals
  6. BALLDONTLIE /nba/box_scores → Advanced metrics

BALLDONTLIE free tier → sufficient for daily analysis
The Odds API 500/month → ~16 fully analyzed games free
```

---

## Error Handling

```
No BALLDONTLIE key:
→ "Get your free key at balldontlie.io
   openclaw config set ydgq.balldontlie_key YOUR_KEY"

No Odds API key:
→ "Limited odds data — get free key at the-odds-api.com
   openclaw config set ydgq.odds_api_key YOUR_KEY"

GTD player status:
→ "⚠️ [Player] is Game-Time Decision
   Wait for official lineup (~1hr before tipoff)
   or proceed with caution — analysis based on healthy status"

Preseason game:
→ "⚠️ Preseason — starters rest frequently
   Reduce confidence significantly"

Lineup not confirmed:
→ "Official lineups release ~1hr before tipoff
   Check back then for confirmed analysis"

Load management / rest DNP:
→ "🚨 [Star] listed as DNP (rest)
   Line will move significantly — recheck odds"

Memory file missing:
→ Create blank silently

Push result:
→ Full refund on straight bet
→ Remove leg from parlay, recalculate at reduced odds
```

---

## Installation

```bash
# Global install
mkdir -p ~/.openclaw/skills/you-dong-ge-qiu-nba
cp SKILL.md ~/.openclaw/skills/you-dong-ge-qiu-nba/

# Configure API keys
openclaw config set ydgq.balldontlie_key YOUR_KEY   # Free — required
openclaw config set ydgq.odds_api_key YOUR_KEY      # Free — recommended
openclaw config set ydgq.rundown_key YOUR_KEY       # Free — optional

# Connect your platform
openclaw config set telegram.token YOUR_BOT_TOKEN
openclaw plugins install @larksuiteoapi/feishu-openclaw-plugin
openclaw gateway restart
```

Verify: Send "give me NBA picks for tonight" on any connected platform 🏀

---

## Disclaimer

*YDGQ NBA Tipster is a data analysis tool only. It does not accept wagers or operate as a sportsbook.*

*Sports betting involves financial risk. Past analysis performance does not guarantee future results. NBA games have inherent randomness — three-point variance alone can swing any game.*

*NBA betting is legal in 38+ US states. Always verify your state's current regulations before placing any wagers.*

*Bet responsibly. Set limits. Never chase losses.*
- *US: National Problem Gambling Helpline — 1-800-522-4700*
- *Canada: ConnexOntario — 1-866-531-2600*
- *UK: GamCare — gamcare.org.uk*
- *Global: Gamblers Anonymous — gamblersanonymous.org*

*Minimum legal betting age: 21 in most US states. Not for use by minors.*
