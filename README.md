# 🏀 you-dong-ge-qiu-nba

> OpenClaw Skill · YDGQ NBA Tipster v1.0

**The most comprehensive AI NBA betting analysis skill available today** — covering 9 bet types, all 30 NBA teams + NCAA, and a 15-factor proprietary model built specifically for basketball.

---

**YDGQ** = 你懂个球 (Nǐ Dǒng Gè Qiú)

Three layers of meaning:
- **Literal**: "You know basketball" — yes, with data you actually do
- **Slang**: "You know absolutely nothing" — a brutal reminder that basketball humbles everyone
- **The twist**: The AI doesn't really know either — but data-backed guesses beat blind ones

*The name that mocks the user, mocks itself, and still tries to help.* 🏀

Your mate swears LeBron always covers on the road.
YDGQ checks the rest days, the back-to-back schedule,
the pace matchup, and whether the sharps moved the line —
at machine speed.

---

## Why NBA Needs Its Own Skill

NBA betting has unique dynamics that soccer and NFL skills don't cover:

| | Soccer | NFL | NBA |
|---|---|---|---|
| Rest impact | Minimal | Moderate | **Critical** (back-to-backs) |
| Star impact | Moderate | QB-heavy | **Extreme** (one player = 35% output) |
| Key numbers | None | 3 and 7 | Less critical, pace matters more |
| Load management | None | None | **Common** (DNP/rest) |
| Pace factor | Low | Low | **High** (possessions = scoring) |
| Shooting variance | Low | Low | **High** (3-point variance) |
| Games per season | 38 | 17 | **82** (rich ATS data) |

YDGQ NBA is built from the ground up for these differences — especially the back-to-back rest edge, which is one of the most reliable betting angles in all of sports.

---

## Features

- **Auto-activation** — Triggered by NBA keywords: "spread", "Lakers", "back-to-back", "player props", "LeBron" etc.
- **Full NBA + NCAA coverage** — All 30 NBA teams, March Madness, conference tournaments
- **9 bet types** — Spread (ATS), Moneyline, Over/Under, Player Props, Same-Game Parlay, Teaser, Game Props, Futures, Live betting
- **15-factor analysis** — Rest/fatigue, star player status, pace matchup, advanced metrics (net rating/pace), sharp money
- **Back-to-Back Alert System** — Automatically detects rest disadvantage and flags load management risk
- **3 strategies** — Safe / Balanced / Value parlay
- **Auto result check** — Ask "did I cover?" and Skill checks the final score
- **Bet memory** — Full ATS record with special situation tracking (back-to-back fades, rest advantage)
- **Multi-platform** — WhatsApp, Telegram, Discord, Slack, Feishu and more

---

## Installation

```bash
mkdir -p ~/.openclaw/skills/you-dong-ge-qiu-nba
cp SKILL.md ~/.openclaw/skills/you-dong-ge-qiu-nba/
```

---

## Get Your Free API Keys

### BALLDONTLIE (Required — Free)

Complete NBA data including every player, every game, with decades of historical stats and real-time injury updates.

1. Go to **https://www.balldontlie.io**
2. Click **Sign Up** → verify email
3. Copy your API Key from the dashboard
4. Run:

```bash
openclaw config set ydgq.balldontlie_key YOUR_KEY_HERE
```

---

### The Odds API (Recommended — 500 free requests/month)

NBA odds from DraftKings, FanDuel, BetMGM, Caesars, Bovada and more, with line movement history from mid-2020.

1. Go to **https://the-odds-api.com**
2. Click **Get API Key** — free tier, no credit card
3. Run:

```bash
openclaw config set ydgq.odds_api_key YOUR_KEY_HERE
```

---

## Connect Your Platform

```bash
# Telegram
openclaw config set telegram.token YOUR_BOT_TOKEN

# Feishu / Lark
openclaw plugins install @larksuiteoapi/feishu-openclaw-plugin

# Restart gateway
openclaw gateway restart
```

---

## How to Use

```
give me NBA picks for tonight
Lakers vs Celtics — who covers the spread?
any back-to-back fades tonight?
build me a 3-team parlay, $20
Jokic props tonight — is Over 26.5 worth it?
did I cover last night?
my ATS record this season
```

---

## Legal Notice

NBA sports betting is legal in 38+ US states.

This Skill is an analysis tool only. It does not accept wagers.

**Bet responsibly:**
- US: National Problem Gambling Helpline — 1-800-522-4700
- Canada: ConnexOntario — 1-866-531-2600
- Global: [Gamblers Anonymous](https://www.gamblersanonymous.org)

Minimum legal betting age: 21 in most US states. Not for use by minors.

---

## The YDGQ Family

| Skill | Sport | Markets |
|-------|-------|---------|
| [you-dong-ge-qiu-football-oracle](https://github.com/angryjxg-3377/you-dong-ge-qiu-football-oracle) | ⚽ Soccer (China) | Chinese Sports Lottery |
| [you-dong-ge-qiu-tipster](https://github.com/angryjxg-3377/you-dong-ge-qiu-tipster) | ⚽ Soccer (Global) | International betting |
| [you-dong-ge-qiu-nfl](https://github.com/angryjxg-3377/you-dong-ge-qiu-nfl) | ⚡ NFL + CFB | US football betting |
| **you-dong-ge-qiu-nba** | 🏀 NBA + NCAA | US basketball betting |

---

## License

MIT · Fork freely · PRs welcome

*你懂个球 (Nǐ Dǒng Gè Qiú) — Chinese slang: "You know absolutely nothing about basketball." 🏀*
