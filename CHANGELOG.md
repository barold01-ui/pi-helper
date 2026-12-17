# Changelog

All notable changes to Power Infusion Assignment Helper will be documented in this file.

## [2.0.8]

- warnings on the assignment panel now only cover the priests shown on it.
  A priest hidden for being in another zone could raise a "different zone"
  warning naming a target nobody on the panel was assigned to
- /pi debug now prints each priest's and target's zone

## [2.0.7]

- Made the PI assignment UI update faster

## [2.0.6]

- warnings on the assignment panel now name the players involved, e.g.
  "Bob and Alice are not in the raid!" instead of "One or more PI targets are
  not in the raid!". Same for different zone, healer/tank, and duplicate
  targets
- the flashing warning icon now sits inside the panel, to the left of the
  warnings, instead of floating above it
- fixed the panel staying taller at the bottom after warnings cleared

## [2.0.5]

- fixed the !pi chat reply failing in raids with several assignments: the
  separator between entries was a "|", which WoW treats as an escape code and
  rejects the whole message. Entries are now separated by commas

## [2.0.4]

- updated for game version 12.1.5 (interface 120105)

## [2.0.3]

- cooldown alerts now fire for Retribution paladins using the Radiant Glory
  talent. Its Avenging Wrath (from Wake of Ashes) is a different buff from the
  normal one, so those paladins never lit up. It has its own checkbox in the
  Tracking tab, labelled "Avenging Wrath (Radiant Glory)"
- performance: much less background work, especially for non-healers and in
  big raids. Raid-frame changes and nameplates no longer wake the cooldown
  alerts unless you're actually using them, roster changes are handled once
  per burst instead of per event, and priests no longer re-send their
  assignment every time anyone in the raid changes role or goes offline
- the cooldown alert's pulse no longer restarts every time the raid frames
  re-sort out of combat
- the options window is now built the first time you open it rather than at
  login
- /pi debug logs are clearer: they show which player each alert is watching
  and when it turns on or off, and no longer report a "tracked buff DETECTED"
  when nothing was detected

## [2.0.2]

- your PI target now survives a /reload or relog when using "My PI target is
  *not* set in a macro" mode. Previously the target set with the mouseover macro
  was forgotten on reload and had to be set again. It's remembered per
  character, and reloading no longer re-sends the "PI set to you" whisper

## [2.0.1]

- fixed cooldown alerts glowing a second, wrong player's frame. When your raid
  frames re-sorted (someone joined/left, swapped groups, or the sort order
  changed), the highlight stayed on your target's old frame as well as the new
  one, so a different player's frame lit up too until you reloaded
- if raid slots shift mid-fight, the alert now pauses until combat ends instead
  of possibly watching the wrong player. If frames re-sort mid-fight, the glow
  can stay on the old frame until combat ends (the game doesn't let addons see
  which player a frame shows during combat)

## [2.0.0]

- major refactor, now with visual PI notifications for raids and dungeons
- new: cooldown alerts for healer priests (Discipline / Holy). When your PI
  target uses a tracked cooldown, their frame is highlighted so you know when to
  press Power Infusion — only while your own PI is off cooldown
  - shows an icon on the frame (the Power Infusion icon or the actual cooldown
    used) with a live countdown, and an optional pulsing border or full-frame
    flash, in your own colour
  - position the icon anywhere on the frame (9-point anchor, inside or outside)
  - pick which cooldowns to watch (organised per DPS spec) and add your own
  - works in raids and in 5-man dungeons (watch just your PI target, or every
    DPS); works with popular raid frames
- new: role-aware options window — healers see the alert tabs, Shadow priests
  see only what applies to them; a "Setup" tab opens automatically on first
  install
- internal refactor into modules; no change to how assignments are shared

## [1.5.4]

- bump toc for 12.1.0

## [1.5.3]

- fixed a Lua error when raid chat arrived on 12.0 clients that hide chat
  text from addons; !pi simply doesn't answer those lines now

## [1.5.2]

- reworked the assignment window: cleaner list, easier to read at a glance
- no changes to how assignments are worked out or shared

## [1.5.1]

- fixed priests not seeing each other's PI targets
- fixed assignments not coming back after a UI reload
- added /pi debug for troubleshooting

## [1.5.0]

- redesigned the options window with a sidebar; all the same settings
- fixed cross-realm priests dropping off the list, and the warnings not
  firing for them
- fixed zone checks comparing everyone against your own zone
- fixed whispers to cross-realm targets
- PI targets who left the raid now say so instead of "different zone"
- !pi is rate limited and packs its reply into fewer messages
- assignments no longer flicker on loading screens
- performance improvements
- still works alongside priests running 1.4.x

## [1.4.5]

- fixed cross realm class colours

## [1.4.4]

- bump toc for 12.0.7

## [1.4.2]

- some fixes and improvements to recent features

## [1.4.1]

- some fixes and improvements to recent features.
- fixed warnings to only fire while in raid content, not in open world

## [1.3.9]

- add a check to catch PI targets which are not in the raid / not in same zone

## [1.3.7]

- fixed bug in scale slider
- fixed zone checks to correctly detect player zone changes / mismatches
- fixed UI element showing at incorrect times
- added option for non priests to show PI assignment window
- other bugfixes

## [1.3.5]

- added scale slider
- stopped UI elements from loading for non-priest classes

## [1.3.4]

- bump version

## [1.3.1]

- performance improvements
- improvements to "Test Mode"
- added zone filtering (only players in your raid group + zone are shown)

## [1.2.8]

- performance improvements

## [1.2.7]

- bump version to handle commit issue

## [1.2.6]

- Updated error handling, again
- fixed test mode

## [1.2.5]

- Updated error handling

## [1.2.4]

- minor cleanup

## [1.2.3]

### Added
- added some example macros

### Changed
- updated FAQ

## [1.2.2] - 2026-02-02

- update curseforge

## [1.2.1] - 2026-02-02

- add pkgmeta

## [1.2] - 2026-02-02

- testing version updates on Curseforge

## [1.1.0] - 2026-02-02

### Added
- Added "Power Infusion Assignment Helper" heading above the options panel tabs
- Added help text in Mode 1 explaining macro target format (target=yourtarget or @yourtarget)
- Added green hint text "Enter your macro name to get started" when no macro name is configured

### Changed
- Renamed "PI Options" tab to "Configuration"

---

## [1.0.0] - Initial Release

### Features
- Coordinate PI assignments between priests in raid groups
- Automatic macro scanning to detect PI targets (Mode 1)
- Manual mouseover target selection (Mode 2)
- Visual warning when multiple priests have the same PI target
- Optional whisper notifications to PI targets (guild members only)
- !pi command in raid/instance chat to report all PI assignments
- Moveable assignment display frame
- Hide in combat option
- Test mode for previewing the addon outside of raids
