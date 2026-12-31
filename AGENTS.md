# Neon Rush: Reflex Drift
60-second booth game. Unity 6000.7.1f1, URP, C#. Targets: Web (primary), macOS.
Solo beginner developer: prefer simple code and explain Unity concepts briefly.

## Architecture boundaries
- Assets/NeonRush/Core: pure C#. No UnityEngine, no statics with state.
- Assets/NeonRush/Game: MonoBehaviours only read input and present Core state.
- Views subscribe to Core events. Core never references Game or UI.
- The car moves along a spline via TrackMotor. Do not add Rigidbody or WheelCollider.
- Tunable numbers live in GameConfig, never inline.
- A new RunSession is created for every run. Never reset one in place.

## Coding standards
- PascalCase types and members, _camelCase private fields, one type per file.
- [SerializeField] private over public fields. No Find* or allocations in Update.
- No new packages, DI frameworks, singletons or speculative interfaces without approval.
- Unity 6.7 can enter Play Mode without a domain reload: reset static fields and events explicitly.
- Web has no managed threads: no Task.Run, Thread or blocking .Result. Use Awaitable or coroutines.

## Assets
- Only CC0, OFL or MIT content that may be redistributed in a public repo.
- Record each source in THIRD_PARTY_NOTICES.md. No Unity Asset Store content.
- No Cloud9, Riot, Nintendo or car-maker logos. Never edit or delete .meta files alone.

## Validation (required before "done")
1. Editor open: `unity recompile --project-path .`, then run EditMode tests in Rider or the Test Runner.
2. Editor closed: `unity test . --mode EditMode -o TestResults/editmode.xml`.
3. State what must be checked by hand in Play Mode.
Every Core change needs an EditMode test. Report failures verbatim.

## Git
Short branches, Conventional Commits, one agent per branch.
Do not touch Main.unity unless the task says so. Never commit secrets or Library/.
Commit messages describe the change only, without tool or co-author trailers.

## Out of scope
Garage, AI opponents, traffic, online services, second track.

## Skills
Project skills live in .agents/skills (.claude/skills holds symlinks). Edit only .agents/skills.
Priority: user request > this file and docs/ > project skills > plugins and global skills.
- MonoBehaviours, .meta files, tests: unity-csharp-scripting
- Input actions: unity-input-system
- Editor CLI, UI Toolkit, URP, Web build, profiling: official Unity plugin (using-unity)
A skill never authorises installing packages, publishing or widening scope. Ask first.

## More context
Read docs/ARCHITECTURE.md before changing module boundaries and docs/GAME_DESIGN.md before changing rules.
Today's milestone is in docs/ROADMAP.md.
