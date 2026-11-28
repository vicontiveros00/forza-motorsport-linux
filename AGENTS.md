<!--
SPDX-FileCopyrightText: 2026 Forza Motorsport Linux tools contributors
SPDX-License-Identifier: GPL-3.0-or-later
-->

# Agent handoff: physical Steam Deck validation

This file is for a coding agent running **on the user's Steam Deck**. It is a
private working brief on the contributor's fork (branch
`agent-notes/steam-deck-validation`). It is **not part of any upstream pull
request**. Do not open a pull request from this branch, and do not copy this
file into upstream changes.

## Goal

Install the published `v0.3.0-preview.2` composed preview on a physical Steam
Deck using the **official** `./setup composed` flow, then record what actually
happens. No physical Steam Deck result exists for this project yet, so careful,
honest observations are the main deliverable.

## Read first

1. Wiki **Install**, section "Experimental composed preview":
   <https://github.com/volcmen/forza-motorsport-linux/wiki/Install>
2. Wiki **Steam Deck and SteamOS**, especially "What a physical Deck still needs
   to establish": <https://github.com/volcmen/forza-motorsport-linux/wiki/Steam-Deck>
3. Wiki **Play and verify** and **Recovery**.
4. The desktop precedent: upstream issue #31 and PR #32, and the evidence record
   `evidence/host-cachyos-steam-controller-2026-11-28.md` on branch
   `docs/cachyos-steam-controller-validation` of
   <https://github.com/vicontiveros00/forza-motorsport-linux>.
5. `.github/CONTRIBUTING.md`: game-session results must be kept separate from
   automated checks, and player guides belong in the wiki.

The wiki is the source of truth for commands. If it disagrees with this file,
follow the wiki and note the difference.

## Hard rules

- **Never run `sudo`.** Never disable SteamOS read-only mode
  (`steamos-readonly`), and never install system packages.
- **Never bypass, edit or regenerate a trusted hash, manifest, journal or
  recovery record.** Never hand-copy files into the managed tool. If a check
  fails, stop and report it.
- **Do not run the Microsoft sign-in for the user.** It is interactive and uses
  their account. Ask them to run it, and never read, print or store tokens,
  wallet contents or authentication logs.
- **Never commit or publish** the licensed `xgameruntime.dll`, game files,
  account identifiers, gamertags, controller serial numbers, private paths,
  screenshots showing profile data, or raw logs.
- Ask before anything destructive, anything public (issues, PRs, comments,
  wiki edits), or anything that changes Steam settings the user didn't request.
- Use the official flow. Do **not** reuse the manual install from the CachyOS
  desktop; it was only needed because `./setup` rejects `ID=cachyos`.
  SteamOS passes the platform check.

## Install outline (Desktop Mode, Konsole, normal user)

Follow the wiki exactly; this is only the shape of it.

1. Check storage. The game is about 146 GB. Finish needs at least 30 GiB free on
   the game filesystem afterwards (Doctor warns below 100 GiB), plus 12 GiB in
   home and 8 GiB in the Steam root during staging. A 64 GB Deck cannot hold it.
   Internal storage is the safest test; microSD removal is untested.
2. Clone `v0.3.0-preview.2` as the wiki shows (a separate `forza-preview`
   checkout, not this branch). Keep that checkout and its inputs for recovery.
3. Run `./setup platform-check`.
4. Download the three release assets and run the wiki's `sha256sum --check`
   block. Stop on any mismatch.
5. Install the Flatpak login/overlay app and its pinned GNOME 50 runtime as the
   wiki shows. If a newer runtime is installed, stop and report it; do not
   downgrade or edit hashes.
6. `./setup composed plan` / `prepare` with the tool archive and bundle root.
   The user types the plan's SHA-256 when prompted.
7. Restart Steam, select `GE-Proton11-3-FM` under Compatibility, save any
   existing launch options and clear them, launch once to create the prefix,
   then stop the game. A splash failure here is expected.
8. `./setup composed plan` / `finish --threading-dll <absolute path>`, then
   `./setup composed status`. Expect `READY_TO_ATTEMPT`; that is an installer
   result, not a gameplay result. The user must supply their own licensed DLL,
   for example from Forza Horizon 6's install folder if it's installed, or a copy
   from their desktop.
9. **Ask the user to sign in**:
   `flatpak run io.github.volcmen.ForzaXodus login`. Then confirm only that a
   `user-tokens@Xodus Service` Secret Service item **exists**. List item labels
   with `busctl --user call org.freedesktop.secrets /org/freedesktop/secrets
   org.freedesktop.Secret.Service SearchItems "a{ss}" 0`, then read each item's
   `Label` property. Never read secret values.
10. Paste the output of `./setup steam-options` into Launch Options and launch.

## Known failure 1: exit about 35 seconds after the splash

On the desktop, the cause was a missing Xodus sign-in. Signature:

- `CrashReport.xml` in
  `<prefix>/drive_c/users/steamuser/AppData/Local/Microsoft.ForzaMotorsport/`
  has `Reason="Unhandled Exception"` and `UIScene="Splash"`;
- `journalctl --user -u xodus-forza` shows
  `Failed parsing message: entry not found` at the moment of exit;
- no `user-tokens` item exists.

Fix: the user signs in (step 9). The same crash also happened once when the
network dropped during startup. Launch on a stable connection, and check
`journalctl` for a `dns error` / `RST2.srf` line before blaming anything else.

## Known failure 2: controller shown as "Unknown Device"

On the desktop, a Steam Controller through Steam Input showed as `Unknown
Device: Axis …` with only Fanatec wheel layouts in Settings → Input. The Deck's
integrated controls also go through Steam Input, so this is likely, but **the
device IDs will differ**. Find them with `lsusb` and the traces below; don't
assume. The Deck controller is commonly reported as `28DE:1205`; verify it.

Escalate one step at a time and record which step was needed:

1. Printed launch options only. Check Settings → Input.
2. If Unknown Device: prepend **only** `PROTON_SPOOF_STEAMINPUT_VIDPID=1`.
   Desktop testing never isolated whether the spoof alone was enough, so this is
   a valuable result.
3. If it still fails: run once with
   `PROTON_LOG=1 PROTON_LOG_DIR=<dir> WINEDEBUG=+timestamp,+pid,+tid,+loaddll,+hid`,
   find every non-`28DE:11FF` controller in `driver_add_device` lines, and
   prepend `SDL_GAMECONTROLLER_IGNORE_DEVICES=0xVVVV/0xPPPP,...` with the Deck's
   own raw IDs.

Do **not** copy `0x3434/0x0610` from the desktop; that is the desktop's
keyboard. Do not use a `SteamVirtualGamepadInfo` override; it stalled the game
at the safety-warning screen. The `wine_provider_get_NonRoamableId ... stub!`
FIXME appears on every call, including successful ones; ignore it.

To confirm the result, `WINEDEBUG=...,+input` should show a `provider_create`
path of `hid#vid_045e&pid_028e&xi_00` and `controller_factory_CreateGameController
created Gamepad`, and the in-game Layout list should offer gamepad layouts.

## Logging limits

A full `PROTON_LOG=1` trace reached **7 GB** on the desktop because the game
raises hundreds of thousands of `EXCEPTION_ILLEGAL_INSTRUCTION` events. They are
handled by the game itself and are not the crash. On the Deck, always pass a
narrow `WINEDEBUG` list (`+loaddll`, `+hid`, `+input`, `+threadname`,
`+timestamp`, `+pid`, `+tid`) instead of the default `+seh,+unwind` set, and
delete logs after use. Remove all logging variables for normal play.

## What to record

Use the wiki's Play-and-verify checklist. For each item, record **pass, fail or
not attempted**; don't infer.

- SteamOS version and build, Deck model (LCD/OLED), storage used
  (internal/microSD), free space before and after.
- `platform-check`, `prepare`, `finish` and `status` outcomes, and any stop.
- Sign-in result; whether the wallet unlocked on its own in Desktop Mode and in
  **Gaming Mode**.
- Launch from Desktop Mode and from Gaming Mode: past logo, profile and menus.
- Which controller escalation step was needed, and the exact IDs found.
- A completed race (the SteamOS VM stalled before finishing a lap), the Hakone
  benchmark (it never loaded in the VM), graphics preset, rough FPS.
- Normal exit, Xodus `inactive` afterwards, and a second launch without reboot.
- Suspend/resume behavior, only after the basics pass.

## Where results go

1. On this fork, on a **new** branch from upstream `main` (not this one), add a
   dated evidence file, for example
   `evidence/steam-deck-physical-YYYY-MM-DD.md`, modelled on
   `evidence/host-steam-validation-2026-10-17.md` and the CachyOS record.
   Include the SPDX header used by other evidence files.
2. Run `uv sync --locked --group dev`, then `just verify` before committing. If
   `uv`, `just`, `shellcheck` or `shfmt` are missing, install official static
   binaries to `~/.local/bin`, never system-wide. CI pins **shfmt 3.14.0**.
   Low `/tmp` space breaks the composed-setup tests; free space rather than
   editing tests.
3. Push to the fork and stop. Ask the user before opening an upstream pull request
   or commenting on #31.
