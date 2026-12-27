# Changelog

All notable changes to the repository are documented here.

The v1.0.0 release was published on 2026-11-19, v1.0.5 on 2026-11-22 and v1.0.6 on 2026-11-24. Entries are grouped by release.

## [Unreleased]

### Fixed

- Recover a VoiceMeeter Remote API client session after IsParametersDirty returns -1 regardless of idle duration or display state. The watcher now uses a dedicated API-session retry timer, separate from shutdown/idle-cycle timing; the -2 no-server path remains unchanged.
- Initialize Support logging before importing the Interop and MacroButtons modules. Failures importing those required modules are now logged and reported to the VBS launcher as FAILED.

### Validation

- The required Windows PowerShell 5.1 workflow passed for PR #52 in [Actions run #181](https://github.com/AnAllegory/VoiceMeeter-IdleWatcher/actions/runs/52168649871), including parser checks, project contracts and PSScriptAnalyzer. These are static checks, not a live VoiceMeeter runtime test.

### Documentation

- Reorganize maintainer and historical documentation: replace the oversized current handover with a concise status guide, move dated investigation/history records under `docs/archive/`, update internal links and retain CI presence checks for the archived records. No runtime source, dependencies, release tags, releases or distribution artifacts are changed.
- Synchronize the README files, architecture, roadmap and maintainer handover with PR #52, its merge commit `3cccac5718f29746ac1301546e0eff57479144ad` and successful static CI run #181. State explicitly that target-PC runtime validation of the new -1 recovery path is still pending and that v1.0.6 remains the latest published release.
- Refresh PROJECT_CONTEXT.md as a durable recovery handover, with a Russian quick-resume section, the current Google Search Console / Microsoft Defender evidence boundaries, the Hyper-V lab configuration and explicit pending test steps.
- Record the current chat-reset procedure and the rule to preserve unknowns as unknowns. Documentation only; no runtime source, dependencies, CI, tags, releases or distribution artifacts are changed.
- Extend the historical Portable ZIP security review with clean Windows 11 guest scans, byte-for-byte source comparisons, a limited missing-DLL startup-failure test and a manual review of all seven runtime/source files. No runtime code, tags, releases or ZIP distribution status are changed.
- Clarify the GitHub Pages distribution notice by distinguishing project-built Portable ZIP downloads from GitHub-generated source archives.
- Correct the Russian README's v1.0.6 target-PC test date and evidence boundary; group user/contributor documentation separately from maintainer reference records in both READMEs.
- Refresh the homepage sitemap timestamp following the 2026-11-29 site update. Documentation and metadata only; no runtime code, dependencies, tags, releases or distribution artifacts are changed.
- Clarify in both historical ZIP audit reports that the 2026-11-26 hosted-runner Defender command returned and its detection history was queried about 32 ms later without a captured completion/cancellation signal; distinguish this from the separate completed guest scans. Record the PR #22 review evidence and revised finding status in PROJECT_CONTEXT.md.
- Add the 29 November hosted-runner run #15 result to both historical ZIP audit reports and PROJECT_CONTEXT.md: event 1000/1001 correlated by Scan ID, detection history queried after confirmed completion, and no matching detections on a runner with real-time/behavior/IOAV protections disabled. Preserve the distinction from the inconclusive 26 November run and the separate protected Windows 11 guest scans. Refresh the handover's English status summary and Russian quick-resume with the result and protection limitations.
- Keep the historical workflow source link in both published audit reports valid after PR #22 branch cleanup by pinning it to the reviewed commit; align the handover's PR #22 readiness statement with the completed scan, CI and Codex review. Documentation only; no workflow or runtime changes.
- Merge the historical ZIP inspection workflow through PR #22, add a manual `workflow_dispatch` trigger for future review runs, and synchronize PROJECT_CONTEXT.md with the merge commit and successful post-merge CI. The manual trigger adds no application/runtime behavior and does not change ZIP distribution status.

## [1.0.6] - 2026-11-24

### Fixed

- Corrected the MacroButtons diagnostic summary so OFF is reported only while an accepted pre-shutdown OFF command is pending the watcher's own shutdown.
- Clear the temporary pending-shutdown marker after a confirmed engine stop or a successful API re-login that resolves engine state. LastAccepted remains separate.

### Changed

- Emit the first status snapshot on the first main-loop pass, then no more often than once every 300 seconds. The 10-second monitoring loop and default MacroButtons synchronization interval remain unchanged.
- Update bilingual user and maintainer documentation and publish the portable package with seven runtime files plus QUICK_START.txt in the repository's `gh-pages` branch.

### Validation

- Windows PowerShell 5.1 parsing, project-contract checks, C# compilation, VBS invalid-argument handling and PSScriptAnalyzer passed on merge commit `c71b20d6f4b6987be3b66758073fe325fddb4209` (Actions run #45386275337).
- Maintainer-reported target-PC test on 2026-11-24 confirmed the immediate first snapshot, all observed snapshot intervals at or above 300 seconds, the normal idle/display-Off shutdown path, the 1000ms allowance, final safety validation, successful Shutdown and subsequent VoiceMeeter/API recovery. See RELEASE_NOTES_v1.0.6.md for timestamps and evidence limits.

### Microsoft Defender notice

- On the maintainer's Windows 11 PC, Microsoft Defender detected the downloaded Portable ZIP as `Trojan:Script/Wacatac.H!ml` and quarantined it. A separate custom scan of the installed application folder completed without a recorded detection. This does not establish a false positive or certify the archive as safe; the cause remains unresolved. Do not disable protection or restore a quarantined copy.

## [1.0.5] - 2026-11-22

### Added

- Added `AGENTS.md`, `SECURITY.md`, and `ROADMAP.md` as separate repository documents for contributor instructions, private vulnerability reporting, and deferred project planning.

### Changed

- Made Error-level PSScriptAnalyzer findings fail the GitHub Actions workflow; Warning and Information findings remain visible but non-blocking.
- Added `AGENTS.md` and `SECURITY.md` to the CI required-file check so repository review and security policies cannot disappear unnoticed.
- Added `ROADMAP.md` to the CI required-file check so the project planning document cannot disappear unnoticed.
- Ensured the final idle/display/stop checks are followed directly by Command.Shutdown with no intervening log write; the successful-validation message is written only after dispatch.
- Added a Windows Script Host check for the VBS launcher. It verifies script parsing and invalid-argument handling without starting the watcher.
- Expanded CI source-level checks to protect the MacroButtons STATEONLY/no-readback contract and the final idle/display revalidation order before `Command.Shutdown`.
- Aligned `AGENTS.md` and `ROADMAP.md` with the current CI checks, including VBS validation, shutdown-order verification, embedded C# compilation, and the PSScriptAnalyzer Error blocking policy.



### Modular source integration

- Merged the modular source baseline into public `main` through PR #10 (merge commit `5436b1ccbbd464aa43a4846af53750fafbf126e5`), preserving the public repository's existing Git history. This source integration forms the modular source baseline for public release v1.0.5.
- Replaced the monolithic watcher implementation with the modular orchestrator, PSD1 configuration, Support, Interop and MacroButtons modules, native C# interop source and matching VBS launcher.
- Replaced the monolithic-source CI workflow with Windows PowerShell 5.1 parsing, modular project-contract checks, tab-indentation validation, embedded C# compilation and VBS invalid-argument validation.
- Preserved the existing public release history and RELEASE_NOTES_v1.0.0.md; the v1.0.2-v1.0.4 Beta milestones below are development history, not separate public tags or releases.
- Added the API availability gate: periodic/manual MacroButtons writes require known API state and a confirmed running engine; after API result -2, the last accepted indicator state is retained.
- Retained STATEONLY (0x00000002) as a fixed module invariant, one centralized writer and no button-state readback.
- Retained the 1000ms pre-shutdown allowance after a successful OFF write, followed by final idle/display/stop validation.
- Moved the successful-validation log entry after Command.Shutdown dispatch so a potentially blocking log write cannot separate the final safety checks from the shutdown call.
- Added an explicit CI contract preventing log writes between final safety checks and shutdown dispatch, plus a VBS invalid-argument check that does not start the watcher.
- Added KeePassXC database exclusions to .gitignore.
- Documented DebugMode as a high-volume diagnostic option; it remains disabled by default and should be enabled only temporarily.

### Development milestones leading to the modular release

- Development milestone v1.0.2 (2026-11-21): first modular working snapshot, splitting the watcher into the orchestrator, configuration, support, interop and MacroButtons modules, native C# source and VBS launcher.
- Development milestone v1.0.3 (2026-11-22): fixed STATEONLY mode in the module, strengthened configuration validation and API lifecycle handling, and retained the last accepted button state when the API is unavailable.
- Development milestone v1.0.4 (2026-11-22): added the 1000ms pre-shutdown allowance and moved final idle/display/stop validation after that allowance.
- Final modular development milestone v1.0.5 (2026-11-22): gated periodic and manual MacroButtons writes on a known API state and confirmed running engine.

### Maintainer-reported runtime evidence

On 2026-11-22 the maintainer exercised the v1.0.5 source on the target Windows PC. The automatic sequence recorded OFF acceptance at 16:14:13.513, the 1000ms allowance at 16:14:13.519, final validation at 16:14:14.537, Command.Shutdown return code 0 at 16:14:14.557, and engine stop confirmation at 16:14:15.617. After waking the PC, the maintainer observed MacroButton 1 OFF and VoiceMeeter not running.

The exact visual instant when the button extinguished relative to engine shutdown was not observed because the display was Off during the sequence. CI does not verify the live MacroButtons UI or VoiceMeeter runtime.

## [1.0.1] - 2026-11-19

### Fixed

- After a recovered VoiceMeeter API login, the connection-warning flag no longer suppresses the next real status line or reports a restored connection immediately.
- Limited unconfirmed `Command.Shutdown` repeats to three successful API calls per engine run. A later confirmed stop and restart gets a fresh limit. Idle and display checks are unchanged. When the limit is reached, the watcher logs one `WARN` and records subsequent suspended retries only at `DEBUG` level.

### Changed

- The PowerShell check no longer requires MacroButtons logical ID 1. STATEONLY, no readback, and the refresh event remain required.

### Documentation

- Updated `PROJECT_CONTEXT.md` with the current source-file sizes, line counts, and repository handover details.
- Removed maintainer-specific MacroButtons button assignments from the general documentation; clarified that the logical button ID is configurable and depends on the local layout.
- Aligned the English and Russian README files and architecture notes with the configurable MacroButtons button-ID description.
- Kept the published `v1.0.0` release notes and tag snapshot unchanged.

## [1.0.0] - 2026-11-19

### Fixed

- Clarified intentional best-effort exception handling and added a warning log when single-instance mutex release fails during startup cleanup.
- Simplified MacroButtons synchronization to assert the watcher's known process state with VBVMR_MacroButton_SetStatus in STATEONLY mode, rather than relying on button-state readback. Added an auto-reset event so a repeated START request immediately refreshes the already-running watcher's button.

### Changed

- Renamed `Set-StartupStatus` to `Write-StartupStatus` to describe its file-writing responsibility accurately; no startup-status behavior was changed.
- Generalized local working-directory examples in documentation so they do not expose maintainer-specific Windows paths.
- Updated MacroButtons documentation to reflect successful local STATEONLY synchronization testing.

### Added

- Added the MIT License.
- Added optional MacroButtons displayed-state synchronization for VoiceMeeter Remote API logical button ID 1 (ID 0 is reserved for the microphone button). The watcher uses VBVMR_MacroButton_SetStatus with STATEONLY, reasserts ON every 10 seconds, and attempts to set OFF during graceful cleanup. A repeated START request signals the running watcher for an immediate refresh. API/button unavailability is non-fatal and only reported in DEBUG mode.
- Added a GitHub Actions workflow that runs on Windows PowerShell 5.1, checks required project files including the license and release notes, parses the main PS1 source, and reports PSScriptAnalyzer findings in baseline mode.
- Added prepared v1.0.0 release notes.

## [Repository baseline — 2026-11-18]

### Added

- Added the current PowerShell watcher source: `VoiceMeeter-IdleWatcher.ps1`.
- Added the VBScript launcher and stop controller: `VoiceMeeter-IdleWatcher.vbs`.
- Added English and Russian project guides: `README.md` and `README.ru.md`.
- Added `PROJECT_CONTEXT.md` as a maintainer handover document for restoring project context and recording verified behavior, known limitations, and working preferences.
- Added `ARCHITECTURE.md` with bilingual Mermaid diagrams and a high-level explanation of the monitoring, safety checks, shutdown request, and graceful-stop flow.
- Added `.gitignore` rules for runtime logs, temporary files, local backups, KeePassXC databases, and Windows Explorer metadata.

### Notes

- This entry records the initial documented repository baseline, not a numbered software release.
- Runtime behavior was verified on the maintainer's target Windows system for the reported baseline scenarios; long-duration operation and sleep/wake recovery remain under observation.
- MacroButtons visual-state synchronization is implemented with STATEONLY and has been confirmed in local runtime testing.
- The project is licensed under the MIT License.
