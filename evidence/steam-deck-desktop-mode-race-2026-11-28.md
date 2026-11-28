<!--
SPDX-FileCopyrightText: 2026 Forza Motorsport Linux tools contributors
SPDX-License-Identifier: GPL-3.0-or-later
-->

# Steam Deck experimental composed session — 2026-11-28

This record covers a contributor's physical **Steam Deck OLED** running the
**v0.3.0-preview.2** composed installation with an **unqualified local manifest
change**. It follows the
[runtime requalification record](steamos-deck-gnome-runtime-requalification-2026-11-28.md)
and upstream issue #33.

**This is not a qualification of preview 2 as released.** It establishes that
the Desktop Mode results below are possible on a physical Deck with these
inputs. Gaming Mode did not launch the game.

## Environment

| Item | Observed value |
| --- | --- |
| Device | Steam Deck OLED (DMI product `Galileo`), integrated controller `28DE:1205` |
| SteamOS | `3.9.5`, build `20261023.100`, `stable` branch; OS left read-only |
| Kernel | `7.2.7-valve2-2-neptune-72-g31504582a073` |
| Desktop Mode | KDE Plasma `6.7.3`, Wayland |
| Gaming Mode | gamescope `3.16.30.1+` |
| Game | AppID `2440510`, build `18920732`, additional library on microSD (ext4) |
| Compatibility tool | `GE-Proton11-3-FM`, published by composed Prepare from the verified release archive |
| Threading DLL | User-licensed `xgameruntime.dll` from another installed GDK title (Forza Horizon 6), installed by composed Finish |
| Flatpak app / runtime | `3be904e7…` (pinned) / `ac43a2a40ddb855048f7d8e42c1cfd6ae2d0ad7d88b09939f5dc371a3735f464` (not the pinned commit) |
| Prefix | Existing, never-played `2440510` prefix created by stock Proton 11.0; the first `GE-Proton11-3-FM` launch converted it |

## Local deviations from the release

The checkout was `v0.3.0-preview.2` (`b83271b`) with one local commit that
changes two trusted values. It is listed here so the results are not mistaken
for release behavior. For reproducibility only, the commit (`48c4731`) is on
the contributor's fork as branch
[`experimental/unqualified-runtime-pin-2026-11-28`](https://github.com/vicontiveros00/forza-motorsport-linux/tree/experimental/unqualified-runtime-pin-2026-11-28).
**That branch is not reviewed, not a release, and not a pull-request source.**
Its runtime pin will stop matching after the next Flathub runtime update.

| File | Change |
| --- | --- |
| `manifests/composed-v2.json` | `flatpak.tested_runtime_commit` changed from `0bd50910…` to `ac43a2a4…` |
| `manifests/supported-builds.toml` | `[composed] manifest_sha256` changed from `91db9d09…` to `49a9d3e9…`, the SHA-256 of the edited `composed-v2.json` |

Also, `/artifacts/` was added to the checkout's local `.git/info/exclude`. This
is local git configuration, not a tracked change.

The first attempt changed only `composed-v2.json`. Plan, Prepare and the
prefix-creation launch succeeded. Finish installed the user files, then its
Doctor run failed:

```text
FAIL composed installation records: incomplete, changed, or unsafe
FAIL Steam AppID manifest: missing
FAIL controller and mountmgr known-build states: unrecognized or unavailable
FAIL current free disk space: unavailable
composed records: unrecognized composed release
```

Doctor matches the transaction's `manifest_sha256` against `supported-builds.toml`.
Once the records are rejected it falls back to primary-library paths, which
causes the other three failures. `./setup composed rollback` completed. The
second edit was then made and the full plan → Prepare → Finish sequence was repeated.

## Installation findings

1. **The release's checkout layout fails Finish.** The Install guide creates
   `artifacts/` inside the checkout. Finish's runtime `lock-evidence` step
   rejects the untracked files with `reviewed source worktree is dirty`. A
   local `.git/info/exclude` entry for `/artifacts/` let Finish's plan succeed.
2. **The prefix-creation launch behaved as documented.** It showed "Could not
   load Xodus's service socket" and the XThreading request dialog, reached
   the health warning, then exited. Both dialogs are expected before Finish.
3. **The second Finish succeeded.** Status was `READY_TO_ATTEMPT`. Doctor
   reported eight `PASS` checks and one `WARN` (`below 100 GiB available` on
   the game filesystem), with the expected launch options. The existing
   composed prefix was accepted without another launch.

## Desktop Mode session

Steam was launched from Desktop Mode with Steam Input **enabled** and the
printed launch options **unchanged**. No `PROTON_SPOOF_STEAMINPUT_VIDPID`,
`SDL_GAMECONTROLLER_IGNORE_DEVICES` or `VKD3D_DISABLE_EXTENSIONS` was used.
Microsoft sign-in had been completed earlier through the Flatpak.

| Check | Result |
| --- | --- |
| Launch past the logo, profile and menus | Passed |
| A complete race | **Passed**, finished by the contributor |
| Controller recognition | Settings → Controller showed the Xbox controller diagram and gamepad bindings on a custom layout, not Unknown Device or wheel-only layouts |
| Controller driving and navigation | Worked, except for the Steam button (below) |
| Normal exit | Passed for both game sessions (16:32–16:48 and 16:50–16:52 local time). The launcher stopped `xodus-forza.service`; no socket or Forza/Xodus process remained |

**Steam button.** In Desktop Mode the Steam button reached the game as
**Shift+Tab**, Steam's default overlay shortcut, instead of opening Steam's
interface. The cause and a fix were not investigated.

**Xodus journal.** The service logged `Xbox rejected the notification endpoint;
incoming invite notifications are disabled` in each session; incoming invite
notifications are documented as unsupported. It also logged `Failed to read
magic: ... early eof` once at each game exit.

## Gaming Mode: Secret Service blocks the launcher

Launching from Gaming Mode exited immediately, on three attempts. The game did
not start.

1. **First two attempts** (16:25:45 and 16:26:01). The launcher found no
   Secret Service owner and requested D-Bus activation of
   `org.kde.secretservicecompat`. D-Bus started `ksecretd`, which logged
   `could not connect to display` and `no Qt platform plugin could be
   initialized`, then aborted with a core dump. The launcher then printed
   `Secret Service unavailable; enable your desktop wallet Secret Service
   interface and retry`.
2. **Contributing state.** The Deck logs in automatically. At each session
   start, `pam_kwallet5` logged `Empty or missing password, doing nothing`, so
   the wallet is never unlocked automatically. The Desktop Mode wallet process
   exited when Plasma ended, before the switch to Gaming Mode. The
   `gamescope-session` script exports `DISPLAY` but does not update the user
   D-Bus or systemd activation environment, so the activated `ksecretd` had no
   display.
3. **Third attempt.** As a diagnostic,
   `dbus-update-activation-environment --systemd DISPLAY XAUTHORITY;` was
   prepended to the launch options.
   - `ksecretd` started without the display error (16:59:25), and the launcher
     started `xodus-forza.service` (16:59:26).
   - About five seconds later the launcher stopped with `timed out waiting for
     /run/user/1000/xodus.sock`.
   - The contributor saw no wallet unlock prompt. The service most likely
     waited on the locked wallet, but this was not confirmed.
   - The prepended command was then removed from the launch options.

No wallet, PAM or system configuration was changed. Gaming Mode testing
stopped at this point.

## Limits

- One device and one microSD library. Results depend on the unqualified local
  manifest change and the unpinned GNOME runtime above.
- Not tested: Gaming Mode gameplay, Steam Input disabled, hotplug,
  rumble/haptics, gyro, touchpads, the overlay app during a session, explicit
  Invite/Join, long sessions, suspend/resume, microSD removal and measured
  performance. The AP702 storage warning was not specifically checked.
- The Steam button behavior and the Gaming Mode wallet failure are reported
  without a validated fix.

Screenshots, journals, crash dumps and wallet contents remain local. This
record publishes no account identifiers, tokens, licensed DLLs or game files.
