# CONQUEST – FRONTLINE

Competitive multiplayer FPS built directly in Roblox Studio (Luau).

Place file: `project/ConquestFrontline.rbxlx` (open it in Roblox Studio and press **Play**).
Sources: `src/` mirrors the Roblox DataModel layout (`StudioManifest.json` maps files to instances).

## Game loop
Lobby (3D) → PLAY → two roulette wheels (mode + map, server-decided) → matchmaking → countdown → match (capture points A/B/C) → results → return to lobby.

- **Modes**: Conquest 2 Teams, Conquest 3 Teams, Free For All (filtered by player count, balanced teams differ by at most 1).
- **Maps**: Neon District, Desert Refinery, Arctic Military Base (each with 3 capture points, team and FFA spawns, interiors, elevated zones and cover).
- **Weapons** (6): VNG-7 Vanguard (AR), Viper SMG-9, Longbow DMR, Titan .50 (sniper), Breacher-12 (shotgun), Sidearm P9 (pistol). ADS, recoil, bloom, reload, weapon slots.
- **Movement**: sprint (SHIFT), slide (CTRL while sprinting), crouch (C), jump (SPACE), air control, camera bob/dip/FOV effects.
- **Shop** (B in match, SHOP in lobby): 6 weapons, 3D preview, stats, credits (earned from kills, captures, wins, MVP), loadout.
- **HUD**: score strip, timer, mode, points A/B/C, crosshair, hitmarker, vitals, ammo, kill feed, notifications, damage vignette, death screen + respawn, countdown, Tab scoreboard.
- **Economy / progression**: credits, XP, level, stats in PROFILE. In-memory DataStore fallback when the place is unpublished/local.
- **Server authoritative**: damage, ammo, reloads, purchases, scores, captures, teams, spawns, match state. Hitscan raycasts stop at the first obstacle (anti-wallbang). Remotes validated with rate limits.

## Controls
| Key | Action |
|---|---|
| W A S D | Move |
| SHIFT | Sprint |
| CTRL | Slide |
| SPACE | Jump |
| C | Crouch |
| R | Reload |
| B | Shop (in match) |
| MOUSE 1 / MOUSE 2 | Fire / ADS |
| 1-5 | Weapon select |
| TAB | Scoreboard |

## Project structure (Roblox DataModel)
- `ReplicatedStorage/Shared`: GameConfig, WeaponData
- `ReplicatedStorage/Modules`: UILib, WeaponModels
- `ServerScriptService/Bootstrap`: server entry point (remotes, services init)
- `ServerScriptService/Services`: MatchService, CombatService, TeamService, EconomyService, DataService, MapService, SecurityService
- `ServerScriptService/Build`: MapKit, BuildMaps, BuildLobby (builders used to generate the 3D content)
- `StarterPlayer/StarterPlayerScripts`: ClientMain + Controllers (State, AudioController, EffectsController, MovementController, WeaponController, HUDController, RouletteController, MenuController)
- `Workspace/Lobby`: 3D lobby
- `ServerStorage/Maps`: NeonDistrict, DesertRefinery, ArcticBase

## Notes and limits
- Audio uses built-in Roblox `rbxasset://sounds/...` ids (place is unpublished).
- Animation is procedural (viewmodel poses, bob, slide, recoil) on top of default Roblox character animation.
- Verified in Studio Play (solo): lobby, panels, PLAY, roulette, match start, movement, firing, weapon switch, reload, death/respawn, capture + score, shop purchase, results with rewards, return to lobby with wallet update.
- Team modes, contested captures and anti-wallbang are implemented server-side and pass code review; live multi-client testing was not possible in this environment.
