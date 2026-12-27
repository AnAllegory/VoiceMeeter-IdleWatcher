# VoiceMeeter IdleWatcher — Project Roadmap

This document records the current project state, possible follow-up observations and deliberate scope decisions. It is a planning note, not a promise that every item will be implemented.

The latest official GitHub Release is **v1.0.6**, published at [the v1.0.6 release page](https://github.com/AnAllegory/VoiceMeeter-IdleWatcher/releases/tag/v1.0.6). The v1.0.6 source was merged into `main` through PR #13; PR #15 updated accompanying documentation and release notes and passed static CI plus maintainer-reported target-PC runtime validation on 2026-11-24. Its Portable ZIP was originally published on `gh-pages`, but the public download path and website ZIP links were withdrawn on 2026-11-25. Ready-to-run ZIP distribution is temporarily paused while the Google Search Console and Microsoft Defender detections are investigated. GitHub may continue to generate automatic branch/tag source archives; these are not project-built Portable packages or an approved runtime distribution during this pause. Google Search Console reported the v1.0.5 Portable ZIP and a page linking to it; Microsoft Defender detected the v1.0.6 Portable ZIP as `Trojan:Script/Wacatac.H!ml` on the maintainer's Windows 11 PC and quarantined it. A separate custom scan of the installed application folder produced no recorded detection. These results do not establish either a true positive or a false positive; the cause remains unresolved. Keep this warning visible and do not advise users to disable Defender or restore quarantined copies. The public project and the project relationship are described in docs/archive/history/REPOSITORY_LINEAGE.md. Changes should be driven by reproducible behavior, a concrete use case or a clear maintenance benefit. Do not add complexity merely because it is technically possible.

## Implemented in the modular development line

### Modular transition — v1.0.2

- Split the monolithic watcher responsibilities into the orchestrator, PSD1 configuration, Support, Interop and MacroButtons modules, native C# interop and VBS launcher.
- Kept Windows PowerShell 5.1 as the required runtime.
- Preserved the established idle/display shutdown safety model and graceful start/stop flow.

### Safety and diagnostics hardening — v1.0.3

- Fixed STATEONLY (0x00000002) inside the MacroButtons module.
- Added bounded configuration validation and explicit handling for known API absence versus unknown API errors.
- Strengthened the shutdown validation and graceful cleanup behavior.
- Preserved one MacroButtons writer and the no-readback rule.

### Pre-shutdown display allowance — v1.0.4

- Added a 1000ms allowance after a successful STATEONLY OFF write.
- Moved final idle, display and /stop checks after the allowance and immediately before Command.Shutdown.
- Kept MacroButtons optional and non-fatal.

### No-server write gate — v1.0.5

- Periodic and manual-refresh MacroButtons writes now require both a known API state and a confirmed running engine.
- After IsParametersDirty = -2 confirms server teardown, the watcher retains the last accepted indicator state rather than sending futile writes.
- Startup/recovery paths no longer attempt OFF when Login indicates that no VoiceMeeter engine is running.

### Maintenance diagnostics and logging cadence — v1.0.6

- The diagnostic `Desired` summary reports OFF only when a pre-shutdown OFF write was accepted; a confirmed-stopped engine without such an accepted write is reported as writes paused with the last accepted state retained.
- The temporary pending-shutdown marker is cleared when engine stop is confirmed, preventing a completed shutdown from remaining labelled as pending.
- Status snapshots are emitted on the first main-loop pass and then at intervals of at least 300 seconds. The main monitoring loop and default MacroButtons synchronization cadence are unchanged.
- CI now checks the v1.0.6 candidate version, diagnostic summary semantics, pending-marker cleanup and snapshot interval/immediate-first-snapshot contracts.
- The source, v1.0.6 tag and stable GitHub Release are published. The Portable ZIP was initially published from `gh-pages` but was withdrawn from the public download path on 2026-11-25; ready-to-run ZIP distribution is temporarily paused while the Google Search Console and Microsoft Defender detections are investigated. The immutable tag points to the release snapshot, while subsequent documentation changes do not alter that tag. The detections remain unresolved and do not establish whether the packages are malicious or false positives.

## Post-v1.0.6 maintenance merged into main

### Independent Remote API session recovery — 2026-12-28

- A periodic IsParametersDirty = -1 result now invalidates the client session, performs Logout and schedules a fresh Login independently of idle duration and display state.
- API-session retry timing now uses a dedicated timer. User-activity handling may reset the shutdown/idle timer but cannot erase the API recovery backoff.
- The IsParametersDirty = -2 no-server path remains separate: no Logout is introduced, MacroButtons writes remain blocked while the server is absent, and the watcher continues probing for the server to return.
- Required Interop/MacroButtons import failures are now logged after Support logging initializes and are reported to the launcher as FAILED.
- PR #52 was merged into `main` on 2026-12-28 (merge commit `3cccac5718f29746ac1301546e0eff57479144ad`). The required Windows PowerShell 5.1 workflow passed in [Actions run #181](https://github.com/AnAllegory/VoiceMeeter-IdleWatcher/actions/runs/52168649871), including the source contracts and PSScriptAnalyzer.
- Live recovery with VoiceMeeter after a real IsParametersDirty = -1 result still requires target-PC validation.

## Current observations

These are observations, not confirmed defects requiring immediate code changes.

### 1. MacroButtons visual timing

The maintainer's v1.0.5 test on 2026-11-22 confirmed the OFF command acceptance, 1000ms allowance, final safety validation, successful Shutdown and confirmed engine stop. After waking the PC, the maintainer saw button 1 OFF and VoiceMeeter not running.

The exact instant when the visible button extinguished relative to engine shutdown was not directly observed because the display was Off during that interval. The writer intentionally has no UI readback. No change to the delay is justified by the current evidence alone.

### 2. Rapid engine availability transitions

A short engine start/stop sequence was observed in the maintainer's log. The watcher logged the API becoming available and later unavailable, and retained the last accepted state when the server disappeared.

Continue normal observation. Revisit only if a reproducible rapid-restart scenario leaves the indicator or watcher state inconsistent.

### 3. Remote Desktop behavior

An RDP session disconnect may be represented to the session as display Off. If the maintainer adopts RDP and this behavior becomes undesirable, define expected behavior for connected, disconnected and reconnected sessions before changing the shutdown gate.

### 4. Sleep / Wake behavior

The current design does not implement a dedicated Sleep / Wake state machine. The latest test did confirm normal display-On handling after the PC was awakened, but it does not prove every sleep/resume configuration. An independent review raised a possible event-ordering window around resume, but no repeatable failure has been demonstrated. Add dedicated handling only if a repeatable problem is found.

### 5. Logging clarity

If a real troubleshooting case needs it, consider making the origin and reason for START / STOP requests easier to identify. Avoid adding high-volume logging without a concrete diagnostic benefit.

### 6. Graceful stop after Shutdown dispatch

A review raised a possible transient where /stop arrives after Command.Shutdown has been dispatched but before the Remote API reports the engine as stopped. Cleanup may still see the API as available and accept an ON write while the engine is already stopping. This has not been reproduced and does not currently justify changing cleanup behavior. Observe it on the target PC before proposing a code change.

### 7. VoiceMeeter starts while idle and display Off

A review identified a scenario worth observing: VoiceMeeter starts while the idle threshold is already satisfied and the display is Off, so the watcher may assert ON and then proceed through its normal OFF/allowance/final-check/Shutdown sequence. No unsafe behavior has been demonstrated. Verify the intended indicator behavior during a target-PC test before changing the state flow.

## Deliberately out of scope for now

Do not add these without a reproducible requirement and a separate design decision:

- VoiceMeeter process polling, WMI subscriptions or Process.Exited handlers.
- A second independent MacroButtons writer or helper process.
- GetStatus readback or MacroButton_IsDirty polling in the watcher.
- A configurable STATEONLY bitmode.
- DLL selection based on guessed VoiceMeeter process bitness.
- Audio signal-level monitoring or sound notifications.
- An external configuration surface, WhatIf mode or extra operating modes without a concrete use case.
- More elaborate log rotation without demonstrated log-management problems.
- Broad architectural refactoring for style alone.

## Working principles

1. Fix demonstrated problems, not hypothetical ones.
2. Preserve fail-safe behavior: On, Dimmed, unknown or unavailable display state must not permit automatic shutdown.
3. Preserve final idle/display/stop revalidation immediately before Command.Shutdown.
4. Keep MacroButtons optional, with one STATEONLY writer and no readback.
5. Treat maintainer runtime observations separately from source inspection and static CI.
6. Keep Windows PowerShell 5.1 compatibility and the existing DLL marker/import-order contracts.
7. Do not create or modify public release tags or published releases during routine source development; release operations are separate and require explicit maintainer approval.
8. Do not create a numbered release merely to make progress on this roadmap.

## Previously published release v1.0.5

The maintainer published **v1.0.5** as a stable GitHub Release on 2026-11-22; it has since been superseded by v1.0.6. The tag points to the validated source commit `ad60060dbe45323fb7c782ba6d4aa6df6b0b502f`. The release is not marked as a pre-release, and GitHub generated its tag-based source archive links automatically.

- [x] Modular source integrated into public `main` through PR #10.
- [x] Static Windows PowerShell 5.1, project-contract and C# checks passed on the release commit.
- [x] Maintainer-reported target-PC test completed on 2026-11-22: STATEONLY OFF accepted, 1000ms allowance elapsed, final safety validation passed, Command.Shutdown returned code 0 and engine stop was confirmed.
- [x] English and Russian README files, CHANGELOG, project handover and version-specific release notes published.
- [x] GitHub Pages distinguishes the current `main` source snapshot from tagged releases and links to the versioned release history.
- [x] Published as the latest stable release with a linked Announcements discussion: [v1.0.5 discussion #11](https://github.com/AnAllegory/VoiceMeeter-IdleWatcher/discussions/11).

The private Beta workspace should remain an archive unless there is a separate reason to continue development there.

## Status

The v1.0.2 through v1.0.6 implementation work and the post-release maintenance correction from [PR #52](https://github.com/AnAllegory/VoiceMeeter-IdleWatcher/pull/52) are integrated into public `main` (latest merge commit `3cccac5718f29746ac1301546e0eff57479144ad`). The PR #52 static workflow passed ([run #181](https://github.com/AnAllegory/VoiceMeeter-IdleWatcher/actions/runs/52168649871)); target-PC runtime validation of its new -1 recovery behavior remains outstanding. The v1.0.6 tag and stable GitHub Release remain the latest published release, and the v1.0.6 target-PC runtime results apply to that release snapshot, not to the later recovery change. Its tag and stable GitHub Release were published on 2026-11-24. The Portable ZIP initially served from `gh-pages` was withdrawn from the public download path on 2026-11-25, and ready-to-run ZIP distribution remains paused while the reported security detections are investigated. The release tag points to commit `d693ae05e28199b40ed10feae24c42b0a96d9f40`. Later source or documentation changes do not alter that published release snapshot.
