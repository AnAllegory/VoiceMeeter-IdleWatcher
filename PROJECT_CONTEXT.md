# VoiceMeeter IdleWatcher — Project Context / Handover

**Last reviewed:** 2026-12-28  
**Current repository:** AnAllegory/VoiceMeeter-IdleWatcher  
**Default branch:** main  
**Visibility:** Public  
**Published stable release:** v1.0.6 (target-PC validated on 2026-11-24); it remains the latest official GitHub Release.
**Current source baseline:** public `main` at merge commit `3cccac5718f29746ac1301546e0eff57479144ad` (PR #52 merged 2026-12-28). This post-release maintenance update is not a new numbered release.  
**Status:** The v1.0.6 source integration was merged through PR #13 on 2026-11-24 (merge commit `c71b20d6f4b6987be3b66758073fe325fddb4209`). PR #15 added the published Defender notice and produced release commit `d693ae05e28199b40ed10feae24c42b0a96d9f40`, to which the immutable `v1.0.6` tag points. The stable GitHub Release and Portable ZIP were initially published on 2026-11-24. The Portable ZIP download path and public website ZIP links were withdrawn on 2026-11-25; ready-to-run ZIP distribution is temporarily paused while the Google Search Console and Microsoft Defender detections are investigated. The v1.0.6 tag and GitHub Release remain unchanged; the detections do not establish whether the packages are malicious or false positives. PR #17 reconciled release documentation on `main`; PR #18 updated the tagged source links on `gh-pages`. The v1.0.5 tag remains unchanged at `ad60060dbe45323fb7c782ba6d4aa6df6b0b502f`, with its historical discussion at [#11](https://github.com/AnAllegory/VoiceMeeter-IdleWatcher/discussions/11). The current release is [v1.0.6](https://github.com/AnAllegory/VoiceMeeter-IdleWatcher/releases/tag/v1.0.6). As of 2026-11-27, clean-guest Defender scans have completed for both historical ZIPs and extracted folders with no detections in that guest; a limited v1.0.6 missing-DLL startup-failure test and manual source review are also complete. On 2026-11-29, historical ZIP review workflow run #15 confirmed a completed Defender custom scan through matching Operational events 1000/1001 and returned no matching detection-history entries for the scanned working directory. The workflow was merged into `main` through PR #22 (merge commit `8817463fd849b710677a97f6508790729a6b0c5d`) and now supports manual runs through `workflow_dispatch`. Real-time protection, behavior monitoring and IOAV were disabled on the run #15 hosted runner, so this remains bounded evidence rather than a safety certificate; the 26 November hosted-runner attempt remains inconclusive. The host Wacatac detection, Google Search Console warning, v1.0.6 ZIP packaging cause, SmartScreen reputation and full VoiceMeeter runtime behavior remain unresolved.

> For a new review or development session: read this document, REPOSITORY_LINEAGE.md, ARCHITECTURE.md, CHANGELOG.md, ROADMAP.md, SECURITY.md and AGENTS.md, then inspect the actual source files and the public modular workflow. The current source is authoritative if documentation and code ever disagree.


## Краткая памятка для восстановления контекста (RU) — 2026-12-28

Это главный файл передачи проекта следующему чату или сопровождающему. Он собран из канонических документов и истории репозитория, доступных файлов Библиотеки и текущего диалога; это **не полный экспорт всех прежних переписок**. Автоматически прочитать весь архив чатов не удалось, поэтому пробелы отмечены явно. Сначала прочитать этот раздел, затем технические разделы ниже и документы из карты документации. При расхождении между пересказом и репозиторием приоритет имеют актуальный исходный код, workflow и подтверждённые журналы.

**Историческое обновление на 29 ноября 2026 года:** PR #39, #42, #43, #45 и #47 по сайту, а также PR #40, #41, #44, #46 и #48 по документации объединены. PR #22 с историческим ZIP-аудитом также объединён в `main` (merge commit `8817463f`); его временная ветка удалена, а две публичные страницы аудита используют постоянную ссылку на проверенный commit. Main CI после PR #22 завершился успешно (run #171). Workflow исторической проверки теперь доступен в `main` и имеет ручной запуск через GitHub Actions (`workflow_dispatch`). Run #15 остаётся подтверждённым завершённым hosted-runner scan: события Defender 1000/1001 совпали по Scan ID, а последующий запрос истории обнаружений не вернул совпадений для проверяемой папки. На hosted runner были выключены Real-time Protection, Behavior Monitoring и IOAV; это ограниченный результат, не сертификат безопасности и не основание возобновлять ZIP-распространение. Предыдущий hosted-runner запуск 26 ноября остаётся неподтверждённым. Обе проверки CI для PR #22 прошли, Codex завершил повторный просмотр без серьёзных замечаний; замечания P1/P2 разрешены. Подробности и ограничения приведены в разделе 17 ниже.

**Обновление на 28 декабря 2026 года:** исправление восстановления клиентской сессии Remote API после IsParametersDirty = -1 объединено в `main` через [PR #52](https://github.com/AnAllegory/VoiceMeeter-IdleWatcher/pull/52) (merge commit `3cccac5718f29746ac1301546e0eff57479144ad`). Теперь Logout и повторный Login планируются независимо от порога бездействия и состояния дисплея; используется отдельный таймер восстановления. Путь -2 (сервер отсутствует) и защитные проверки Shutdown сохранены. Ошибки импорта Interop/MacroButtons теперь журналируются после инициализации Support и возвращаются VBS как FAILED. Обязательная проверка CI завершилась успешно ([run #181](https://github.com/AnAllegory/VoiceMeeter-IdleWatcher/actions/runs/52168649871)). Это статическая проверка; живое восстановление после -1 на целевом ПК ещё не подтверждено.

### Проект и текущее состояние

- Канонический репозиторий: [AnAllegory/VoiceMeeter-IdleWatcher](https://github.com/AnAllegory/VoiceMeeter-IdleWatcher), ветка main. Историческая Beta-ветка не является каноническим источником.
- Последний опубликованный стабильный релиз: **v1.0.6**. Неизменяемые теги и релизы не перемещать.
- Текущая ветка `main` включает исправление из [PR #52](https://github.com/AnAllegory/VoiceMeeter-IdleWatcher/pull/52); merge commit `3cccac5718f29746ac1301546e0eff57479144ad`. Это изменение исходников после v1.0.6, а не новый релиз.
- Обязательный workflow для PR #52 завершился успешно: [Actions run #181](https://github.com/AnAllegory/VoiceMeeter-IdleWatcher/actions/runs/52168649871). Проверки статические; восстановление API после реальной ошибки -1 на целевом ПК ещё не проверено.
- Распространение готовых ZIP-пакетов приостановлено. Не запускать ранее скачанные Portable ZIP, не отключать Defender и не восстанавливать архивы из карантина.
- Причина предупреждений Google Search Console и Microsoft Defender **не установлена**. Нельзя называть их ложным срабатыванием или подтверждённым заражением без новых доказательств.
- На целевом ПК Defender обнаружил в Portable ZIP v1.0.6 угрозу **Trojan:Script/Wacatac.H!ml** и поместил архив в карантин. Отдельная пользовательская проверка папки установленного приложения не зафиксировала обнаружение. Это разные проверки, и отрицательный результат папки не оправдывает ZIP.
- Google Search Console сообщил о Portable ZIP v1.0.5 и странице, ссылавшейся на него. Позднее проверка URL показала, что страница находится в индексе Google. Индексация URL не означает, что предупреждение «Проблемы безопасности» снято.
- Итог отправки запроса на повторную проверку Google в имеющейся передаче не подтверждён. Проверить актуальный статус непосредственно в Search Console.
- Дефект центрального каталога v1.0.6 подтверждён: стандартные ZIP-разборщики не читают записи, а диагностическая интерпретация с фиксированной частью 44 байта согласуется с локальными заголовками; стандартный формат требует 46 байт. Все CRC32 локальных данных совпали. Причина и инструмент упаковки пока не установлены.

### Лаборатория Hyper-V

Хост: Windows 11 Pro 26H2, сборка 26300.10075, Intel Core i5-9400F, RAM 16 ГБ. Hyper-V и аппаратная виртуализация включены. Установка выполняется с HDD, поэтому медленная работа диска ожидаема.

Создана VM VM-Test-Windows11:
- Поколение 2; 6 ГБ RAM; 2 виртуальных процессора.
- Сеть Default Switch.
- Динамически расширяемый VHDX, максимальный размер 80 ГБ:
  (host-local path omitted)
- ISO:
  (host-local filename/path omitted)
- SHA-256, вычисленный PowerShell на хосте и сверенный с опубликованным значением для этого ISO:
  3DD71E8F84BFDC0054E1C4383DB2EAC921D21952AC03B2231CB6E9610A2F7423

Первоначальная загрузка VM завершилась UEFI Boot Summary с ошибкой загрузки SCSI DVD. После временного отключения Secure Boot внутри VM установщик Windows запустился. Это наблюдаемая последовательность, но сама по себе она не доказывает окончательную причину сбоя. Secure Boot сейчас оставлен отключённым; не включать его и не менять шаблоны наугад. **Состояние виртуального TPM 2.0 в беседе не было надёжно подтверждено**: не утверждать, что он включён, пока это не проверено в параметрах VM. Виртуальный TPM Hyper-V не равен физическому TPM-чипу хоста.

В гостевой Windows установлена редакция Windows 11 Pro, выбраны регион Россия и русская клавиатура. Имя гостевого компьютера подтверждено: VM-LAB-WIN11. Имя локальной учётной записи Windows не подтверждено и не должно подменяться именем компьютера.

В гостя не передавались физические диски хоста и общие папки. Default Switch предоставляет сетевой доступ через хост. Это снижает прямое смешение сред, но не является абсолютной гарантией изоляции. Не включать общий доступ к папкам/буферу обмена и не подключать личный диск E: без отдельной необходимости.


### Последние лабораторные результаты (27.11.2026)

- Гостевая Windows: Windows 11 Pro 26H2, сборка 10.0.26300.9974; имя компьютера VM-LAB-WIN11. VoiceMeeter не устанавливался.
- Defender: служба, антивирус, real-time, Behavior Monitor и IOAV включены; Security Intelligence 1.463.492.0 (обновлено 27.11.2026 07:20:29).
- Оба архива и обе извлечённые папки прошли явные выборочные сканирования Defender без обнаружений; команды MpCmdRun завершились ExitCode=0.
- v1.0.5 штатно открывается .NET ZipFile/tar и распаковывается Expand-Archive. v1.0.6 не читается стандартными ZIP-разборщиками; ручной разбор 8 локальных записей показал совпадение всех CRC32, и файлы были извлечены без исполнения.
- Семь runtime/source-файлов каждого архива совпали побайтно с соответствующим исходным тегом. В v1.0.6 QUICK_START.txt корректно читается при явном UTF-8; прежнее искажение было ошибкой декодирования PowerShell 5.1.
- В VM без сети запущен только VBS v1.0.6. Журнал подтвердил отсутствие VoicemeeterRemote64.dll. Старт завершился до компиляции C#, API Login и основного цикла; это проверка отказа, не полный рабочий тест.
- После этой проверки пользователь самостоятельно восстановил сетевое подключение VM. Текущее состояние питания VM в этой записи не фиксируется.

### Следующие задачи лаборатории

1. Установить происхождение дефектной упаковки v1.0.6: найти исходную команду/инструмент или воспроизводимый процесс создания ZIP.
2. Проверить SmartScreen/репутацию запуска отдельно от сканирования Defender, не восстанавливая карантинный архив и не снимая защиту.
3. При необходимости провести отдельный контролируемый тест рабочего режима с установленным VoiceMeeter только после анализа и подготовки нового контрольного снимка; этот этап не был выполнен.
4. Сохранить паузу публичной раздачи Portable ZIP до разрешения предупреждений и устранения/объяснения дефекта упаковки.

### Как вести дальнейшую работу

- Общаться по-русски, давать **одно конкретное действие за раз** и ориентироваться на фактические названия элементов на экране. Не придумывать кнопки, не повторять уже пройденные шаги и не менять настройки без объяснения причины.
- Не устанавливать в гостевую Windows драйверы материнской платы, физического CPU/GPU, Realtek и прочих устройств хоста. Это виртуальное оборудование Hyper-V; использовать штатные драйверы Windows и обновления, не ставить сборники драйверов и оптимизаторы.
- Разделять подтверждённые факты, результаты CI, пользовательские наблюдения и гипотезы. Не выдавать пользовательский тест за тест, выполненный помощником.
- После завершения расследования обновить этот файл, CHANGELOG и, при необходимости, отдельные публичные заметки на двух языках. Не менять исходный код, версии, теги или релизы в рамках чисто документальной передачи.

### Безопасная проверка восстановления после очистки чатов

Не удалять старые чаты до проверки восстановления. Сначала дождаться слияния документационного PR, затем открыть новый чат и попросить прочитать [PROJECT_CONTEXT.md](https://github.com/AnAllegory/VoiceMeeter-IdleWatcher/blob/main/PROJECT_CONTEXT.md), [REPOSITORY_LINEAGE.md](https://github.com/AnAllegory/VoiceMeeter-IdleWatcher/blob/main/REPOSITORY_LINEAGE.md), [ARCHITECTURE.md](https://github.com/AnAllegory/VoiceMeeter-IdleWatcher/blob/main/ARCHITECTURE.md), [CHANGELOG.md](https://github.com/AnAllegory/VoiceMeeter-IdleWatcher/blob/main/CHANGELOG.md), [ROADMAP.md](https://github.com/AnAllegory/VoiceMeeter-IdleWatcher/blob/main/ROADMAP.md), [SECURITY.md](https://github.com/AnAllegory/VoiceMeeter-IdleWatcher/blob/main/SECURITY.md) и [AGENTS.md](https://github.com/AnAllegory/VoiceMeeter-IdleWatcher/blob/main/AGENTS.md). Попросить новый чат назвать текущий этап, подтверждённые факты и единственный следующий шаг. Удалять старые переписки только после успешной проверки и, желательно, после сохранения собственного экспорта/резервной копии истории.


## 1. Repository relationship and lineage

There is one canonical public repository:

- Public project: https://github.com/AnAllegory/VoiceMeeter-IdleWatcher
- Historical private modular workspace: https://github.com/AnAllegory/VoiceMeeter-IdleWatcher-Beta

The public repository's main branch previously contained the monolithic v1.0.1 source line. The modular implementation was developed in the private workspace through internal milestones v1.0.2, v1.0.3, v1.0.4 and v1.0.5.

The modular source baseline v1.0.5 was merged into public main through PR #10 (merge commit `5436b1ccbbd464aa43a4846af53750fafbf126e5`). The merge preserved the original public repository's commit history. The private Beta repository remains a historical workspace and is not the canonical source for future public development.

The repositories do not have asserted direct Git parent/child ancestry. The public v1.0.0 and v1.0.1 tags remain unchanged historical releases. The modular v1.0.5 baseline was integrated through PR #10 and published as the latest stable public release on 2026-11-22. The `v1.0.5` tag points to validated `main` commit `ad60060dbe45323fb7c782ba6d4aa6df6b0b502f`. The v1.0.2-v1.0.4 numbers remain internal development milestones, not separate public tags. The release includes bilingual notes and a linked Announcements discussion (#11).

The former public monolithic CI workflow was replaced with the modular workflow. Do not restore the old workflow unchanged: it validates a different source layout.

See REPOSITORY_LINEAGE.md for the timeline, module mapping and release boundary.

## 2. Purpose and non-negotiable safety rule

VoiceMeeter IdleWatcher is a Windows PowerShell automation utility. It monitors Windows idle time and display power state, and requests VoiceMeeter shutdown only when the configured idle threshold has elapsed and the display is fully Off.

Automatic shutdown requires:
- Idle threshold reached.
- Display fully Off (0).
- No pending graceful /stop request at final validation.

Display On (1), Dimmed (2), unknown or unavailable blocks automatic shutdown. After a successful pre-shutdown MacroButtons OFF write and its 1000ms allowance, all final safety conditions are rechecked immediately before Command.Shutdown.

Stopping IdleWatcher is not the same as shutting down VoiceMeeter. A normal /stop request terminates the watcher and performs cleanup; it does not itself send Command.Shutdown.

## 3. Current source files and responsibilities

- VoiceMeeter-IdleWatcher.ps1 — orchestrator, configuration loading/validation, monitoring loop, engine/API state, shutdown flow and retry policy.
- VoiceMeeter-IdleWatcher.psd1 — runtime configuration.
- VoiceMeeter-IdleWatcher.vbs — hidden launcher, explicit startup-status handling and graceful /stop.
- VoiceMeeter-IdleWatcher.Support.psm1 — logging, startup-status writing, stop signaling and immediate refresh signaling.
- VoiceMeeter-IdleWatcher.Interop.psm1 — Remote DLL discovery, C# marker replacement/compilation, API Login and session recovery.
- VoiceMeeter-IdleWatcher.MacroButtons.psm1 — single STATEONLY write path and last-write status.
- VMRIdleWatcherNative.cs — Windows idle/display/event interop and VoiceMeeter Remote API declarations.

Import order: **Support -> Interop -> MacroButtons**.

Keep the PS1, PSD1, VBS, three modules and C# source together in one application folder. Preserve tabs for code indentation.

## 4. Configuration baseline

Values verified in the current PSD1/source:

| Setting | Default | Meaning |
|---|---:|---|
| IdleMinutes | 8 | Idle threshold; valid range 1–60 |
| DebugMode | false | Detailed per-probe/per-write and loop diagnostics |
| ShutdownCommandLimit | 3 | Bounded successful, unconfirmed Shutdown commands per engine run |
| CheckIntervalSec | 10 | Main monitoring interval |
| RetryIntervalSec | 30 | Retry interval after relevant API errors |
| EngineAbsentProbeIntervalSec | 3 | Probe interval while engine is absent |
| DisplayNotificationTimeoutSec | 5 | Initial display-notification timeout |
| PostShutdownProbeIntervalSec | 1 | Prompt probe after Shutdown |
| PostShutdownRestartProbeIntervalSec | 3 | Probe interval while waiting for restart |
| PostShutdownConfirmationTimeoutSec | 5 | Stop confirmation window |
| ApiSessionRecoveryRetryIntervalSec | 5 | API session recovery interval |
| StopWaitTimeoutSec | 20 | Graceful stop wait |
| MacroButtonLogicalIndex | 1 | Remote API logical button index; -1 disables it |
| MacroButtonSyncIntervalSec | 10 | Periodic indicator write interval |
| MaxLogSizeBytes | 512000 | Primary log size threshold |
| FallbackMaxLogSizeBytes | 2097152 | Fallback log size threshold |

Numeric and named configuration values are bounded and validated at startup. STATEONLY mode is not a PSD1 setting. Keep `DebugMode = false` for normal operation; `true` enables high-volume diagnostic traces and can trigger log rotation quickly. The default primary and fallback log thresholds are 500 KB and 2 MB.

## 5. Critical implementation contracts

### PowerShell and module structure

- Windows PowerShell 5.1 compatibility is mandatory. Do not introduce PowerShell 7-only syntax or dependencies.
- Keep import order Support -> Interop -> MacroButtons.
- Keep code indentation tabs, not spaces.
- Keep the C# path marker __VOICEMEETER_DLL_PATH__ exactly once inside the verbatim string in VMRIdleWatcherNative.cs.
- Interop reads that C# file as UTF-8, doubles embedded quotes in the selected DLL path and replaces the marker before compiling.
- Select VoicemeeterRemote64.dll or VoicemeeterRemote.dll according to the PowerShell watcher process architecture, not guessed VoiceMeeter process bitness.
- Preserve the existing VBS launcher contract, startup status, single-instance mutex, named events, display notifications, API recovery, retry limits and cleanup paths.

### MacroButtons

- One centralized writer only: Invoke-MacroButtonStateSync.
- STATEONLY is fixed to 0x00000002 inside VoiceMeeter-IdleWatcher.MacroButtons.psm1.
- No GetStatus readback and no MacroButton_IsDirty call.
- Logical ID defaults to 1; -1 disables this optional feature.
- Synchronization errors remain non-fatal.
- API return code 0 means the write was accepted; it is not a UI readback.
- Desired, LastAccepted, WriterStatus and LastAcceptedAt are distinct. WriterStatus is the last writer result/status, not live API health. LastAccepted is not proof of the current visible button state.

### API availability gate (introduced in v1.0.5; retained in v1.0.6)

Periodic and manual-refresh writes require both a known API state and a confirmed running VoiceMeeter engine. A known-stopped state (IsParametersDirty = -2) means the server is unavailable, not that an OFF write can be sent. In this state, no repeated write is attempted and the last API-accepted indicator state is retained.

At startup or recovery, a Login result that indicates there is no running engine does not cause an initial OFF write. When the engine later becomes available, the watcher asserts ON.

### Automatic shutdown sequence (v1.0.4, retained in v1.0.6)

1. Check idle threshold, display Off and no pending /stop.
2. Attempt STATEONLY OFF while the API is available.
3. If OFF is accepted, wait 1000ms for the MacroButtons application to process its display-state polling notification.
4. Repeat idle, display and /stop checks immediately before Command.Shutdown.
5. If validation fails, cancel Shutdown and restore ON when possible.

The wait is not a readback. If MacroButtons is disabled or the optional OFF write fails, the wait is skipped and MacroButtons remains non-fatal. The final safety validation is still mandatory.

## 6. Maintainer-reported runtime evidence

The following are observations reported by the maintainer from the target Windows PC. They are not tests executed by GitHub Actions or by an external reviewer.

### Earlier evidence and the reason for v1.0.4

A prior v1.0.3 automatic-shutdown log recorded STATEONLY OFF accepted at 14:47:51.073 and Shutdown sent at 14:47:51.098, only 25ms later. The maintainer reported that the visible indicator had not extinguished before VoiceMeeter closed. This supported a timing-race hypothesis and led to the v1.0.4 1000ms allowance. The exact UI scheduling was not measured.

### v1.0.4 evidence and the reason for v1.0.5

The v1.0.4 log showed:
- 15:39:19.644 — OFF accepted.
- 15:39:19.651 — 1000ms allowance started.
- 15:39:20.669 — final safety validation passed.
- 15:39:20.687 — Shutdown returned code 0.
- 15:39:21.741 — engine stop confirmed.
- 15:39:30.801 — a redundant OFF write was attempted after the API had returned -2.

The last item led to the v1.0.5 write gate.

### v1.0.5 API transition and automatic shutdown test (2026-11-22)

The maintainer's v1.0.5 log recorded an engine/API availability transition:
- 16:00:38.322 — Remote API available.
- 16:00:38.327 — engine availability confirmed.
- 16:00:38.410 — MacroButton 1 ON accepted.
- 16:01:28.554 — API reported no server (-2); the watcher logged that OFF could not be sent and the last accepted state was retained.
- 16:01:42 — graceful watcher cleanup completed and the single-instance mutex was released.

A subsequent automatic-shutdown cycle recorded:
- 16:09:13 — display fully Off.
- 16:14:13.513 — idle threshold reached and MacroButton 1 OFF accepted.
- 16:14:13.519 — 1000ms refresh allowance started.
- 16:14:14.537 — final idle/display/stop validation passed.
- 16:14:14.557 — Command.Shutdown returned code 0.
- 16:14:15.617 — engine stop was confirmed.
- 16:14:24.642 — Remote API reported no server.
- 16:16:38.743 — user activity detected.
- 16:16:48.773 — display reported On.

After waking the PC, the maintainer visually confirmed that MacroButton 1 was not lit and VoiceMeeter was not running.

**What this proves:** the OFF write was accepted before Shutdown; the 1000ms wait and final revalidation occurred in the logged order; Shutdown succeeded; the engine stopped; and the indicator was OFF after the PC was awake again.

**What it does not prove:** the exact visual instant when the MacroButtons window extinguished the button relative to engine shutdown. The maintainer could not observe the button while the display was Off. There is no API readback in this design.

### v1.0.6 maintenance release (merged and target-PC validated 2026-11-24)

The v1.0.6 changes were merged through PR #13 (merge commit `c71b20d6f4b6987be3b66758073fe325fddb4209`) and contain three maintenance changes:

- The periodic status snapshot is emitted on the first main-loop pass, then only when at least 300 seconds have elapsed since the previous snapshot. The main monitoring loop remains at its configured interval (10 seconds by default); the MacroButtons synchronization interval is separate and unchanged.
- The diagnostic `Desired` summary now reports OFF only when the watcher has an accepted OFF write pending its own shutdown. If VoiceMeeter is confirmed stopped and no pre-shutdown OFF was accepted, the snapshot reports that writes are paused and the last accepted API state is retained.
- The temporary pending-shutdown marker is cleared when engine stop is confirmed or a successful API re-login confirms the engine state. The last API-accepted state remains independent; Remote API writes, API gates and shutdown eligibility are unchanged.

The maintainer-reported target-PC test on 2026-11-24 confirmed an immediate first snapshot at 15:45:23.754; five subsequent intervals of 300.332s, 300.378s, 300.379s, 300.370s and 307.692s; STATEONLY OFF accepted at 16:06:45.339; the 1000ms allowance; final validation passed at 16:06:46.394 (idle=482s, DisplayState=Off, StopRequested=False); Command.Shutdown return code 0; engine stop confirmed at 16:06:47.458; and API/engine recovery with MacroButton ON accepted at 16:10:22.892. The successful API return confirms command acceptance, not visual UI readback. Sleep/Wake event ordering, /stop arriving after Shutdown dispatch while the API is still responding, and VoiceMeeter starting when idle is already satisfied and the display is Off remain open observation scenarios, not confirmed defects or completed tests.

## 7. Accepted limitations and scope decisions

### Manual VoiceMeeter Exit

When VoiceMeeter is closed manually, the API server may disappear before the watcher can deliver STATEONLY OFF. After IsParametersDirty = -2, the watcher cannot send a command through that absent server. v1.0.5 now avoids futile writes and retains the last accepted indicator state. When VoiceMeeter becomes available again, the watcher asserts ON.

This is an accepted API lifecycle limitation, not a reason to add an independent writer.

### Deliberately not implemented

- VoiceMeeter process polling or WMI process monitoring.
- Process.Exited subscriptions as a way to write after API teardown.
- A second MacroButtons writer.
- GetStatus or MacroButton_IsDirty readback/polling in the watcher.
- A configurable STATEONLY bitmode.
- DLL selection based on guessed VoiceMeeter process bitness.

Any proposal to revisit these decisions must identify a reproducible problem and preserve the single-writer/API-availability model unless the maintainer explicitly approves a new design.

## 8. CI and validation

The public modular workflow is .github/workflows/powershell-check.yml. It runs on pushes to main and pull requests targeting main. See the public repository's [Actions page](https://github.com/AnAllegory/VoiceMeeter-IdleWatcher/actions) for the latest main-branch validation result.

The workflow performs:
- Windows PowerShell 5.1 parsing for the main script and PowerShell modules.
- Static source-contract checks for independent API-session recovery after -1, the separate -2 no-server path, dedicated retry-timer behavior and startup import diagnostics.
- Static project-contract checks for the v1.0.6 version, the 1000ms sequence, final safety validation, the STATEONLY invariant, no-readback contract, API write gates, diagnostic-summary semantics, pending-marker lifecycle and 300-second status-snapshot cadence.
- Tab-indentation checks for source files.
- C# interop compilation after the DLL marker is replaced with a placeholder path.
- VBS invalid-argument validation without launching the watcher.
- PSScriptAnalyzer 1.25.0 on the main script and PowerShell modules; Error-level findings fail CI, while Warning and Information findings are reported but non-blocking.

It does **not** launch the watcher, connect to a real VoiceMeeter instance, exercise Remote API sessions or test the visible MacroButtons UI/display hardware.

Always distinguish static CI, source inspection and maintainer-reported runtime behavior.

## 9. Documentation map

- README.md and README.ru.md — user-facing overview, requirements, configuration and start/stop instructions.
- REPOSITORY_LINEAGE.md — history of the public monolithic source and its modular development workspace.
- ARCHITECTURE.md — module boundaries, state flow and safety contracts.
- CHANGELOG.md — public change history and published release records, including v1.0.6.
- PROJECT_CONTEXT.md — this handover, source invariants and runtime evidence.
- GROK_REVIEW_BRIEF.md — historical technical review request and its disposition.
- AGENTS.md — mandatory rules for future review and maintenance.
- ROADMAP.md — current project status, follow-up observations and deliberate non-goals.
- SECURITY.md — vulnerability reporting guidance and safe handling of diagnostic material.
- CONTRIBUTING.md and CONTRIBUTING.ru.md — contributor workflow, development requirements and project safety contracts.
- .github/ISSUE_TEMPLATE/ and .github/PULL_REQUEST_TEMPLATE.md — structured issue and pull-request forms.
- RELEASE_NOTES_v1.0.5.md — published stable-release description and verification notes.
- RELEASE_NOTES_v1.0.6.md — final bilingual maintenance-release notes, static CI result and target-PC runtime evidence.
- LICENSE — MIT license terms.

This repository is the canonical documentation and source location. Keep the bilingual guides and project records synchronized with implementation changes.

## 10. Working rules for future assistance

- Communicate in Russian unless the maintainer asks otherwise.
- Use the actual current source files and workflow as the implementation truth.
- Treat public main as the canonical source baseline. Review proposed changes through pull requests before merging; use the private Beta repository only as historical lineage context.
- Give one concrete user instruction at a time.
- Do not ask for information already recorded in this handover or supplied in the current conversation.
- Do not claim a runtime test was executed by the assistant. Attribute local test results to the maintainer.
- Keep documentation consistent in English and Russian where both versions exist.
- Do not create or move public tags, or publish releases, unless the maintainer explicitly authorizes the release action.


## 11. Security and distribution investigation (2026-11-25 to 2026-11-27)

This section separates documented observations from unresolved explanations. It is not a security verdict.

### Timeline and established observations

- **2026-11-24:** v1.0.6 source integration and maintenance release were published. Static CI passed and the maintainer reported target-PC runtime validation. The Portable ZIP was initially published as a release artifact.
- **2026-11-25:** The maintainer reported a Google Search Console Security Issues warning involving the v1.0.5 Portable ZIP and a page that linked to it. The maintainer also reported a Microsoft Defender detection on the downloaded v1.0.6 Portable ZIP: Trojan:Script/Wacatac.H!ml; Defender quarantined the archive.
- A separate custom scan of the installed application folder completed with no recorded detection. This is not equivalent to scanning the original ZIP and does not establish that the archive is safe.
- The public ZIP download path and website download links were withdrawn. The website and both READMEs now display a bilingual, evidence-limited warning. Ready-to-run distribution remains paused.
- During a later Search Console URL inspection, the maintainer saw that the project page was indexed by Google. URL indexing is not the same as a clean Security Issues report, a successful review request or the removal of a security warning.
- The maintainer opened the Search Console Security Issues area and attempted to request a review. One form attempt was blocked by the required acknowledgement field. The final submission status and Google's final decision are not established by the repository evidence available at this handover date; check the live Search Console property before reporting a result.

### Evidence boundaries

| Question | Current evidence | What remains unproven |
|---|---|---|
| Did Google flag the v1.0.5 Portable ZIP / linking page? | Reported in Search Console and documented on the site and in repository notices. | The exact underlying Google classifier reason and final review outcome. |
| Did Defender detect v1.0.6 Portable ZIP? | Yes; Trojan:Script/Wacatac.H!ml was reported and the downloaded archive was quarantined on the maintainer's Windows 11 PC. | Whether this is a true positive, false positive or packaging/heuristic interaction. |
| Did a separate folder scan detect the same threat? | The maintainer reported no detection event in a separate custom scan of the installed application folder. | This does not clear the ZIP, the extracted contents, every file or every execution path. |
| Has the same archive been tested in a clean guest? | Yes. Both exact archives and extracted folders were scanned in the clean Windows 11 guest with Defender protections enabled; no detections were reported there. | This does not negate the host Wacatac detection or prove package safety; full working-mode runtime testing remains open. |
| Is there a confirmed ZIP layout defect? | Yes. The v1.0.6 central-directory records have a reproducible non-standard 44-byte fixed layout instead of the standard 46-byte structure; local records pass CRC32. | The exact packaging tool/process that produced the defect remains unknown. |
| Is the source proven safe? | Static CI and prior source review/target-PC validation exist. | CI is not malware analysis and does not certify packaged archives or prove absence of malicious behavior. |

### Required handling

- Do not run historical Portable ZIPs on the host.
- Do not disable Defender, bypass a warning or restore a quarantined archive.
- Keep the public ZIP distribution pause and bilingual warning until the maintainer makes a new, evidence-based decision.
- Record exact artifact provenance, version, filename, byte size and SHA-256 before comparing results.
- Preserve the distinction between archive scan, extracted-folder scan, individual-file scan, static source review and runtime execution.
- If Defender detects an item, record the threat name, affected path, action, time and Security Intelligence version. Do not restore it merely to continue.
- Do not infer that a page being indexed means Google has cleared the security issue.

## 12. Hyper-V investigation lab — host and guest record (created 2026-11-26/27)

### Host

- Windows 11 Pro 26H2, OS build 26300.10075.
- Intel Core i5-9400F; 16 GB RAM.
- Hyper-V was enabled through Windows Features; CPU virtualization was already enabled.
- The user reports that the E: storage device is an HDD, so guest installation and updates may be slow.

### Virtual machine configuration

| Setting | Recorded value |
|---|---|
| Hyper-V VM name | VM-Test-Windows11 |
| Generation | 2 |
| Startup memory | 6144 MB; dynamic memory was not selected in the wizard |
| Virtual processors | 2 |
| Virtual switch | Default Switch |
| Virtual disk | Dynamically expanding VHDX, maximum 80 GB |
| Virtual disk location | Host-local path intentionally omitted from this public handover. |
| Installation media | Windows 11 Client x64, Russian, build 26300.9457; local filename/path omitted. |
| ISO SHA-256 | 3DD71E8F84BFDC0054E1C4383DB2EAC921D21952AC03B2231CB6E9610A2F7423 |

The maintainer computed the ISO SHA-256 with PowerShell and reported that it matched the Microsoft-published hash checked during download. The ISO is an installation medium; Windows itself is installed inside the VHDX. The dynamically expanding 80 GB value is a maximum virtual size, not 80 GB preallocated on E:.

### Boot and security settings

The initial Generation 2 boot attempt displayed a UEFI boot summary in which the SCSI DVD boot loader failed; the empty virtual disk and unavailable network boot image were also listed. After Secure Boot was temporarily disabled in this VM's settings, Windows Setup proceeded to the language-selection screen. This establishes the observed sequence, not a fully isolated root-cause diagnosis.

Current handover facts:
- Secure Boot was left **disabled inside this VM** as the workaround that allowed Setup to proceed. Do not imply that this is the preferred final hardening state.
- The Secure Boot template had been set to **Microsoft Windows** before the failed boot.
- **Virtual TPM 2.0 status was not positively verified in the conversation.** Do not state that it is enabled. If Windows 11 requirements or a later test depends on it, inspect the separate TPM checkbox in VM Security settings and record its actual state. A Hyper-V virtual TPM is a guest virtual device and is not the same thing as a physical TPM chip in the host.
- The VM uses Default Switch, so the guest has network connectivity through the host's connection. This is not an independent physical network connection.
- No host physical disk was passed through and no host shared folder was intentionally configured. Do not describe the VM as an absolute security boundary.

### Guest installation progress at last handover

- Windows 11 Pro was selected in Windows Setup.
- The guest region was set to Russia and the keyboard to Russian.
- The guest computer name is confirmed as VM-LAB-WIN11. The local Windows account name is not confirmed in this record.
- OOBE and Windows Update were completed before the archive tests documented below.
- No third-party hardware-driver bundles, optimization utilities or additional antivirus products have been installed as part of the recorded lab preparation.

### Minimal lab policy

Use Windows Update, Defender platform/security-intelligence updates and inbox Hyper-V virtual-device drivers. Do not install host motherboard, physical CPU, GPU, Realtek or other OEM drivers into this guest. Do not add unnecessary developer tools or applications. Keep Defender enabled. Do not enable host folder sharing or attach personal physical disks for convenience.

## 13. Remaining actions for the security investigation

The clean-guest preparation, Defender scans of both exact historical ZIPs and extracted folders, archive parsing/comparison, seven-file byte-for-byte tag comparisons, manual source review and limited missing-DLL fail-fast test are complete.

The following questions remain open:

1. Test Microsoft SmartScreen/launch reputation separately; the absence of an Edge download warning during file download was not a launch-reputation test.
2. Identify the exact ZIP writer/tool or reproduce the packaging process that created the v1.0.6 central-directory defect.
3. If a controlled runtime test is later approved, install VoiceMeeter in a fresh checkpointed guest and observe the working mode with Process Monitor/ETW. This has not been performed.
4. Verify the Authenticode publisher/signature of the VoiceMeeter Remote API DLL in a controlled working installation.
5. Clarify the host Wacatac detection rationale and the Google Search Console warning/review outcome.

Keep public Portable ZIP distribution paused. Do not restore quarantined copies, disable Defender or infer a false positive from the clean-guest results.

## 14. Recovering project continuity after chat cleanup

This handover was compiled from the canonical repository documents and PR history, available Library files, and the current conversation. It is not a complete archive or transcript of every previous chat; the Files search available for this task surfaced Library files, not arbitrary full chat transcripts. Treat unrecorded historical details as unknown until they are recovered from an export or another primary source.

The repository, not the chat list, should be the durable record. Before deleting old chats:

1. Merge the documentation update and verify that PROJECT_CONTEXT.md is readable on GitHub.
2. Start a new chat and ask it to read this file first, then REPOSITORY_LINEAGE.md, ARCHITECTURE.md, CHANGELOG.md, ROADMAP.md, SECURITY.md and AGENTS.md.
3. Ask the new chat to report the canonical repository/release, unresolved security questions, exact Hyper-V lab state and the single next action. Correct any discrepancy while the old chats are still available.
4. Keep a local/exported copy of important conversations or the handover if you want an additional fallback.
5. Only then decide whether to delete old conversations.

A new chat may need the repository URL or a copy of this document if it does not have repository access. Do not assume that deleting chats automatically gives a new chat access to every repository or file.


## 15. Additional operational log reviewed (2026-11-25/26)

A saved maintainer-provided v1.0.6 log was inspected during this handover update. This is a log review, not an assistant-executed runtime test.

- **2026-11-25 16:52:59:** The recorded graceful stop completed its cleanup path: the API accepted MacroButton ON, Logout succeeded, display notifications and named events were closed, and the single-instance mutex was released. This is a clean-stop sequence in the available log.
- **2026-11-26 01:14:28:** A v1.0.6 start was recorded. The watcher found the 64-bit Remote API DLL, prepared graceful stop, observed DisplayState=On and successfully logged in; the initial status reported API available and VoiceMeeter running.
- **2026-11-26 12:32:29:** A second v1.0.6 start was recorded. The first status snapshot followed immediately at 12:32:30.743. It reported API available, VoiceMeeter running and DisplayState=1 (On).
- Subsequent snapshots were recorded at approximately five-minute intervals through 14:47:41.486. The measured intervals in this log ranged from about 300.324 to 300.784 seconds, consistent with the v1.0.6 300-second snapshot cadence.
- Across the available snapshots, DisplayState remained 1 (On), ShutdownSentThisIdle remained False and ShutdownCommandsSinceLastEngineStop remained 0. Therefore this log does **not** contain an automatic-shutdown test; the display-On safety gate correctly kept shutdown ineligible.
- No ERROR, WARN, WARNING or FATAL entries were present in this saved log.

The log records two starts but does not establish why the earlier watcher session ended or what prompted the later start. A maintainer-reported manual restart is a possible explanation, but the log alone cannot prove it. This record must not be used to claim that the display-Off shutdown path was tested on 2026-11-26.



## 16. Security investigation update — 2026-11-27

This section supersedes the earlier clean-guest pending statements in sections 11-13. The bilingual historical ZIP audit reports now contain the full dated addendum.

- The updated Hyper-V guest is Windows 11 Pro 26H2 build 10.0.26300.9974. Defender service, antivirus, real-time protection, behavior monitoring and IOAV were enabled; Security Intelligence was 1.463.492.0.
- Both exact historical ZIPs and both extracted folders were explicitly scanned. MpCmdRun completed with exit code 0 and reported no threats found in the guest. This does not negate the host Wacatac detection or clear either package for distribution.
- v1.0.5 was read and extracted by standard ZIP tools. v1.0.6 remains malformed: standard readers fail to enumerate/extract its central directory; all eight manually parsed local records passed CRC32 and were extracted without running their contents.
- Seven runtime/source files in each archive match their corresponding release tag byte-for-byte. Between v1.0.5 and v1.0.6, only the main PS1 and PSD1 files differ; five implementation files are identical. The PSD1 values are unchanged; the PS1 differences are the v1.0.6 maintenance changes described in the audit addendum.
- The v1.0.6 QUICK_START.txt displays correctly when explicitly read as UTF-8. Earlier garbling came from PowerShell 5.1 default decoding.
- A limited VBS-driven v1.0.6 test in the guest, with guest networking disconnected and no VoiceMeeter installed, produced the logged missing VoicemeeterRemote64.dll failure. Control flow stops before C# compilation, VoiceMeeter API Login, the main loop and Command.Shutdown. This is not a full working-mode test.
- Manual review of all seven source files found no direct networking/download, Defender modification, credential/browser/clipboard collection, process injection, registry/service/task/Run-key persistence or similar mechanisms. The review did identify two noteworthy trust/heuristic features: hidden PowerShell launched with -ExecutionPolicy Bypass, and a Remote API DLL selected from registry/standard paths without Authenticode verification. Neither proves malware or explains Wacatac.
- The current main workflow tests/parses source and compiles C#; it does not package ZIPs. No packaging recipe was found in the inspected current main tree; the historical gh-pages ZIP commits included a commit that also changed index.html (theme color, dark-theme CSS and download links), followed by a ZIP-only replacement. The source of the 44-byte central-directory defect remains unknown.
- Remaining unresolved: host Defender detection rationale, Google Search Console classifier/review outcome, v1.0.6 packaging tool/root cause, SmartScreen reputation, and full runtime behavior with VoiceMeeter installed. Keep public ZIP distribution paused.

## 17. Repository and hosted-runner scan review — 2026-11-29

### Merged site and documentation changes

- PR #39 clarified on the homepage that the project-built, ready-to-run Portable ZIP distribution is paused, while GitHub-generated branch/tag source archives are a separate category and are not approved Portable packages. The navigation label changed from Quick start to Distribution status while retaining the existing anchor.
- PR #40 corrected the Russian README's v1.0.6 target-PC test date to 2026-11-24 and clarified that API command acceptance is not visual MacroButtons readback.
- PR #41 grouped user/contributor documentation separately from maintainer and historical records in both READMEs and added the Russian shutdown guide link.
- PR #42 updated the homepage sitemap lastmod date to 2026-11-29.
- PR #43 clarified that the 26 November hosted-runner Defender attempt did not capture scan completion and kept it explicitly inconclusive in both audit reports.
- PR #45 added the confirmed 29 November run #15 result and protection limitations to both audit reports and updated the homepage captions; Pages deployment run #37 completed successfully.
- PR #46 updated this handover and the Unreleased changelog with run #15, the Codex finding status and the evidence boundaries.
- PR #47 pinned both public audit-report workflow links to the reviewed commit, so automatic branch deletion after PR #22 could not break them.
- PR #48 corrected the PR #22 readiness wording in this handover and recorded the site-link correction in the changelog.
- PR #22 merged the historical inspection workflow into `main` (merge commit `8817463fd849b710677a97f6508790729a6b0c5d`). Both PR-head checks passed before merge, and main CI run #171 passed on the merge commit. The source branch was deleted after merge.
- No runtime source, tags, releases or Portable ZIP artifacts were changed by these documentation/site/workflow-maintenance PRs.


### PR #22 — historical ZIP security workflow review

PR #22 was merged into `main` on 2026-11-29 (merge commit `8817463fd849b710677a97f6508790729a6b0c5d`). The PR added only `.github/workflows/historical-zip-security-review.yml`; the temporary source branch was deleted after merge. The workflow now supports manual execution from the GitHub Actions page by selecting the default `main` branch and running `Historical Portable ZIP security scan`. The scan logic and its evidence limitations remain as follows:

- **History-fetch concern (P1): not reproduced in the recorded run.** The 2026-11-26 run #45856043583 logged checkout depth 1, then successfully ran `git fetch --no-tags origin gh-pages`. The historical source commit was available, and both ZIP Git blobs were recovered. Do not describe the workflow as having failed to retrieve history in that run. The review suggestion to force `fetch-depth: 0` is not established as necessary by this evidence.
- **Defender completion concern (P2): fixed and tested for the updated workflow.** The 26 November run #12 still has an evidence gap: `Start-MpScan` returned at 16:09:32.5120754Z and `Get-MpThreatDetection` was queried at 16:09:32.5444993Z, about 32 ms later, without a captured completion/cancellation event. The updated workflow correlates event 1000 with event 1001 or 1002 by Scan ID before reading detection history. Run #15 (46238784871) recorded matching start/completion events and queried detection history only afterward. The earlier run remains inconclusive; the new run validates the revised sequence.
- Microsoft documents Windows Defender Operational event 1000 as scan started, 1001 as scan finished, and 1002 as scan stopped before completion. The updated workflow now correlates these events by Scan ID, reads detection history only after event 1001, and treats cancellation, missing events, timeout or unavailable history as inconclusive.
- The 26 November hosted-runner run #12 also showed real-time protection, behavior monitoring and IOAV disabled. Its immediate empty detection-history query, performed about 32 ms after `Start-MpScan` without a captured completion/cancellation event, is not a confirmed completed scan. Do not conflate it with the separately confirmed 29 November run #15 below.


### Updated workflow run #15 — 29 November 2026

- The revised workflow completed successfully on Windows Server 2025 Datacenter: [Actions run #46238784871](https://github.com/AnAllegory/VoiceMeeter-IdleWatcher/actions/runs/46238784871).
- Defender Operational event 1000 and event 1001 shared Scan ID `{F1DA52F5-EFD0-47B2-843A-BD145AB04E4D}`. The script queried `Get-MpThreatDetection` only after event 1001 and found no matching entries for the scanned working directory. The workflow recorded `DEFENDER_SCAN_STATUS=COMPLETED`.
- The runner reported Defender service/antivirus enabled, but real-time protection, behavior monitoring and IOAV disabled. Security Intelligence was 1.463.522.0 (updated 2026-11-29 01:30:57). This is a bounded completed custom scan on that hosted runner, not an equivalent fully protected Windows 11 test or safety certificate.
- The same run passed ZIP validation: v1.0.5 standard central-directory checks passed; v1.0.6 retained the confirmed standard-layout defect, with all eight local CRC32 checks passing and the diagnostic 44-byte interpretation matching all entries.
- The PR-head Windows PowerShell 5.1/project-contract workflow and PSScriptAnalyzer also passed (run #46238788000). Both Codex review threads were answered; P1 was closed as not reproduced and P2 was closed after the corrected event-correlation logic passed the hosted run.

### Evidence that remains separate

The maintainer's later clean Windows 11 guest tests are a separate evidence set. Both exact ZIPs and extracted folders received explicit MpCmdRun scans with ExitCode=0 and no threats reported; the guest had Defender real-time protection, behavior monitoring and IOAV enabled with Security Intelligence 1.463.492.0. These remain bounded negative results for that guest only. They do not explain the host Wacatac detection, certify the packages, or justify resuming distribution.

The merged PR #22 head (`4ac893ceb20b2fb673c491184c3fd76fa9d7cd48`) contains the reviewed workflow and the merged `main` history. Its PR-head historical-package workflow run #15 and CI run #46238788000 both passed; the latest Codex review of the pre-merge workflow commit (`36e33539e116dcf42a75fc8e5ebf426d9786dedf`) reported no major issues, and both review findings were resolved. Main CI run #171 passed on merge commit `8817463fd849b710677a97f6508790729a6b0c5d`. The workflow can now be triggered manually through `workflow_dispatch`; no new manual scan has been run as part of this documentation update. These results do not make either ZIP Defender-clean, certify the packages, explain the host Wacatac detection or resolve the Google Search Console warning. Keep historical Portable ZIP distribution paused. No conclusion of malware or false positive is made.

## 18. Source maintenance review and merge — 2026-12-28

### Confirmed source correction

- The periodic API health probe already called IsParametersDirty(), but an unexpected -1 result only invalidated the API state. The actual Logout/re-login path was inside the shutdown-eligibility branch, which required the idle threshold and DisplayState=Off. A client-session error during normal active use could therefore remain unrecovered indefinitely.
- The watcher now resets the client session after -1 and schedules a fresh Login independently of idle duration and display state.
- API recovery uses a dedicated $nextApiSessionLoginAttempt timer. The existing $nextApiAttempt remains responsible for shutdown/idle timing; activity-driven idle-cycle resets cannot erase the API recovery backoff.
- The -2 no-server path is intentionally unchanged: it does not force Logout, blocks MacroButtons writes while the server is absent, and continues probing for the server to return.
- Required Interop/MacroButtons imports now happen after Support logging is initialized. Import failures are written to the log and reported to the VBS launcher as FAILED.
- The final idle/display/STOP validation, 1000ms MacroButtons allowance, single-writer STATEONLY rule, no-readback rule, and resource-cleanup design are preserved.

### Validation boundary

- PR #52 was merged into public `main` on 2026-12-28 (merge commit `3cccac5718f29746ac1301546e0eff57479144ad`).
- The required `static-checks` job passed in [Actions run #181](https://github.com/AnAllegory/VoiceMeeter-IdleWatcher/actions/runs/52168649871), including Windows PowerShell 5.1 parsing, project source contracts and PSScriptAnalyzer.
- This workflow is static: it does not run VoiceMeeter or simulate a real Remote API error/recovery. A target-PC runtime check of the new -1 recovery path remains required.
- The v1.0.6 release tag and published release remain unchanged. This maintenance correction is not a new release.
- The existing Portable ZIP distribution pause and unresolved security investigation are unchanged.
