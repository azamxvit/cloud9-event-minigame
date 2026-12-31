# Исследование

Метки: **[F]** проверенный факт, **[A]** предположение, **[R]** рекомендация. Проверено 2027-01-01.

## Executive summary

1. **Концепт:** *Neon Rush: Reflex Drift*. 60 секунд ночного заезда по японскому прибрежному городку. Газ автоматический, управление двумя кнопками. Неоновый знак загорается в случайный момент: нажми сторону поворота, держи дрифт, отпусти на выходе. В финале игрок видит счёт и среднее время реакции в мс.
2. **Движок:** Unity 6.7 LTS (6000.7.1f1) + C# + URP. Он **уже установлен** на вашем Mac [F]. Запасной вариант: Godot 4.8 + GDScript.
3. **Главное техническое решение:** не делать физику автомобиля. Машина движется вдоль сплайна, дрифт считается простой формулой. Это снимает самый опасный риск, а логику можно покрыть обычными unit-тестами.
4. **Поставка:** Web-сборка на GitHub Pages (жюри открывает ссылку) + macOS-сборка для офлайн-стенда.
5. **Дедлайн:** 12 января 2027, 11:00 Pacific [F] = 19:00 UTC = **13 января 00:00 по UTC+5** (часовой пояс вашего Mac). Внутренняя цель: отправить **11 января**, 12-е оставить резервом.
6. **Вне объёма:** гараж, свободная езда, соперники, открытый мир, онлайн.

### Что в исходных данных оказалось иначе [F]

| В запросе | Фактически |
|---|---|
| Unity не установлен | Установлены Unity Hub, Editor 6000.7.1f1 (~12 GB) и Unity CLI 1.0.1. Нет модуля Web Build Support |
| SSD неизвестен | Свободно ~73 GB из 460 GB |
| Rider доступен | `Rider.app` не найден. Есть WebStorm. Rider нужно установить |
| Команда из двух человек | Вы работаете один |
| Промокоды JetBrains | По правилам, на 29.12.2026 закончились. Ваши лицензии уже активны |

## Требования хакатона

Источники: [rules](https://cloud9.devpost.com/rules), [submission specifics](https://cloud9.devpost.com/details/submission-specifics), [overview](https://cloud9.devpost.com/).

**Что просит Category 3:** сессия до 3 минут; простое управление без туториала; чистый сброс между игроками; стабильность при долгой работе; полный цикл start → play → score screen.
**Что усиливает заявку:** полезный навык геймера; локальный live leaderboard на втором мониторе без Wi‑Fi.

**Пять равных критериев:** Technological Implementation, Design, Potential Impact, Quality of the Idea, Presentation. При ничьей первым сравнивают Technological Implementation, то есть глубину использования JetBrains tools.

**Обязательно сдать:**
- публичный репозиторий со всем кодом, ассетами, инструкцией и видимой open-source лицензией (MIT уже есть);
- рабочую ссылку или сборку, доступную бесплатно до конца judging (3 февраля);
- публичное видео на YouTube **короче 3 минут**, без чужих брендов и музыки без прав;
- описание, methodology write-up и пояснение, что делал каждый JetBrains tool;
- всё на английском или с переводом.

**Open source:** разрешён при соблюдении лицензий, если вы создаёте ПО, которое «enhances and builds upon» исходный продукт. Чужой racing template с новой обложкой не подойдёт. Наш вклад: механика, scoring, трасса, UI, leaderboard, визуальный стиль.

**Приз:** $6 000 и поездка на GDC за 1-е место, $2 000 за 2-е, бонус $1 000 за AI Workflow Story.

**Проверьте сами:** совершеннолетие по месту жительства и отсутствие вашей страны среди исключений (прямо названы Brazil, Quebec, Russia, Crimea, Cuba, Iran, North Korea).

**Конкуренты.** Поиск по GitHub дал около 90 репозиториев по всем категориям. В Category 3 преобладают 60-секундные aim/reflex игры на HTML и TypeScript. Есть 3D hover-runner ([cloud-dash-sky-circuit](https://github.com/charleseze322/cloud-dash-sky-circuit)) и ghost-механики ([sombra](https://github.com/shriquiana-glitch/sombra), [mirror-breach](https://github.com/Tanmay-Bagadia/mirror-breach-cloud9)). Игры о дрифте в выборке нет; закрытые заявки мне не видны. Leaderboard на втором мониторе уже есть у многих, поэтому это обязательный минимум, а не преимущество.

## Сравнение концептов

| Критерий | **A. Reflex Drift** | B. Классическая аркадная гонка | C. Ghost Relay |
|---|---|---|---|
| Суть | Реакция на сигнал + удержание дрифта | Свободная езда, чекпоинты, гараж | Гонка с призраком предыдущего игрока |
| Оригинальность | 4 | 2 | 3 |
| Простота разработки | 4 | 1 | 3 |
| Визуальный эффект | 5 | 5 | 4 |
| Реиграбельность | 4 | 3 | 5 |
| Соответствие критериям | 5 | 3 | 4 |
| **Сумма** | **22** | 14 | 19 |

Вариант B отклонён: новичку за 27 часов не успеть настроить физику, камеру и трассу, а посетитель стенда не освоит такое управление за 5 секунд. Из варианта C позже можно взять призрак лучшего заезда.

## Agent Skills

### Три навыка MengTo (прочитаны SKILL.md и скрипты) [F]

Лицензия MIT, репозиторий обновлён 2026-12-21. Кода под Unity, Unreal или Godot **ни в одном нет**.

| Skill | Что внутри | Что берём |
|---|---|---|
| [build-japanese-driving-towns](https://github.com/MengTo/Skills/tree/main/agent-skills/game-development/build-japanese-driving-towns) | Принципы планировки + `street-frame.mjs` (JS без зависимостей: точка на дороге по расстоянию и боковому смещению) | **Да.** Правила планировки применимы везде. Сам скрипт не нужен: его роль выполняет пакет Unity Splines. Ориентир: знак за 33 м при 40 км/ч даёт ~3 с на чтение |
| [build-custom-car-garages](https://github.com/MengTo/Skills/tree/main/agent-skills/game-development/build-custom-car-garages) | Правила гаража + `garage-loadout.mjs` (сохранение через `localStorage`) | **Нет.** Гараж вне объёма. Максимум: 3 цвета машины |
| [animate-chrome-wordmarks](https://github.com/MengTo/Skills/tree/main/agent-skills/procedural-film/animate-chrome-wordmarks) | GLSL ES 3.00 shader, WebGL 2 preview, Python baker (Pillow, NumPy, SciPy) | **Could have.** Логотип можно записать как видео для заставки; перенос в Shader Graph не окупится |

**Установка:** README называет инструкции по установке незавершёнными. Рабочий способ: скопировать папку навыка в каталог skills агента (Claude Code: `.claude/skills/`) и сохранить MIT notice.

### Что использовать вместо них [R]

- **[Unity-Technologies/skills](https://github.com/Unity-Technologies/skills)**, официальные. Нужны `unity-cli`, `unity-pipeline`, `create-ui`, `urp-postprocessing`, `light-scene`, `optimize-web`, `analyze-profiler-captures`. Для Claude Code и Codex ставятся через [unity-agent-plugin](https://github.com/Unity-Technologies/unity-agent-plugin). Лицензия Unity Companion License, поэтому в наш MIT-репозиторий их не копируем.
- **Unity CLI**, уже установлен. `unity recompile`, `unity test … --mode EditMode`, `unity build … --target …`, `unity command …`. Сам навык Unity советует агентам с shell использовать CLI, а не MCP. Управление открытым Editor требует пакета `com.unity.pipeline`.
- **[CoplayDev/unity-mcp](https://github.com/CoplayDev/unity-mcp)**, MIT, 17k★. Запасной вариант, если CLI не справится. Два моста сразу не ставить.

## Выбор движка

| | **Unity 6.7 LTS** | Unreal 5.x | **Godot 4.8** | Stride |
|---|---|---|---|---|
| Apple Silicon | Нативный arm64 на вашем Mac [F] | Рекомендован M3; Nanite на M2+ в beta [F] | macOS поддерживается | Editor только для Windows [F] |
| RAM | Рекомендовано от 8 GB [F] | 16 GB минимум, 32 GB желательно (вторичный источник) | Официальную цифру не проверял | — |
| SSD | Стоит, +6,8 GB на Web [F] | Официальную цифру не нашёл | Не проверял; существенно меньше [A] | — |
| Web-сборка | Да, C# работает [F] | Нет готового пути [A] | GDScript да; **C# нет** по документации; только WebGL 2 [F] | Не подтверждено |
| JetBrains | Rider: встроенная поддержка Unity [F] | Rider | Rider 2026.3: GDScript и связь с Editor [F] | Rider |
| AI tooling | Официальные CLI, skills, plugin [F] | Слабее [A] | Текстовые сцены удобны агентам [A] | Слабее [A] |
| Кривая обучения | Средняя | Высокая | Низкая | Высокая |

**Основной: Unity.** Уже установлен, LTS, C#, Web-сборка, Rider прямо рекомендован для Category 3.
**Запасной: Godot 4.8 + GDScript.** Есть [Starter-Kit-Racing](https://github.com/KenneyNL/Starter-Kit-Racing) с MIT-кодом и CC0-моделями. **Решение о переходе принимается только до конца 2 января.**
**Unreal исключён:** Epic указывает несовместимость с Xcode 26.4, у вас стоит 26.6; рекомендованная macOS 15, у вас 26.2 ([требования](https://dev.epicgames.com/documentation/en-us/unreal-engine/macos-development-requirements-for-unreal-engine)). Для 60-секундной игры он избыточен.
Flax, Bevy и raylib детально не проверял: для новичка с таким сроком отсутствие зрелого редактора уже решает вопрос [A].

Unity Personal бесплатен при доходе ниже $200K; splash screen в Unity 6 необязателен [F].

## Open-source проекты

Все репозитории проверены через GitHub API. «Обновлён» = последний push, это не всегда содержательное изменение. Установка Unity-проектов: клонировать **отдельно** и открыть в Hub; пакеты ставить через Package Manager → git URL.

| # | Репозиторий | Стек / лицензия | Обновлён | Docs | Что полезно | Риски |
|---|---|---|---|---|---|---|
| 1 | [SergeyMakeev/ArcadeCarPhysics](https://github.com/SergeyMakeev/ArcadeCarPhysics) | Unity C#, MIT | 2020-03 | Хорошие | Speed curve, стабилизация | Старый; автор называет незавершённым |
| 2 | [benmcinnes/ArcadeVehiclePhysics](https://github.com/benmcinnes/ArcadeVehiclePhysics) | Unity C#, MIT | 2024-11 | Хорошие | Аркадная модель, ссылки на доклады | Unity 2018.4; модель машины с Sketchfab |
| 3 | [adrenak/tork](https://github.com/adrenak/tork) | Unity C#, MIT | 2020-10 | Не оценивал | Raycast-колёса | Не развивается |
| 4 | [JustInvoke/Randomation-Vehicle-Physics](https://github.com/JustInvoke/Randomation-Vehicle-Physics) | Unity C#, файл MIT LICENSE | 2022-11 | Не оценивал | Полная физика | Слишком сложен |
| 5 | [Jermesa-Studio/JRS_Vehicle_Physics_Controller](https://github.com/Jermesa-Studio/JRS_Vehicle_Physics_Controller) | Unity C#, MIT | 2025-01 | Не оценивал | Пример контроллера | ~185 MB, лишнее для нас |
| 6 | [mixandjam/MarioKart-Drift](https://github.com/mixandjam/MarioKart-Drift) | Unity C#, MIT | 2019-08 | Минимум + видео | **Визуал дрифта**: наклон кузова, искры | Ассеты в стиле Nintendo не брать |
| 7 | [elrod/Unity-SplineRoadUtils](https://github.com/elrod/Unity-SplineRoadUtils) | Unity 6000.0+, MIT | 2025-05 | Хорошие | **Меш дороги по сплайну**, git URL | На 6.7 не проверен |
| 8 | [com.unity.cinemachine](https://github.com/Unity-Technologies/com.unity.cinemachine) | Unity, лицензия в корне не найдена | 2026-12 | Отличные | **Камера**; пакет входит в ваш Editor | Ставить пакетом, код не копировать |
| 9 | [UniversalRenderingExamples](https://github.com/Unity-Technologies/UniversalRenderingExamples) | URP, лицензия не найдена | 2025-10 | Средние | Примеры эффектов | Только изучать; ~1 GB |
| 10 | [Cyanilux/URP_RetroCRTShader](https://github.com/Cyanilux/URP_RetroCRTShader) | Shader Graph, MIT | 2025-09 | Хорошие | CRT-эффект в меню | Стоимость full-screen pass |
| 11 | [Unity-AudioSpectrum-Synthwave](https://github.com/CristianQiu/Unity-AudioSpectrum-Synthwave) | URP, MIT | 2021-07 | Хорошие | **Небо, солнце, окна** в шейдерах | Музыка и шрифт под своими лицензиями |
| 12 | [game-programming-patterns-demo](https://github.com/Unity-Technologies/game-programming-patterns-demo) | C#, лицензия не найдена | 2025-10 | Хорошие | State, Observer | Только изучать |
| 13 | [open-project-1](https://github.com/UnityTechnologies/open-project-1) | Unity, Apache-2.0 | 2023-08 | Хорошие | Архитектура на ScriptableObject | ~4,9 GB, не клонировать |
| 14 | [KenneyNL/Starter-Kit-Racing](https://github.com/KenneyNL/Starter-Kit-Racing) | Godot 4.6, MIT + CC0 | 2026-08 | Хорошие | Модели, звуки, база fallback | Код не для Unity |
| 15 | [Seerban/godot-vehicle](https://github.com/Seerban/godot-vehicle) | Godot, MIT | 2026-08 | Средние | Ghost, кастомизация, UI | WIP |
| 16 | [Dechode/Godot-Advanced-Vehicle](https://github.com/Dechode/Godot-Advanced-Vehicle) | Godot, MIT | 2026-12 | Не оценивал | Физика для fallback | Избыточен |
| 17 | [Godot-Easy-Vehicle-Physics](https://github.com/DAShoe1/Godot-Easy-Vehicle-Physics) | Godot, MIT | 2025-08 | Не оценивал | Raycast-машина | Только для fallback |
| 18 | [TechnicJelle/UnityProceduralCity](https://github.com/TechnicJelle/UnityProceduralCity) | Unity, **без лицензии** | 2025-05 | Не оценивал | Идеи генерации города | Код использовать нельзя |
| 19 | [joet203/procedural-arcade-racer](https://github.com/joet203/procedural-arcade-racer) | Unity 6, **без лицензии** | 2026-06 | Хорошие | Идеи синтеза звука | Код использовать нельзя |
| 20 | [PhantomsXR/UnityLeaderboards](https://github.com/PhantomsXR/UnityLeaderboards) | Unity Package Distribution License | 2025-12 | Не оценивал | — | Копия онлайн-сервиса; офлайн-стенду не подходит |

**Берём:** пакеты Unity Splines и Cinemachine; №7 при необходимости; идеи из №6 и №11. Копию любого MIT-фрагмента записываем в `THIRD_PARTY_NOTICES.md`.
**Не нашёл:** готовой открытой японской среды и офлайн-leaderboard под Unity с понятной лицензией. Делаем сами.

## Что не проверено

- Страницы Kenney и блог JetBrains не открылись автоматически; данные о них взяты из результатов поиска.
- Скорость Web-сборки и FPS на вашем Mac: узнаем 1 и 6 января.
- Совместимость `com.unity.pipeline` и SplineRoadUtils именно с 6000.7.1f1.
- Точный размер Rider и Godot на диске.
