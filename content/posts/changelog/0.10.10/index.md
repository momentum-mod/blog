---
draft: false
showDate: true
date: 2026-12-01T09:42:25+00:00
title: 0.10.10 Changelog
---

### Added (3)

- Added support for unsigned BC6H textures
- GoldSrc maps converted with BSP Convert now use the original map's player collision, so clip brushes block players and sloped surfaces behave as they did in GoldSrc.
- Added date of approval and creation to the map gallery popup
### Fixed (18)

- Fixed Hammer crashing when closed
- Fixed a crash that could happen after scrolling through the map selector for a while
- Fixed a crash that sometimes happened when closing the game
- Fixed a crash when some Half-Life 2 character models (e.g. Breen and Barney) came into view (bhop_voyage)
- Fixed animated particles not fading in and out (surf_surreal). Added `r_legacy_particle_modulation` to control this: -1 = only on older maps, 0 = off, 1 = on (default)
- Fixed decals not appearing on many surfaces in maps built far from the map's center (df_vp-100)
- Fixed decals on some surfaces in BSP Convert maps drawing a large black triangle and lowering FPS (df_vp-100)
- Fixed invisible info_player_destination model in Hammer
- Fixed parts of models with zero-length normals rendering solid black
- Fixed some scaled props not appearing (surf_bikini_bottom)
- Fixed splotchy shadows in dark areas on BSP Convert maps (dyd_horizon)
- Fixed the spectator list still showing players who were spectating you in a previous lobby after you left it and joined another
- Fixed videos briefly showing a green and magenta checkerboard before their first frame, most noticeably on the main menu background when changing maps
- Prevent being able to edit auto Visgroups in Hammer, after creating an new visgroup
- Set the default value of `r_unlimitedrefract` back to 0. This was causing performance issues on maps with many refraction textures, such as surf_pantheon.
- Fix run/completion and group appearing sometimes when viewing end of run
- The style selector should now hide itself on modes/maps that do not have styles
- Fixed error popup when scrolling through audio settings
### Improved (7)

- Allow `fog_override 1` and `mat_wireframe 1` with cheats disabled
- The missing games popup now links to the missing games' Steam store page
- Added date achieved for runs back to the leaderboards panel
- Date achieved is also now translated in your game's language
- Removed the `record`, `stop`, `playdemo`, `timedemo`, `demoui` and the `demo_*` console commands
- Right-click context menus in Hammer have been converted to Qt.
- `!hide`, `!voice` and `!goto` now give feedback in chat
