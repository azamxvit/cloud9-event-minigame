# Submission plan

Cloud9 x JetBrains: Sky's The Limit Hackathon 2026, **Category 3: Event Mini Game**.

- **Deadline:** January 12, 2027, 11:00 am Pacific Time (19:00 UTC; January 13, 00:00 at UTC+5).
- **Our target:** submit on January 11. January 12 is buffer only, with a personal cutoff at 18:00 UTC+5.
- **Sources:** [official rules](https://cloud9.devpost.com/rules), [submission specifics](https://cloud9.devpost.com/details/submission-specifics). Re-read both on January 10, because the rules can change.

## Checklist

### Eligibility and account
- [ ] Of legal age and not resident in an excluded territory (rules, section 3)
- [ ] Registered with "Join Hackathon"; draft submission created early

### Repository
- [ ] Public, with all source, assets and run instructions
- [ ] MIT license visible in the GitHub "About" section
- [ ] `THIRD_PARTY_NOTICES.md` covers every asset and package copy
- [ ] `.idea/` and any `.junie/` or `.air/` folders committed and checked for secrets
- [ ] A clean clone opens and builds

### Working project
- [ ] Web build opens in a clean browser profile without a login
- [ ] macOS build is available as a download
- [ ] Both stay free and online until judging ends on February 3, 2027
- [ ] Complete loop shown: start, play, score screen, clean reset

### Video
- [ ] Shorter than 3:00, public on YouTube, in English or with English subtitles
- [ ] Real gameplay on the target device
- [ ] No third-party trademarks; music is CC0

### Texts, all in English
- [ ] Project description
- [ ] Methodology write-up
- [ ] JetBrains tooling explanation
- [ ] Bonus prize: direct URL to `AI_SHOWCASE.md`

## How the game answers each criterion

All five criteria carry equal weight. Ties are broken in this order.

| Criterion | Evidence to show |
|---|---|
| Technological Implementation | Tested pure C# core, Rider debugging and tests, Junie and Air sessions linked to commits |
| Design | One polished loop, attract mode, automatic reset, consistent night-town look |
| Potential Impact | Playtest numbers: time to understand, voluntary replays, rounds per hour |
| Quality of the Idea | A reaction test disguised as a drift run |
| Presentation | Gameplay in the first 5 seconds, problem and audience stated plainly |

## Video outline (target 2:20)

| Time | Shot |
|---|---|
| 0:00–0:10 | Best drift chain, no talking |
| 0:10–0:30 | Problem: booth queues need a game people understand at once |
| 0:30–1:20 | One continuous run with the rules explained over it |
| 1:20–1:40 | Results, initials, leaderboard on the second screen with Wi-Fi off |
| 1:40–2:05 | Rider, Junie and Air: one real task from prompt to test to game |
| 2:05–2:20 | Playtest results, link, end card |

## Draft texts

Fill in every `<…>` with measured results. Do not claim anything that was not measured.

**Tagline:** Two buttons. Sixty seconds. How fast can you drift?

**Description.** Neon Rush: Reflex Drift is a 60-second booth game set in a neon Japanese port town. The car drives itself. When a sign lights up, press the side of the turn, hold the drift and release at the exit. Fast, precise chains score more. The result screen shows your score and average in-game reaction time, and the local leaderboard works without Wi-Fi.

**Methodology.** A booth game must be understood without a tutorial, finish quickly and reset itself. We reduced driving to one skill that matters to competitive players: reacting correctly to an unpredictable cue. Cue timing varies between runs, early presses are penalised, and every run has the same number of cues. In playtests with `<n>` people, `<n>` understood the controls within `<n>` seconds and `<n>` chose to play again.

**JetBrains tools**

| Tool | What it did |
|---|---|
| Rider | `<C# editing, debugging, running tests>` |
| Junie | `<features implemented, with commit links>` |
| JetBrains Air | `<agent sessions and change review>` |
