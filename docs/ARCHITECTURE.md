# Архитектура

**Принцип:** вся игровая логика в чистом C# (`NeonRush.Core`, без `UnityEngine`). MonoBehaviour только читает ввод и показывает результат. Это даёт быстрые тесты и чёткую границу для AI-агентов.

```mermaid
flowchart TD
  Boot[GameBootstrap] --> Loop[GameLoop]
  Input[InputReader] --> Loop
  Cfg[(GameConfig SO)] --> Boot
  subgraph Core["NeonRush.Core: pure C#"]
    FSM[GameStateMachine]
    Run[RunSession]
    Motor[TrackMotor]
    Sig[SignalScheduler]
    Drift[DriftJudge]
    Score[ScoreKeeper]
    LB[Leaderboard]
  end
  Loop --> FSM
  Loop --> Run
  Run --> Motor
  Run --> Sig
  Run --> Drift
  Drift --> Score
  Run -- events --> UI[UI Toolkit views]
  Run -- events --> Audio[AudioDirector]
  Run -- events --> Vfx[DriftVfx]
  Motor --> Car[CarView]
  Spline[TrackSpline] --> Car
  Car --> Cam[Cinemachine]
  LB --> Store[IScoreStore]
  Store --> File[FileScoreStore]
  Store --> Web[WebScoreStore / localStorage]
  Web --> Board[board.html]
```

```mermaid
stateDiagram-v2
  [*] --> Attract
  Attract --> Countdown: Start
  Countdown --> Running: 3-2-1
  Running --> Results: 60 s
  Running --> Attract: tab hidden
  Results --> EnterInitials: top 10
  Results --> Attract: Start / 15 s idle
  EnterInitials --> Attract: confirm / 15 s idle, saved as AAA
```

```mermaid
sequenceDiagram
  participant P as Player
  participant L as GameLoop
  participant S as SignalScheduler
  participant D as DriftJudge
  participant K as ScoreKeeper
  participant V as Views
  L->>S: Tick(time)
  S-->>V: SignalShown(side, time)
  P->>L: Press(side, eventTime)
  L->>D: Press
  D-->>K: Judged(reactionMs, grade)
  K-->>V: ScoreChanged(score, combo)
  P->>L: Release
  L->>D: Release
  D-->>K: DriftFinished(accuracy)
```

### Модули

| Модуль | Ответственность и interface | Зависимости | Тест | P |
|---|---|---|---|---|
| Bootstrap `GameBootstrap` | Создаёт объекты и связывает их вручную, без DI-контейнера | Config, все | Smoke PlayMode | 1 |
| State `GameStateMachine` | `Current`, `Fire(trigger)`, `Changed` | — | EditMode, все переходы | 1 |
| Input `InputReader` | `Pressed(side, time)`, `Released` | Input System | Вручную | 1 |
| Vehicle controller `TrackMotor` | `Tick(dt, drift)` → `Distance`, `Speed`, `Slip` | Config | EditMode | 1 |
| Vehicle physics | **Отдельного модуля нет.** Slip и скорость считает `TrackMotor` | — | — | — |
| Camera | Cinemachine follow, FOV по скорости | CarView | Вручную | 1 |
| Drift `DriftJudge` | `Press`, `Release` → `Judged` | Scheduler | EditMode: границы 100/200/300/450, фальстарт | 1 |
| Scoring `ScoreKeeper` | `Apply(judgement)`, `Score`, `Combo` | Config | EditMode | 1 |
| Timer `RunSession` | `Tick(dt)`, `TimeLeft`, `Finished` | Motor, Judge, Score | EditMode: полный заезд | 1 |
| Checkpoints `SignalScheduler` | Точки сигналов на трассе и случайная задержка по seed | Track data | EditMode: seed повторяем | 1 |
| Environment `TrackSpline` | `Evaluate(distance)` → позиция и направление | Splines | Вручную | 1 |
| UI | По одному view на экран, слушают события | Core events | Вручную | 1 |
| Leaderboard | `TryAdd(entry)`, `Top(10)` | `IScoreStore` | EditMode: сортировка, битый JSON | 1 |
| Save `IScoreStore` | `Load()`, `Save(json)`; File и Web реализации | — | EditMode (File), вручную (Web) | 1 |
| Audio `AudioDirector` | Событие → звук; громкость, mute | Core events | Вручную | 2 |
| Garage | Вне объёма. Максимум массив из 3 материалов | — | — | 3 |

**Поток данных:** Input → `RunSession` → C# events → UI, Audio, VFX. Обратных вызовов из view в Core нет.
**Конфигурация:** один `GameConfig` ScriptableObject; при старте копируется в обычный класс `GameRules` для Core.
**Сцены:** одна `Main.unity`; экраны переключаются, сцена не перезагружается. Каждый заезд получает **новый** `RunSession`, поэтому сброс чистый.
**Не используем:** DI framework, ECS, Addressables, event bus, глобальные singletons, interface «на будущее».

### Иерархия сцены

```text
Main
├── App            GameBootstrap, GameLoop, InputReader
├── Track          SplineContainer, RoadMesh, SignalGates/
├── Environment    Port/  ShopStreet/  Shrine/  Sky
├── Car            CarView, Model, TrailVfx
├── Cameras        Main Camera, FollowCam
├── Lighting       Moon, GlobalVolume
├── Audio          AudioDirector
└── UI             UIDocument
```

### Папки и имена

```text
Assets/NeonRush/
  Core/       NeonRush.Core.asmdef (noEngineReferences)
  Game/       NeonRush.Game.asmdef
  Tests/      NeonRush.Tests.asmdef
  UI/  Config/  Scenes/  Prefabs/  Art/  Audio/  Shaders/
Assets/WebGLTemplates/NeonRush/     шаблон страницы и board.html
Assets/ThirdParty/<Источник>/ + LICENSE.txt
docs/  AGENTS.md  THIRD_PARTY_NOTICES.md  AI_SHOWCASE.md
```

PascalCase для типов и ассетов, `_camelCase` для private полей. Префиксы: `PF_`, `MAT_`, `TEX_`, `SFX_`.

### Контракты Core

Набросок границ, не готовый код.

```csharp
public enum Side { Left, Right }
public enum Grade { Perfect, Great, Good, Late, Miss, FalseStart, WrongSide }

public readonly record struct Judgement(Grade Grade, int ReactionMs);
public readonly record struct ScoreEntry(string Initials, int Score, int AverageReactionMs);

public interface IScoreStore
{
    string Load();          // null, если данных нет
    void Save(string json);
}
```

`record struct` требует проверки в Unity 6000.7 в первый день. Если компилятор откажет, используем обычные `readonly struct`.

### Решения, которые легко нарушить

- **Одни часы.** Время сигнала и время нажатия берём из одной шкалы. Если использовать timestamp события Input System, момент показа сигнала тоже переводим в эту шкалу. Иначе реакция в мс будет неверной.
- **Реакция без `Time.deltaTime`.** Её считаем разностью двух меток времени, а не суммой кадров.
- **Пауза вкладки.** Если браузер скрыл вкладку во время заезда, заезд отменяется и игра возвращается в `Attract`.
- **Ошибка хранилища.** Повреждённый JSON или запрет `localStorage` не останавливает игру: таблица живёт в памяти.
- **`board.html`** открывается с того же origin, что и игра, и раз в секунду читает `localStorage`. Обычный HTML и JavaScript без Unity и TypeScript. Для офлайн-стенда игру и таблицу раздаёт локальный сервер на том же Mac.
- **macOS-сборка** хранит счёт в файле, поэтому `board.html` с ней не работает. Основной вариант для стенда с двумя мониторами: Web-сборка.
