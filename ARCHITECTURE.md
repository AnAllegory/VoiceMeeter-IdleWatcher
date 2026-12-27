# Architecture / Архитектура

[English](#english) | [Русский](#русский)

<a id="english"></a>
## English

This document describes the modular source structure integrated into public `main`. The latest official stable release remains v1.0.6; that release passed static CI and maintainer-reported target-PC runtime validation on 2026-11-24. Since that release, [PR #52](https://github.com/AnAllegory/VoiceMeeter-IdleWatcher/pull/52) (merged 2026-12-28) added independent recovery after IsParametersDirty = -1 and improved startup import-failure diagnostics. Its Windows PowerShell 5.1 static workflow passed in [Actions run #181](https://github.com/AnAllegory/VoiceMeeter-IdleWatcher/actions/runs/52168649871), but the new recovery behavior still requires target-PC runtime validation. The immutable `v1.0.6` tag and stable GitHub Release were published on 2026-11-24; the release notes remain available from the [GitHub Release](https://github.com/AnAllegory/VoiceMeeter-IdleWatcher/releases/tag/v1.0.6). The Portable ZIP originally published from `gh-pages` was withdrawn from the public download path on 2026-11-25. Ready-to-run ZIP distribution is temporarily paused while the reported Google Search Console and Microsoft Defender detections are investigated. GitHub-generated source archives may remain accessible, but they are not project-built Portable packages or an approved runtime distribution during this pause. It follows the earlier monolithic implementation and uses a CI workflow aligned with the modular source layout. See docs/archive/history/REPOSITORY_LINEAGE.md for the project history. The current source files define the implementation if any wording here becomes stale.

### Modules and ownership

The main PS1 is the orchestrator. It loads and validates PSD1 configuration, imports the modules in the required order and owns the monitoring/shutdown state machine.

| Component | Responsibility |
|---|---|
| VoiceMeeter-IdleWatcher.ps1 | Orchestration, engine state, idle/display gates, shutdown/retry logic, lifecycle coordination |
| VoiceMeeter-IdleWatcher.psd1 | Validated configuration values |
| VoiceMeeter-IdleWatcher.Support.psm1 | Logging, startup status, stop and immediate-refresh signaling |
| VoiceMeeter-IdleWatcher.Interop.psm1 | Remote DLL discovery, C# source substitution/compile, API Login recovery |
| VoiceMeeter-IdleWatcher.MacroButtons.psm1 | Single STATEONLY writer, last accepted state and last write result |
| VMRIdleWatcherNative.cs | Windows display/idle/events and VoiceMeeter Remote API native declarations |
| VoiceMeeter-IdleWatcher.vbs | Hidden PowerShell launcher, startup-status handling and graceful /stop |

Import order is **Support -> Interop -> MacroButtons**. Keep the PS1, PSD1, VBS, three PowerShell modules and C# source together.

### Main lifecycle

```mermaid
flowchart TD
    A[Start VBS launcher] --> B[Launch hidden PowerShell watcher]
    B --> C[Load PSD1 and validate configuration]
    C --> D[Import Support then Interop then MacroButtons]
    D --> E[Initialize native interop and API state]
    E --> F[Monitoring loop]
    F --> G[Probe engine/API and update indicator when writes are allowed]
    F --> H[Read idle duration]
    F --> I[Read display power state]
    G --> F
    H --> J{Idle threshold reached?}
    I --> K{Display fully Off?}
    J -->|No| F
    K -->|No| F
    J -->|Yes| L{Both conditions true and no STOP?}
    K -->|Yes| L
    L -->|No| F
    L -->|Yes| M[Pre-shutdown MacroButtons OFF attempt]
    M --> N{OFF accepted?}
    N -->|Yes| O[Wait 1000 ms]
    N -->|No or feature disabled| P[Skip optional UI allowance]
    O --> Q[Final idle display STOP validation]
    P --> Q
    Q --> R{Still safe?}
    R -->|No| S[Cancel shutdown; restore ON when possible]
    R -->|Yes| T[Send Command.Shutdown]
    S --> F
    T --> U[Confirm engine stop or observe restart]
    U --> F
    V[External API teardown / manual Exit] --> W[Do not write to unavailable server]
    W --> X[Retain last API-accepted indicator state]
```

### Shutdown safety gate

An automatic shutdown command is permitted only when all required safety conditions remain true at the final validation immediately before dispatch:

- The Windows idle threshold is reached.
- The display is fully Off (0).
- No graceful /stop request is pending.

On (1), Dimmed (2), unknown or unavailable display state blocks shutdown. The final validation occurs after the 1000ms refresh allowance when the optional STATEONLY OFF write succeeded. If a condition changes during the wait, shutdown is cancelled and ON is restored when the Remote API still permits it.

Stopping the watcher does not issue Command.Shutdown.

### Remote API and MacroButtons state

The Remote API is the authority for writes. A successful Login does not alone prove that the VoiceMeeter engine is running; the engine is probed separately.

MacroButtons is optional and non-fatal. Its module owns the only STATEONLY write path:

- STATEONLY is fixed to 0x00000002 inside VoiceMeeter-IdleWatcher.MacroButtons.psm1.
- The default logical button index is 1; -1 disables the feature.
- ON is asserted while the engine is confirmed available.
- OFF is attempted before an IdleWatcher-issued automatic shutdown, while the API is still available.
- Periodic synchronization and explicit refresh require both known API state and a confirmed running engine.
- When IsParametersDirty = -2 confirms that the server is unavailable, no periodic/manual OFF write is attempted. The last API-accepted indicator state is retained.
- When engine stop is confirmed, the temporary pending-shutdown marker is cleared. LastAccepted remains separate and continues to report the last API-accepted write.
- On graceful watcher stop, ON is asserted only if the API confirms the engine is available. If not, the last accepted state is retained.

The watcher does not use GetStatus for button-state readback and does not call MacroButton_IsDirty. A SetStatus return code of zero means that the Remote API accepted the command; it does not prove that the MacroButtons window has rendered the new state.

The status fields have distinct meanings:

| Field | Meaning |
|---|---|
| Desired | State the watcher currently wants the indicator to show |
| LastAccepted | Last state successfully accepted by Remote API |
| WriterStatus | Result/status of the most recent MacroButtons write attempt; not live API health |
| LastAcceptedAt | Time of the last successful API acceptance |

### SDK reference sources

For API declarations, documented return codes and MacroButtons mode constants, consult the [Voicemeeter SDK repository](https://github.com/vburel2018/Voicemeeter-SDK), particularly [VoicemeeterRemote.h](https://github.com/vburel2018/Voicemeeter-SDK/blob/main/VoicemeeterRemote.h) and the [example0 C client](https://github.com/vburel2018/Voicemeeter-SDK/blob/main/example0/vmr_client.c). The SDK is a reference source only: IdleWatcher loads the Remote API DLL supplied with the installed VoiceMeeter and does not bundle SDK binaries.

### Pre-shutdown display-refresh allowance

The 1000ms wait is a timing allowance intended to give the MacroButtons application's own state-change polling loop time to process the new state before the VoiceMeeter engine closes. The watcher does not poll or read back the displayed button state. The allowance is not a guarantee of visual refresh.

If the feature is disabled or OFF is not accepted, the optional wait is skipped. MacroButtons failure does not become a fatal shutdown prerequisite. Regardless of the optional indicator result, the final idle/display/STOP safety validation remains mandatory before an automatic shutdown command.

### API result handling

- IsParametersDirty() >= 0: Remote API is responding; the source separately determines whether the engine is confirmed running.
- -2: no Remote API server. This is the known unavailable transition; writes are skipped and the last accepted indicator state is retained. The watcher keeps the existing session and probes for the server to return.
- -1: unexpected client/API error. The watcher invalidates the client session, calls Logout and schedules a fresh Login using ApiSessionRecoveryRetryIntervalSec. This recovery runs independently of the idle threshold and display state.
- Other undocumented negative results remain unknown; they are not treated as proof that the engine stopped and do not trigger an OFF transition.
- Login success and engine availability are distinct facts. The API-session retry timer is separate from the shutdown/idle retry timer, so user activity cannot reset the API recovery backoff.

### DLL selection and C# marker contract

The DLL is chosen by the **PowerShell watcher process architecture**, not by guessing the VoiceMeeter process bitness:

- 64-bit PowerShell: VoicemeeterRemote64.dll
- 32-bit PowerShell: VoicemeeterRemote.dll

The C# source contains exactly one __VOICEMEETER_DLL_PATH__ marker inside the verbatim string literal. Interop reads the file as UTF-8, doubles embedded quotes in the selected path and replaces the marker before compilation. Preserve this contract.

### Graceful stop and cleanup

A normal /stop request signals the running watcher. The watcher leaves its main loop and performs cleanup: it handles the indicator according to confirmed API availability, logs out, unregisters display notifications, closes synchronization events and releases the single-instance mutex. It does not shut down VoiceMeeter as a side effect of stopping itself.

### Known lifecycle limitation

A manual VoiceMeeter Exit can remove the Remote API server before the watcher can deliver a STATEONLY OFF command. After -2, an OFF write cannot be made through that server. This is an accepted API lifecycle limitation. The project does not add process polling, WMI, Process.Exited handlers, launcher ownership or a second writer.

### Runtime evidence boundary

The maintainer's 2026-11-22 v1.0.5 test confirmed the automatic sequence in the log: OFF accepted at 16:14:13.513, 1000ms allowance started at 16:14:13.519, final validation passed at 16:14:14.537, Shutdown returned code 0 at 16:14:14.557 and engine stop was confirmed at 16:14:15.617. After waking the PC, the maintainer observed button 1 OFF and VoiceMeeter absent.

This confirms the post-wake end state and the shutdown sequence. It does **not** establish the exact visual instant at which the button extinguished relative to engine shutdown, because the display was Off during that interval. CI cannot resolve this UI timing question.

<a id="русский"></a>
## Русский

Этот документ описывает модульную структуру исходников, интегрированную в публичную ветку `main`. Последним официальным стабильным релизом остаётся v1.0.6; для него 2026-11-24 успешно прошли статические проверки CI и runtime-проверка сопровождающим на целевом ПК. После этого релиза [PR #52](https://github.com/AnAllegory/VoiceMeeter-IdleWatcher/pull/52) (объединён 2026-12-28) добавил независимое восстановление после IsParametersDirty = -1 и журналирование ошибок импорта модулей при запуске. Статический workflow Windows PowerShell 5.1 успешно прошёл в [запуске CI #181](https://github.com/AnAllegory/VoiceMeeter-IdleWatcher/actions/runs/52168649871), однако новое восстановление ещё требует runtime-проверки на целевом ПК. Git-тег v1.0.6 и GitHub Release опубликованы 2026-11-24. Portable ZIP был отозван из публичной раздачи 2026-11-25; распространение готовых ZIP временно приостановлено на время расследования обнаружений Google Search Console и Microsoft Defender. Автоматически создаваемые GitHub архивы исходников не являются подготовленными проектом Portable-пакетами. Структура продолжает первоначальную монолитную реализацию, а workflow соответствует модульным исходникам. История проекта описана в docs/archive/history/REPOSITORY_LINEAGE.md. Если формулировка в документации расходится с исходниками, приоритет имеют актуальные исходники.

### Модули и ответственность

Главный PS1 является оркестратором. Он загружает и проверяет конфигурацию PSD1, импортирует модули в заданном порядке и управляет автоматом состояний наблюдения и выключения.

| Компонент | Ответственность |
|---|---|
| VoiceMeeter-IdleWatcher.ps1 | Оркестрация, состояние движка, проверки idle/display, выключение, повторы и жизненный цикл |
| VoiceMeeter-IdleWatcher.psd1 | Проверяемые параметры конфигурации |
| VoiceMeeter-IdleWatcher.Support.psm1 | Журналирование, статус запуска, сигналы остановки и немедленного обновления |
| VoiceMeeter-IdleWatcher.Interop.psm1 | Поиск Remote DLL, подстановка C#-источника, компиляция и восстановление Login |
| VoiceMeeter-IdleWatcher.MacroButtons.psm1 | Единственный writer STATEONLY, последнее принятое состояние и результат последней записи |
| VMRIdleWatcherNative.cs | Нативные объявления Windows display/idle/events и VoiceMeeter Remote API |
| VoiceMeeter-IdleWatcher.vbs | Скрытый запуск PowerShell, обработка статуса запуска и штатный /stop |

Порядок импорта: **Support -> Interop -> MacroButtons**. PS1, PSD1, VBS, три PowerShell-модуля и C#-файл должны находиться вместе.

### Основной жизненный цикл

```mermaid
flowchart TD
    A[Запуск VBS] --> B[Скрытый запуск PowerShell watcher]
    B --> C[Загрузка PSD1 и проверка конфигурации]
    C --> D[Импорт Support, Interop, MacroButtons]
    D --> E[Инициализация native interop и API]
    E --> F[Цикл наблюдения]
    F --> G[Проверка API/движка и синхронизация индикатора при разрешённых записях]
    F --> H[Проверка времени бездействия]
    F --> I[Проверка состояния дисплея]
    G --> F
    H --> J{Порог бездействия достигнут?}
    I --> K{Дисплей полностью Off?}
    J -->|Нет| F
    K -->|Нет| F
    J -->|Да| L{Оба условия выполнены и STOP не запрошен?}
    K -->|Да| L
    L -->|Нет| F
    L -->|Да| M[Попытка MacroButtons OFF]
    M --> N{OFF принят API?}
    N -->|Да| O[Ожидание 1000 мс]
    N -->|Нет или функция отключена| P[Пропуск необязательной UI-паузы]
    O --> Q[Финальная проверка idle display STOP]
    P --> Q
    Q --> R{Условия всё ещё безопасны?}
    R -->|Нет| S[Отмена выключения; восстановление ON при возможности]
    R -->|Да| T[Команда Command.Shutdown]
    S --> F
    T --> U[Подтверждение остановки или обнаружение перезапуска]
    U --> F
    V[Внешнее завершение API / ручной Exit] --> W[Не писать в недоступный сервер]
    W --> X[Сохранить последнее принятое API состояние]
```

### Защитная проверка перед выключением

Автоматическое выключение разрешено только тогда, когда непосредственно перед отправкой команды остаются истинными все условия:

- Достигнут порог бездействия Windows.
- Дисплей полностью выключен (0).
- Не поступил запрос штатной остановки /stop.

Состояния On (1), Dimmed (2), неизвестное или недоступное блокируют выключение. Если необязательная команда STATEONLY OFF принята, после паузы 1000 мс все три условия проверяются повторно. Если во время ожидания хотя бы одно условие изменилось, выключение отменяется, а ON восстанавливается, пока Remote API ещё доступен.

Остановка watcher не отправляет Command.Shutdown.

### Remote API и состояние MacroButtons

Remote API является единственным каналом записи. Успешный Login сам по себе ещё не означает, что движок VoiceMeeter запущен; состояние движка проверяется отдельно.

MacroButtons остаётся необязательной функцией, ошибки которой не должны останавливать watcher. Единственный путь записи находится в MacroButtons-модуле:

- STATEONLY зафиксирован в VoiceMeeter-IdleWatcher.MacroButtons.psm1 как 0x00000002.
- Логический ID кнопки по умолчанию — 1; значение -1 отключает функцию.
- ON устанавливается, пока движок подтверждённо доступен.
- Перед автоматическим выключением по команде IdleWatcher отправляется OFF, пока API ещё доступен.
- Периодическая синхронизация и принудительный Refresh требуют известного состояния API и подтверждённо работающего движка.
- Когда IsParametersDirty = -2 подтверждает отсутствие сервера, периодические и ручные OFF-записи прекращаются. Сохраняется последнее состояние, принятое API.
- После подтверждения остановки движка временный маркер ожидающего выключения очищается. Поле LastAccepted независимо сохраняет последнее состояние, принятое API.
- При штатной остановке watcher команда ON отправляется только при подтверждённой доступности движка. Иначе последнее принятое состояние сохраняется.

Watcher не использует GetStatus для обратного считывания состояния кнопки и не вызывает MacroButton_IsDirty. Возврат SetStatus с кодом 0 означает, что Remote API принял команду; он не подтверждает, что окно MacroButtons уже отобразило новое состояние.

Поля статуса имеют разные значения:

| Поле | Значение |
|---|---|
| Desired | Состояние, которое watcher хочет установить |
| LastAccepted | Последнее состояние, успешно принятое Remote API |
| WriterStatus | Результат/статус последней записи MacroButtons, а не текущая доступность API |
| LastAcceptedAt | Время последнего успешного принятия команды API |

### Справочные материалы SDK

Объявления функций API, документированные коды возврата и константы режимов MacroButtons приведены в [репозитории Voicemeeter SDK](https://github.com/vburel2018/Voicemeeter-SDK), в частности в [VoicemeeterRemote.h](https://github.com/vburel2018/Voicemeeter-SDK/blob/main/VoicemeeterRemote.h) и [полном примере клиента на C, example0](https://github.com/vburel2018/Voicemeeter-SDK/blob/main/example0/vmr_client.c). SDK используется только как справочный источник: IdleWatcher загружает DLL Remote API, установленную вместе с VoiceMeeter, и не включает бинарные файлы SDK в свой состав.

### Пауза для обновления отображения перед выключением

Ожидание 1000 мс предназначено для того, чтобы приложение MacroButtons успело обработать изменение состояния собственным циклом опроса до закрытия движка VoiceMeeter. Watcher не считывает видимое состояние кнопки. Эта пауза не гарантирует визуальное обновление.

Если функция отключена или OFF не принят, необязательная пауза пропускается. Ошибка MacroButtons не становится обязательным условием для выключения. При любом исходе необязательной записи финальная проверка idle/display/STOP перед автоматическим выключением обязательна.

### Обработка результатов API

- IsParametersDirty() >= 0: Remote API отвечает; состояние запущенного движка дополнительно определяется исходным кодом.
- -2: сервер Remote API отсутствует. Записи пропускаются, последнее принятое состояние индикатора сохраняется. Watcher оставляет текущую сессию и проверяет, не появился ли сервер снова.
- -1: неожиданная ошибка клиента/API. Watcher инвалидирует клиентскую сессию, вызывает Logout и планирует новый Login через ApiSessionRecoveryRetryIntervalSec. Это восстановление работает независимо от порога бездействия и состояния дисплея.
- Другие недокументированные отрицательные результаты остаются неизвестными; они не считаются доказательством остановки движка и не вызывают перехода OFF.
- Успешный Login и доступность движка — разные факты. Таймер восстановления API отделён от таймера выключения/цикла бездействия, поэтому пользовательская активность не сбрасывает задержку повторного Login.

### Выбор DLL и контракт маркера C#

DLL выбирается по **разрядности процесса PowerShell watcher**, а не по предполагаемой разрядности процесса VoiceMeeter:

- 64-разрядный PowerShell: VoicemeeterRemote64.dll
- 32-разрядный PowerShell: VoicemeeterRemote.dll

В C#-файле ровно один маркер __VOICEMEETER_DLL_PATH__ внутри verbatim-строки. Interop читает файл как UTF-8, удваивает кавычки в выбранном пути и заменяет маркер до компиляции. Этот контракт необходимо сохранять.

### Штатная остановка и очистка

Запрос /stop передаёт сигнал работающему watcher. Тот выходит из основного цикла и выполняет очистку: обновляет индикатор в соответствии с подтверждённой доступностью API, выполняет Logout, снимает уведомления дисплея, закрывает события синхронизации и освобождает mutex единственного экземпляра. Остановка watcher сама по себе не выключает VoiceMeeter.

### Известное ограничение жизненного цикла

При ручном Exit VoiceMeeter сервер Remote API может исчезнуть раньше, чем watcher сможет отправить STATEONLY OFF. После -2 отправить OFF через этот сервер невозможно. Это принятое ограничение API. В проект не добавляются опрос процессов, WMI, Process.Exited, управление жизненным циклом через launcher или второй writer.

### Границы доказательств runtime-теста

В тесте v1.0.5 от 2026-11-22 сопровождающий подтвердил журналом следующую последовательность автоматического выключения: OFF принят в 16:14:13.513, пауза 1000 мс началась в 16:14:13.519, финальная проверка пройдена в 16:14:14.537, Shutdown вернул код 0 в 16:14:14.557, остановка движка подтверждена в 16:14:15.617. После пробуждения ПК сопровождающий увидел, что кнопка 1 погашена, а VoiceMeeter не запущен.

Это подтверждает конечное состояние после пробуждения и саму последовательность выключения. Но точный визуальный момент погасания кнопки относительно остановки движка **не установлен**, поскольку дисплей в этот промежуток был выключен. CI не может разрешить этот вопрос интерфейса.
