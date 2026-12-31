# Tech stack и настройка среды

Метки: **[F]** проверенный факт, **[A]** предположение, **[R]** рекомендация. Проверено 2027-01-01.

## Выбор

| Слой | Решение |
|---|---|
| Engine | Unity 6000.7.1f1 (6.7 LTS), URP |
| Язык | C# |
| Пакеты | Splines, Cinemachine, Input System, Test Framework, JetBrains Rider Editor |
| UI | UI Toolkit; `board.html` на обычном HTML и JavaScript |
| IDE и агенты | Rider, JetBrains Air, Junie, Claude, Codex |
| Платформы | Web (основная), macOS (запасная) |
| Fallback | Godot 4.8 + GDScript, решение до конца 2 января |

Обоснование и сравнение: [RESEARCH.md](RESEARCH.md).

## Установка

**Обязательно**
1. Rider через JetBrains Toolbox или сайт. Плагин Unity Support встроен [F].
2. Web Build Support: загрузка ~2,2 GB, на диске ~6,8 GB [F]. Через Hub → Installs → Add modules или `unity install-modules --editor-version 6000.7.1f1 -m webgl`.
3. Unity-проект по шаблону Universal 3D **в корне текущего репозитория**.
4. Пакеты: Splines, Cinemachine, Input System, Test Framework, JetBrains Rider Editor.
5. Unity → Settings → External Tools → External Script Editor = Rider.

Уже есть: Git, Git LFS, `gh`, Node, .NET SDK 10, Xcode, Claude Code, Codex, Air.
**Необязательно:** `com.unity.pipeline` и unity-agent-plugin (очень желательно), Junie CLI, Blender (не ставить без нужды).
**Не ставить:** Unreal, Android/iOS/Windows modules, IL2CPP для Mac, вторую версию Unity.

**SSD:** добавится ~7 GB на Web, плюс Rider и папка `Library`. При 73 GB это безопасно. `Library/` не коммитим.

**Git:** официальный [Unity.gitignore](https://github.com/github/gitignore/blob/main/Unity.gitignore) в корне. Папки `.idea/`, `.junie/`, `.air/` **коммитим**: правила это поощряют; перед коммитом проверяем их на секреты.
**Git LFS [R]: не включать.** Ассетов ожидается меньше 50 MB, работаете один. LFS усложнит клонирование жюри и не работает с GitHub Pages. Включить только при файлах крупнее 50 MB.

**Web-сборка:** GitHub Pages не позволяет задать `Content-Encoding`, поэтому включаем Decompression Fallback. Публикуем в ветку `gh-pages`. Запасной хостинг itch.io: до 1 000 файлов, 500 MB всего, 200 MB на файл [F].

## Команды

Проверены по `--help` установленного Unity CLI 1.0.1.

```bash
# предварительный просмотр, затем установка Web module
unity install-modules --editor-version 6000.7.1f1 -m webgl --dry-run
unity install-modules --editor-version 6000.7.1f1 -m webgl

unity recompile --project-path .                                # Editor открыт
unity test . --mode EditMode -o TestResults/editmode.xml        # Editor закрыт
unity build . --profile "Assets/Settings/Build Profiles/WebGL.asset" -o Builds/Web   # Editor закрыт
unity build . --target StandaloneOSX -o Builds/NeonRush.app     # Editor закрыт
```

`TestResults/` нужно добавить в `.gitignore` при создании проекта.
