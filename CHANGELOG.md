# Release notes

## 1.0.81

- Fix **Enable unattended access** failing after UAC approval with **0x80070002** on a first installation, leaving no desktop shortcut or scheduled task.
- Treat an absent existing Task Scheduler entry as a new installation. Windows/.NET can report this as FileNotFoundException; the installer previously caught only COMException and aborted. Handle an already-absent task during rollback the same way; other scheduler errors still fail setup.
- Include the setup error dialog introduced in the 1.0.80 diagnostic preview, plus encrypted account import/export from 1.0.79. Existing installation protections and local credential encryption remain unchanged.

**For a laptop affected by this error:** download the 1.0.81 standalone EXE to local Downloads, close the old manager, open 1.0.81 and choose **Launcher paths → Enable unattended access**. After approval, successful setup creates the **FFXI Account Manager** desktop shortcut. Launch that shortcut for future in-app updates.

Validation: reproduced the original 0x80070002 with a real Windows Task Scheduler lookup for a nonexistent task; verified the corrected production lookup and missing-task rollback against the same native API. Dashboard and installer transaction regression checks passed. These isolated checks did not register or change any task. Installation on the affected laptop still needs confirmation.

## 1.0.80 diagnostic preview

This diagnostic preview displays the underlying Windows error when **Enable unattended access** fails after UAC approval, including failures where the diagnostic log could not be written. It helps identify setup failures; the cause on the affected laptop is still being investigated.

- Show the actual setup error and HRESULT in a Windows dialog. Press **Ctrl+C** while the dialog is selected to copy its contents.
- Retain complete exception details in the setup log when available.
- Preserve existing installation checks, local credential protection and background update behavior.

Download the standalone EXE to the laptop's local Downloads folder, close the previous manager, open this EXE and retry **Launcher paths → Enable unattended access**. If it fails, copy the new error dialog.

Validation: native Windows checks verified that direct setup errors display their details and background update errors remain noninteractive. Dashboard and installer transaction regression checks passed. Synthetic native failure tests rejected setup before any installation or live settings changes. This preview has not been installed on the affected laptop.

## 1.0.79

- Export **all account configurations and saved passwords in one password-encrypted backup file** from **Launcher paths**. The bundle also includes launcher settings and the saved Telegram bot token.
- Import a backup with its password, review the accounts being restored, and confirm replacement of the current settings and saved credentials. Close POL/FFXI sessions before importing.
- Require a confirmed export password of at least 12 characters. Authenticate the encrypted file before restoring; incorrect passwords or damaged files leave the current settings unchanged.
- Protect failed or interrupted imports with rollback and startup recovery. Existing local Windows credential encryption and the built-in installer remain unchanged.

Keep the backup password somewhere safe: it cannot be recovered. Review launcher paths after importing on another PC.

Validation: 937 core checks, dashboard smoke checks, native Windows DPAPI bundle roundtrip and import/export dialog checks passed. The standalone EXE was installed successfully and its installed version and SHA-256 matched this release. Credential roundtrip checks used isolated test accounts.

## 1.0.78

- Recover promptly from confirmed POL-0003 and FFXI-4001 without waiting for missing-traffic reports or the generic retry cooldown. Prefer the existing session where the recognized workflow supports it.
- Inspect an already-foreground owned game window every five seconds without taking focus. Background windows still use the normal connection watchdog.
- Improve small-text FFXI-4001 OCR with a padded dialog crop, retaining exact error-code matching and original client coordinates. Transient focus failures on known recoverable errors recheck after three seconds.
- Preserve password rejection limits, account identity checks, maintenance holds, other-terminal protection and cancellation. Fresh traffic after a detected error cancels pending recovery input.

Validation: 882 core checks, dashboard safety checks and native Windows OCR regressions passed. The retained real FFXI-4001 frame was recognized in 342 ms. This exact binary was installed with configuration, credential proofs and running game processes preserved; three connected sessions were verified with fresh server traffic. Immediate live POL-0003/FFXI-4001 recovery remains to be confirmed at a natural error; no healthy session was disconnected to reproduce it.

## 1.0.76

- Confirm connectivity recovery with three short successful requests spaced two seconds apart (about six to nine seconds on the dashboard timer). Ordinary healthy checks continue immediately; repeated failed requests retain bounded backoff. No prolonged stability wait is added to a normal restart.

Validation: 875 core checks and desktop/dashboard safety checks passed, and the Windows x64 build succeeded. The preceding 1.0.75 correction was installed and a maintained account was verified online with the other running sessions preserved. The shorter 1.0.76 timing is covered by isolated tests; this exact release has not yet been installed or tested through a live outage. No healthy game or live network was deliberately disrupted.

## 1.0.75

- Fix maintained recovery getting stuck at 1/3 internet checks after a client exits. Connectivity waits now use their five-second polling deadline instead of inheriting the 15–30 second login retry cooldown.
- Preserve consecutive healthy probes across normal scheduler delays; failures still reset the count and long observation gaps still require fresh confirmation. Healthy first checks continue immediately without inventing an outage.
- Preserve credential-rejection limits, maintenance policy, other-terminal protection and normal login input guards.

## 1.0.74

- Retain the last valid hourly rate and ETA through brief reporting gaps instead of repeatedly returning to gathering samples. Label retained estimates with their last update time.
- Recalculate only on new reward reports, using a ten-minute history and three-minute time-based smoothing to reduce jumps while including idle time. Cumulative counters bridge short missing-report intervals.
- New sessions, logout and job changes reset estimates. Counter resets or gaps longer than ten minutes rebaseline observations while clearly retaining the prior estimate until new samples are available.

## 1.0.73

- Size the Progression panel to its contents instead of stretching its background across the account card. Use a compact keyboard-accessible disclosure with no heavy header box or backing bar; keep the header and table aligned and cap the expanded width.

## 1.0.72

- Start each character’s Progression section collapsed to keep cards compact. Expand it to view balances, rates and ETA; ongoing stats refreshes preserve the open/closed choice.
- Show actual job/master levels alongside explicitly labeled synced levels. Progression targets and ETA continue to use true levels.

## 1.0.71

- Separate character status, session timing and progression with an aligned progression table showing balances, targets, hourly earnings and estimated time to the next level.
- Label effective levels as Synced without duplicating the job line. EXP and Exemplar targets continue to use true character levels.
- Estimate next-level time from consecutive recent reward samples; hide estimates for stale, missing or zero-rate data and show capped progression explicitly. Merit and JP rates remain reward equivalents. No login, recovery or game reporting changes.

## 1.0.70

- Show true job/master progression separately from effective level-sync levels. Resolve the Exemplar target from its authoritative requirement instead of adding one to the synced master level. Display remaining EXP/Exemplar Points and the level-99 EXP cap.
- Estimate EXP, Limit Points, Capacity Points and Exemplar rewards per hour from up to ten minutes of consecutive passive reward samples, including idle time. Show merit/JP reward equivalents without mistaking spending, caps or level transitions for gains.
- Companion 0.5.0 reports unlocked job levels, sync state and cumulative observed rewards at the existing reporting cadence. Missing data, reconnects, stale reports and job changes reset rate estimates. Existing login and recovery behavior is unchanged.

After upgrading, deploy companion **0.5.0** and reload **FFXIManager** in already-running sessions to enable the new sync fields and reward counters. Games do not need to be logged out. Rates start after at least one minute of consecutive samples and use up to ten minutes of history; merit/JP rates are reward equivalents, not changes in the stored balance.

Validation: 848 core checks, desktop/dashboard safety smoke checks and all six Lua regression modes passed. The Windows x64 build succeeded. These changes have not yet been installed or validated in a live game; this release is published first for updater testing.

## 1.0.69

- After confirmed POL-0003 Exit, recognize a stable exact-account Member List and continue the guarded login in the same POL process. Require verified character/world traffic before recording recovery.
- Recheck unresolved Exit outcomes rather than permanently abandoning a usable POL session. Preserve outage stabilization, maintenance holds, manual stops, credential rejection and other-terminal protection.
- Maintained member-list and recoverable service failures continue without an artificial retry-count stop or added backoff on healthy connectivity. Confirmed connectivity loss and maintenance retain their holds. Stop after two failed authentication attempts and show a warning; manual stops and other-terminal protection remain effective.

Validation: 828 core checks, desktop/dashboard safety smoke checks and a native Windows package check passed. After installation, a naturally stalled account completed a full verified login in its original POL process and recorded the recovery time. All three game processes retained their identities and reported fresh matching session/server traffic; account settings and credential files were unchanged. The POL-0003 Exit-to-Member-List transition, outage handling and credential retry guards were covered by isolated regressions; no healthy game or live network was deliberately disrupted.

## 1.0.68

- **Reliable member selection:** improve PlayOnline member-list recognition at high DPI and resume eligible maintained accounts in the existing session, while still requiring the exact Square Enix ID.
- **Faster, accurate connectivity checks:** a healthy internet check permits login immediately. Only an actual failed check starts stabilization: three successful checks five seconds apart, with bounded backoff during repeated failures. Accounts share checks; POL-0019 resumes its bounded Retry workflow after connectivity returns.
- **Complete recovery tracking:** allow confirmed character entry to finish loading and verify the matching character/world with fresh traffic. Record delayed successful recovery without repeating login input, and display its recovery time.
- **Clear update scheduling:** show the last and next app-update checks. Check shortly after startup and every 12 hours, with manual checks available anytime. Explain when automatic installation is idle; running games remain open.
- Preserve manual stops, credential rejection, other-terminal protection, shared game-update queues, saved settings, and previously validated logins.

Validation: 716 core checks plus dashboard/safety smoke checks passed. Native Windows OCR fixtures covered four resolutions. A live maintained-account login completed in the existing POL process, and 1.0.68 verified the delayed world entry and recovery timestamp without replaying input. Installation preserved all four game processes, settings and saved login validations; all four reported fresh connection evidence. Internet-outage and backoff cases were tested with simulated probes, without disrupting live networking.

## 1.0.64

- The manager checks this releases repository on startup and every six hours. Open **App updates** to check manually or install an available version.
- **Automatically install updates when idle** is off by default. Enable it if you want the protected Windows manager to install new releases after account operations and game updates finish.
- The updater verifies the download against the release’s SHA-256. The Windows installer checks that the replacement is ready and restores the prior manager if startup fails. A failed version won’t be retried automatically after rollback.
- Upgrade to **1.0.64 manually once** if you’re on 1.0.63 or older. Use the desktop shortcut created by **Enable unattended access** to install future updates from inside the app.

The Windows upgrade was tested with four connected clients. The manager restarted, all four game processes stayed open and reported fresh server traffic, and account settings and saved login validation remained unchanged. The test used a local release fixture containing the exact published EXE; the public download is verified separately.

## 1.0.63

- Recover from in-game **POL-2059** when a HaupBridge overlay covers part of the error message. The manager checks the exact error code, readable message fragments, and the visible **OK** button in two separate reads.
- Use FFXI's numeric Enter key to confirm the verified dialog. If the dialog fails to advance or the game loses focus after confirmation, pause automatic input for that process.
- Pause recovery while the Windower console is visible so pending text stays untouched.
- Live validation confirmed overlay recognition. A manual Enter press cleared the dialog and the manager completed the relogin. The automated Enter path was tested offline. Installing 1.0.63 preserved all three running sessions, account settings, and login validation.

This release was rebuilt from the cleaned source for the new downloads repository. Both Windows packages were verified before publication.
