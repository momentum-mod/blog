---
draft: false
showDate: true
date: 2026-12-23T19:47:01+00:00
title: 0.10.11 Changelog
---

### Added (7)

- Added low gravity style to Bhop
- Added backwards style to Surf. It is unofficial and can only be selected with `mom_style 7`, so runs save local replays but aren't submitted to the leaderboards
- Added keyvalues allowing for ignoring handheld concs to func_nogrenades
- Added popularity sorting to the map selector, which orders maps by how many players are in their map lobbies
- Setting `TimeLimit` to a negative value on `func_bhop` and `trigger_momentum_bhop` now lets players stand on them forever
- Added `arms` to weapon script `ModelData`, which sets the arms attached to a weapon's view model (e.g. CS:GO's `models/weapons/ct_arms.mdl`). Arms now also change when switching between weapons that use different ones.
- Added per-gamemode weapon scripts and soundscripts. Weapon scripts in `scripts/<gamemode>/` (e.g. `scripts/kz16/`) take priority over `scripts/`, and `scripts/<gamemode>/game_sounds_*.txt` replace sounds of the same name in that gamemode.
### Fixed (14)

- Allow zoning menu to create 1u tall zones
- Block run submission and lobbies in tools mode
- Fix debug overlay flicker when fps is higher than the tickrate ( ent_bbox, ent_absbox, ent_pivot )
- Fix safe height floor snapping
- Fixed `func_bhop` ignoring its `TimeLimit` key value and always using `sv_bhop_time_limit`
- Fixed crash when some older character models, such as the CS:S hostages, cast cascaded shadows (kz_lust)
- Fixed default volumetric density not enabling volumetrics by itself
- Fixed potential crash when using color picker
- Fixed the console being flooded with "Uncached query for bone" warnings on maps with animated props that have collision
- Fixed the flashlight projecting from below the player's eyes in Defrag, Conc, Climb (1.6) and Bhop (HL1)
- Properly disable thirdperson when sv_cheats is set to 0
- Fixed accepting Steam lobby invites, using "Join Game" on a friend, and launching with `+connect_lobby` not joining the lobby
- Fixed explosion sounds following the firing weapon instead of playing where the explosion happened
- Fixed weapon pack view models playing the wrong animations or showing "Bad sequence" errors
### Improved (10)

- Allow tracks without an end zone to exist during mapping/testing phase. Finalized maps will still require an end zone!
- Changed the default volumetrics quality setting to Medium
- Moved jump timing HUD settings to the HUD customizer
- Reduced volumetric texture size to improve performance
- Removed the filter key value from `func_bhop` and `trigger_momentum_bhop` in Hammer, as it never had any effect on when players are teleported
- Shifted the volumetrics quality setting names up one tier to better reflect true performance cost
- Significantly improved quality of volumetric fog
- The game now shows an error message when the graphics driver stops responding or resets, instead of crashing without explanation. This happens most often on AMD RX 7000 and 9000 GPUs
- Added the ability to set custom tickrate with sv_tickrate
- View model muzzle flash events from other games' weapon models (CS:S, CS:GO, HL2) now draw the weapon script's `MuzzleFlashEffect` particle
