# Neon Rush: Reflex Drift

A 60-second arcade game for event booths. Two buttons, one neon night road, and a reaction time you will want to beat.

Original event mini-game for the Cloud9 × JetBrains: Sky's The Limit Hackathon 2026, Category 3.

> **Status:** design complete, development starting. There is no playable build yet.

## The game

The car drives itself through a Japanese port town at night. When a sign lights up:

1. Press the side of the turn.
2. Hold to drift.
3. Release at the exit line.

Fast reactions and clean exits build a combo. Pressing before the signal breaks it. After 60 seconds you see your score and average in-game reaction time.

| Action | Keys |
|---|---|
| Start | `Space` or `Enter` |
| Drift left / right | `←` / `→` or `A` / `D` |
| Touch | Left or right half of the screen |

## Designed for a booth

- About 80 seconds from start to the next player
- Returns to the title screen by itself
- Local leaderboard that needs no Wi-Fi, with a separate page for a second monitor

## Tech

Unity 6000.7.1f1 (6.7 LTS), URP and C#, developed with JetBrains Rider, Junie and JetBrains Air. The primary target is the web, with a macOS build as backup.

Setup and build steps will be added together with the Unity project.

## Documentation

| Document | Contents |
|---|---|
| [Submission plan](docs/SUBMISSION.md) | Requirements, checklist, video outline (English) |
| [Agent rules](AGENTS.md) | Rules for AI coding agents (English) |
| [Research](docs/RESEARCH.md) | Rules, concepts, engines, open-source review (Russian) |
| [Game design](docs/GAME_DESIGN.md) | Mechanics, scoring, scope (Russian) |
| [Architecture](docs/ARCHITECTURE.md) | Modules, diagrams, contracts (Russian) |
| [Tech stack](docs/TECH_STACK.md) | Environment and commands (Russian) |
| [Roadmap](docs/ROADMAP.md) | Daily plan and fallbacks (Russian) |
| [Assets](docs/ASSETS.md) | Sources and licenses (Russian) |
| [Performance](docs/PERFORMANCE.md) | Budgets and measurements (Russian) |
| [Testing](docs/TESTING.md) | Test plan (Russian) |
| [Learning](docs/LEARNING.md) | Learning plan (Russian) |
| [AI workflow](docs/AI_WORKFLOW.md) | How agents are used (Russian) |

## License

[MIT](LICENSE). Third-party assets will keep their own licenses, listed in `THIRD_PARTY_NOTICES.md`.
