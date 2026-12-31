# MintGlitchOS Desktop — матрица совместимости и сравнение

Дата сверки сторонних источников: **31.12.2026**. Это проектирование двух редакций, а не список успешно запущенных в MintGlitchOS программ. Linux First — Arch Linux, Windows First — настоящая Windows 11. Поддержка исходной платформы не означает подтверждение в нашей будущей сборке. Все строки ниже **ещё не проверены в готовых редакциях MintGlitchOS**. Для игр и защищённых приложений учитываем только разрешённые разработчиками конфигурации.

**Обозначения:**
- **Н** — поставщик заявляет/выпускает нативную версию для базовой ОС; конкретная конфигурация требует проверки.
- **С** — возможна совместимость, порт или отдельная среда; требуется проверка конкретной версии и функций.
- **О** — существенное ограничение: официальной поддержки нужного режима нет, или требуются отсутствующие компоненты; не обещаем работу.
- **?** — пока недостаточно подтверждённых сведений.

## Игры, онлайн и античиты
| Программа / режим | Назначение | Linux First | Windows First | Особенности / источник |
|---|---|---|---|---|
| Steam | Библиотека, магазин, запуск | Н | Н | [Steam](https://store.steampowered.com/about/) |
| Counter-Strike 2 / VAC | Онлайн-шутер | Н | Н | Официальная Linux-версия и VAC; [Steam](https://store.steampowered.com/app/730/CounterStrike_2/) |
| War Thunder / BattlEye | Онлайн-бои | Н | Н | Нативная Linux-версия; режим античита проверяется отдельно. [FAQ](https://warthunder.com/en/game/faq), [BattlEye](https://warthunder.com/en/news/9247-w) |
| Brawlhalla / EAC | Онлайн-файтинг | С | Н | Proton и доступные режимы проверить; [Steam](https://store.steampowered.com/app/291550/Brawlhalla), [Valve](https://partner.steamgames.com/doc/steamhardware/proton) |
| Другие игры с EAC | Онлайн/защита | С | Н/С | Поддержку Proton включает разработчик каждой игры; версия и режим существенны. [Valve](https://partner.steamgames.com/doc/steamhardware/proton) |
| Другие игры с BattlEye | Онлайн/защита | С | Н/С | Поддержка определяется каждой игрой, а не наличием античита. [Valve](https://partner.steamgames.com/doc/steamhardware/proton) |
| VALORANT / Vanguard | Онлайн-шутер | О | Н | Официальная конфигурация Windows с требованиями Riot. [Riot](https://support-valorant.riotgames.com/hc/en-us/articles/360044136134-Minimum-Recommended-PC-Specs) |
| League of Legends / Vanguard | MOBA | О | Н | Проверить текущие требования издателя; нативная поддержка Linux не заявлена. [Riot Vanguard](https://support.riotgames.com/en-us/riot/performance/what-is-vanguard) |
| FACEIT Anti-Cheat | Защищённые матчи | О | Н | Только поддерживаемая конфигурация Windows; виртуальные машины запрещены правилами. [FACEIT](https://support.faceit.com/hc/en-us/articles/360015788779-What-is-deemed-to-be-a-cheat) |
| Roblox | Платформа игр | О | Н | Linux официально не поддерживается. [Roblox](https://en.help.roblox.com/hc/en-us/articles/203312800-Computer-Hardware-Operating-System-Requirements) |
| Genshin Impact | RPG | О | Н | Для ПК указаны Windows 10/11, Linux не заявлен. [HoYoverse](https://support.hoyoverse.com/hc/en-us/articles/52089402685593-What-are-the-system-requirements-to-play-Genshin-Impact) |
| Silver Palace | RPG | ? | ? | Требования конкретного выпуска и античита ещё не сверены для матрицы. |
| Windows-игры без несовместимого античита | Игры DirectX | С | Н/С | Proton/DXVK/VKD3D-Proton по конкретной игре, VR и DRM отдельно. [Proton](https://github.com/ValveSoftware/Proton) |

## Работа, творчество и повседневные программы
| Программа | Назначение | Linux First | Windows First | Особенности / источник |
|---|---|---|---|---|
| Microsoft 365 / Word, Excel, PowerPoint | Офис | О | Н | Web — частичная замена; не обещаем полноценный настольный Office/VBA/COM. [Microsoft](https://support.microsoft.com/en-gb/accounts-billing/subscriptions/microsoft-365-system-requirements) |
| Microsoft Access | Базы данных | О | Н | Desktop PC-only; аналоги не равны совместимости *.accdb*. [Microsoft](https://support.microsoft.com/en-gb/accounts-billing/subscriptions/microsoft-365-system-requirements) |
| LibreOffice | Офис | Н | Н | Совместимость сложных документов/Microsoft-макросов отдельно. [LibreOffice](https://www.libreoffice.org/system-requirements/) |
| Adobe Photoshop / Premiere Pro | Фото и монтаж | О | Н | Creative Cloud не заявляет Linux desktop; не обещаем плагины/проекты через Wine. [Adobe](https://helpx.adobe.com/download-install/apps/system-requirements/creative-cloud-requirements.html) |
| Blender | 3D, моделирование | Н | Н | Проверять GPU-рендер и плагины. [Blender](https://www.blender.org/download/requirements/) |
| FreeCAD | 3D CAD | Н | Н | Проверять импорт и расширения. [FreeCAD](https://www.freecad.org/download/) |
| OBS Studio | Запись и трансляции | Н | Н | Различается захват экрана, виртуальная камера, кодировщики. [OBS](https://obsproject.com/download) |
| Firefox | Браузер | Н | Н | Проверять видео, DRM и аппаратное ускорение. [Mozilla](https://www.mozilla.org/firefox/) |
| Telegram Desktop | Общение | Н | Н | Отличия уведомлений и системной интеграции. [Telegram](https://telegram.org/apps/) |
| Discord | Общение, голос, демонстрация | Н | Н | Особенности захвата экрана/звука, кодировщиков и Wayland — отдельные тесты. [Discord](https://discord.com/download) |
| VLC | Медиаплеер | Н | Н | Зависит от GPU и кодеков. [VideoLAN](https://www.videolan.org/vlc/) |
| VS Code | Редактор/IDE | Н | Н | Расширения с бинарными зависимостями проверить. [Microsoft](https://code.visualstudio.com/docs/supporting/requirements) |
| Android Studio / ADB | Android-разработка | Н | Н | Эмулятор и USB проверяются отдельно. [Google](https://developer.android.com/studio/install) |
| AOSP / LineageOS build | Сборка Android из исходников | Н | С | AOSP требует 64-битный Linux; на Windows — отдельное Linux-окружение. [AOSP](https://source.android.com/docs/setup/start/requirements) |
| Docker Engine Linux-контейнеры | Контейнеры | Н | С | Windows использует Linux VM/backend; не утверждаем natively Linux. [Docker](https://docs.docker.com/desktop/features/wsl/) |
| llama.cpp | Локальные модели ИИ | Н | Н | CPU/GPU-бэкенды, скорости, модель и драйверы проверять. [llama.cpp](https://github.com/ggml-org/llama.cpp/releases) |
| Linux-only CLI (ELF) | Терминал/сборка | Н | С | Пересборка/порт где возможна; для готовых ELF — совместимая среда. [MSYS2](https://www.msys2.org/docs/what-is-msys2/), [WSL](https://learn.microsoft.com/en-us/windows/wsl/compare-versions) |

## VR, звук, периферия и системные инструменты
| Программа / стек | Назначение | Linux First | Windows First | Особенности / источник |
|---|---|---|---|---|
| Meta Horizon Link / Air Link | Quest PCVR | О | Н | Официальная PC-среда Windows; поддерживаемые GPU и шлемы. [Meta](https://www.meta.com/help/quest/140991407990979/) |
| ALVR | Потоковое VR | С | С | Возможный отдельный PCVR-стек, не полный эквивалент Meta Link; проверить GPU, кодек и SteamVR. [ALVR](https://github.com/alvr-org/ALVR) |
| NVIDIA Broadcast | RTX обработка звука/видео | О | Н | Windows и поддерживаемая RTX. [NVIDIA](https://www.nvidia.com/en-us/geforce/broadcasting/broadcast-app/) |
| Audeze HQ / Maxwell | Настройки и обновление прошивки | О | Н | HQ Desktop Windows/macOS; базовый звук не равен поддержке утилиты. [Audeze](https://www.audeze.com/pages/maxwell-user-guide) |
| Фирменные утилиты и прошивальщики периферии | Настройка/обновление устройств | ?/О | ?/Н | Каждая модель отдельно; нельзя считать стандартный HID доказательством работы прошивальщика. |
| Hyprland / Sway | Wayland-композитор | Н | О | В Windows свой интерфейс поверх штатной оконной системы, не замена Wayland. [Hyprland](https://wiki.hypr.land/getting-started/) |
| pacman / Arch-пакеты | Управление Linux-пакетами | Н | С | На Windows MSYS2 применяет свой pacman; пакеты Arch не становятся совместимыми автоматически. [MSYS2](https://www.msys2.org/docs/what-is-msys2/) |
| systemd, cgroups v2, Linux namespaces | Службы/ресурсы/изоляция | Н | С | Windows API аналогичных задач или Linux-гость, не нативный Linux-стек на NT. [Linux](https://docs.kernel.org/admin-guide/cgroup-v2.html), [Windows](https://learn.microsoft.com/windows/win32/procthread/job-objects) |
| KVM/VFIO | Linux-виртуализация и назначение устройств | Н | О | На Windows иной гипервизор; физическое железо и разрешённые конфигурации проверяются отдельно. |
| Btrfs/Snapper | Снимки, файловая система, откат | Н | О | Windows-системному диску нужен собственный механизм восстановления, не гарантируем прямую замену. |
| Драйверы уровня ядра Windows | Оборудование, защищённые приложения | О | Н/С | Wine не является заменой Windows-ядра и его драйверов; только подписанные/поддерживаемые драйверы. |

## Преимущества и недостатки редакций

| Критерий | Linux First | Windows First |
|---|---|---|
| Основа | Arch Linux, открытое ядро, нативный pacman | Лицензированная Windows 11, NT и штатный Win32 |
| Windows-игры и античиты | **−** Proton помогает не везде; часть игр официально не поддерживается | **+** Нативная совместимость для поддерживаемых игр; не гарантия всех игр или всех конфигураций |
| Linux-программы | **+** Нативные ELF и системные функции | **−/≈** Нативный порт, перевод API или отдельная среда; не все приложения |
| Windows-программы, периферия | **−** Часть приложений и прошивальщиков ограничены | **+** Нативные драйверы и фирменные программы, где производитель поддерживает |
| Свобода ядра и системы | **+** Открытое ядро, полноценный Linux-стек | **−** NT и штатный композитор остаются закрытыми |
| Оболочка и UX | **+** Собственный интерфейс и оконный стек Linux | **+** Собственный интерфейс поверх Windows, совместимость с DWM |
| Память и фоновые процессы | **+ ожидается** Меньше обязательных компонентов в минимальной конфигурации; фактические замеры нужны | **− ожидается** Базовые службы NT; Linux-среда по требованию. Замеры нужны |
| Сборка AOSP и Linux контейнеры | **+** Нативная рабочая среда | **−** Дополнительный Linux-слой для нужных функций |
| Обновления и защита | **+** Контроль цепочки пакетов; проверка AUR в изоляции — проект | **+** Штатная защита Windows, драйверные подписи и обновления сохраняются; свой каталог проверенных приложений — проект |
| Откат и данные | **+** Снимки файловой системы и восстановление — целевой механизм | **≈** Собственные точки восстановления и резервные копии поверх штатных механизмов — целевой механизм |
| VR/аудио/драйверы | **−** Фирменная экосистема частично недоступна | **+** Широкая поддержка Windows-утилит |
| Требования разработки | **−** Больше работы над совместимостью Win32/DirectX | **−** Больше работы над Linux-интеграцией, зависимость от NT |
| Общая экосистема | Единые Мята, настройки, интерфейс, согласованные версии | Единые Мята, настройки, интерфейс, согласованные версии |

## Как будем проверять в MintGlitchOS

Для каждой записи добавим версию приложения, сборку ОС, GPU/драйвер, путь запуска (нативный/порт/совместимость/отдельная среда), результат, проверенные функции и ссылку на доказательство. Отдельно: запуск, сохранение файлов, видео/звук, онлайн/разрешённый античит, стабильность, ресурсы. Никаких обещаний о прохождении античита до проверки официально поддерживаемой конфигурации. Не считаем скриншот, запуск меню, стороннюю таблицу или успешно загруженную VM подтверждением защищённого онлайн-режима.

Ссылки на официальные источники — ориентиры для базовых ОС. Рабочие результаты MintGlitchOS появятся после разработки и тестов. Обновления матрицы — при смене значимых версий и получении воспроизводимых результатов.
