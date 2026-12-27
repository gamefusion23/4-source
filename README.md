# 4 Source 0.28.3

**Counter-Strike: Source inside GTA IV, by GameFusion**

# WHAT YOU NEED TO PLAY

## 1. GRAND THEFT AUTO IV FOR PC, VERSION 1.2.0.59 (COMPLETE EDITION)
## 2. COUNTER-STRIKE: SOURCE WITH ITS FILES UNPACKED
## 3. WINDOWS 10 OR 11

**THE PRESENT STEAM VERSION OF COUNTER-STRIKE: SOURCE DOES NOT WORK YET.** It keeps its files in `.vpk` archives, which the
mod cannot read. The mod needs a copy with separate files, for example `cstrike\models\weapons\v_rif_ak47.mdl`. The launcher
checks this and tells you before the game is started. **Older versions of GTA IV (1.0.4.0, 1.0.7.0, 1.0.8.0) do not work
either.**

# WHAT HAS BEEN TESTED

Played by the author on Windows 11 with GTA IV 1.2.0.59 and Counter-Strike: Source 1.0.0.34, in versions 0.5.1 to 0.28.3
of the mod:

| Works in the game | |
|---|---|
| Open city of | Grand Theft Auto IV, The Lost and Damned |
| Guns, 20 of 24 | Glock, USP, Desert Eagle, Dual Elites, M3, XM1014, MAC-10, MP5, UMP45, P90, Galil, AK-47, SG552, M4A1, AUG, Scout, AWP, SG550, G3SG1, M249 |
| Other weapons | knife, HE, flash and smoke grenades, C4 planted and blown up |
| The rest | first-person view, movement, choice of a team, buying, money for kills, death and return, pause menu, spraypaint, `]` on and off, loading another save, `K`, the console command `mission`, teleport `U` on foot and in vehicles, enemies losing sight of you in smoke, your Counter-Strike character seen from outside |

**MISSIONS: ONLY 7 OF 84 HAVE BEEN PLAYED TO THEIR END WITH THE MOD:** Bleed Out, Hostile Negotiation, Blow Your Cover,
Babysitting, Waste Not Want Knots, Museum Piece, Late Checkout. They were started with the console command `mission`, not by
playing the story in order, and it is not confirmed that the game counted them as passed. Three Leaf Clover and The Snow Storm
start and can be played, but were not finished. **All other missions have not been tested.** If one behaves oddly, press `]` to go
back to GTA IV, and keep a copy of your saves.

**Not tried in the game yet:** P228, Five-SeveN, TMP and FAMAS in a fight, the keys `[` and `` ` `` for the character, The Ballad of Gay
Tony, GTA IV from Steam or the Rockstar Games Launcher, choosing the spraypaint and most of the new options.

**Known problems, not solved yet:**
- GTA IV crashed three times in the author's tests: once in the open city, once right after a mission's first cutscene, once
  while loading a save after DISCONNECT. It hung once while another window was in front. The causes are not known.
- Now and then the hero stands still for a moment in a fight.

# DISCLAIMER

4 Source is a non-commercial fan project made for educational, research and experimental purposes: to study how two game
engines work and how the rules of one game behave inside another. It is free, it is not for sale, and it comes as it is,
without any warranty: you use it at your own risk.

It contains no files of Grand Theft Auto IV or Counter-Strike: Source, and you need your own legally obtained copies of both
games. It is not affiliated with, endorsed by, or sponsored by Valve, Rockstar Games or Take-Two Interactive. All trademarks
and copyrights belong to their respective owners. If you are a rights holder and have a question, please open an issue.

**How to install / Как установить:** https://github.com/gamefusion23/4-source/blob/main/INSTALL.md

4 Source is a free, non-commercial fan-made modification for Grand Theft Auto IV. Press one key and you play
Liberty City by the rules of Counter-Strike: Source: its first-person view, movement, weapons, grenades, C4, buy menu, HUD,
radar, pause menu and console.

> **Please read first: this is an early fan project in active development.** You may run into bugs. The game can crash or
> close, a mission can behave oddly, the mod can clash with other GTA IV mods (ScriptHook, FusionFix, ENB, trainers ...),
> and Windows or an antivirus can warn about the launcher. **Keep a copy of your saves** before you play. They are usually in
> `Documents\Rockstar Games\GTA IV` or `%LOCALAPPDATA%\Rockstar Games\GTA IV`.

## Start
1. Unpack the ZIP into a folder of its own (for example `Documents\4 Source`).
2. Start `SourceGTA4.exe`. It looks for both games by itself. If it does not find one, it asks you once for its folder:
   GTA IV is the folder with `GTAIV.exe`, Counter-Strike: Source is the folder with the `cstrike` folder.
3. Start a new game or load your save. It begins as the usual GTA IV.
4. Press **`]`** (on a Russian keyboard `Ъ`) and choose a team. Press it again to go back to GTA IV.

You can also give the folders yourself:
`SourceGTA4.exe --gta "<GTA IV folder>" --css "<Counter-Strike: Source folder>"`

**How it runs:** `SourceGTA4.exe` starts your `GTAIV.exe` and loads `sourcegta4.dll` into it (DLL injection). Nothing is
written into the game folders and the mod writes nothing into your saves. Counter-Strike: Source is never started or
changed: the mod only reads its files. Some antivirus programs warn about programs that load a DLL into another program;
compare the ZIP with the SHA-256 sum given with the release.

# WHAT IS NEW

**New since 0.18.0**
- **Your Counter-Strike character instead of Niko** in vehicles, cutscenes and in third person.
- **Start a mission by its name or number:** `~`, then `mission 44`. `mission` alone shows the list of 84. Nothing can be saved
  after that until you load a game.
- **Teleport to the marker** you set on GTA IV's map: `U`, on foot or in a vehicle.
- **Radar and map in the style of Counter-Strike: Source,** with your friends and your enemies. People of the story have their names.
- **Smoke hides you:** GTA IV's people and police do not see through a smoke grenade.
- Mission guards with a gun are called Gunman, not Civilian. Kills count at once.
- The team is asked for only once after loading. `M` changes it.
- Fixed: a mission could not be started again after it failed; the Counter-Strike view dropped out for a moment on the right mouse
  button; a fist blow held the hero; a mission's rocket launcher could not be used.

## What is in it
- **First-person view and movement** by the rules of Counter-Strike: Source: walking, jumping, ducking, ladders, swimming, damage from falls.
- **All 24 guns, the knife, three grenades and C4** with their own models, animations, sounds, spread, recoil, reloading,
  silencers, burst fire and scopes. Bullets go through walls and armour as in Counter-Strike: Source.
- **Terrorists or Counter-Terrorists,** four classes each, and a buy menu of their own for each team.
- **C4:** plant it anywhere, defuse it as a Counter-Terrorist.
- **HUD and radar,** kill list, score table on `Tab`, radio, flashlight, night vision, damage arrows.
- **Death** as in Counter-Strike: Source, with its spectator camera, until GTA IV takes you to the hospital.
- **Pause menu, options and console** of Counter-Strike: Source, with keys that can be laid anew and all its spraypaints.
- **The people of Liberty City** have a side: the police are blue, gangs and criminals are red. The names, such as
  "Russian mobster", are the mod's own words for GTA IV's groups of people.
- **The Lost and Damned** works too: the guns of the episodes are replaced as well.

**What is the mod's own and not from Counter-Strike: Source:** you start with $1,000,000 and money has no limit, every kill
is paid, the console commands `mission`, `islands` and `teleport`, the word Gunman, and the keys `K`, `L`, `U`, `[` and `` ` `` below.

## Keys
All keys except `Esc`, `~` and `]` can be changed: `Esc`, OPTIONS, Keyboard.

| Key | What it does |
|---|---|
| `]` (`Ъ`) | Counter-Strike: Source on / off |
| `W` `A` `S` `D`, `Space`, `Ctrl`, `Shift` | move, jump, duck, walk quietly |
| `LMB` / `RMB` | fire / scope, silencer, burst, strong stab |
| `R` | reload |
| `1`-`5`, mouse wheel, `Q` | choose a weapon, the last weapon |
| `B`, `O` | buy menu, equipment |
| `F1`, `F2` | autobuy, buy again |
| `,` `.` | ammo for the main weapon, for the pistol |
| `G` | drop the weapon |
| `E` | use, get into a vehicle, hold to defuse the bomb |
| `F`, `N` | flashlight, night vision (buy it first) |
| `T` | spraypaint |
| `Z` `X` `C`, `H` | radio, command menu |
| `M` | choose the team again |
| `Tab` | score table |
| `F5` | screenshot |
| `K` | invincible on / off (the mod's own) |
| `L` | police off / on (the mod's own) |
| `U` | teleport to the marker on GTA IV's map (the mod's own) |
| `Esc` | pause menu. The world does not stop, as in Counter-Strike: Source |
| `~` | console |
| `[` with Counter-Strike off | the next Counter-Strike character, then Niko (the mod's own) |
| `` ` `` (the key of `~`) with Counter-Strike off | Niko again (the mod's own) |

GTA IV's own map, saving and settings: press `]` first, then `Esc`.

## Options and console
`Esc`, OPTIONS: keys, mouse, volume, brightness, crosshair, spraypaint, your name and more. Your name is **GameFusion** at
first: change it under Multiplayer. What is grey there belongs to GTA IV or does not exist in the mod.

Console examples: `sv_cheats 1`, `give weapon_awp`, `impulse 101`, `sv_gravity 400`, `bind k "buy ak47"`, `cvarlist`.

The mod's own: `mission` (the list), `mission 44` or `mission Waste Not Want Knots` (on foot, no other mission going on), `islands`
(all islands open), `teleport`. After `mission` and `islands` saving is shut until you load a game, so your story stays as it was.

Your settings are kept in `%LOCALAPPDATA%\SourceGTA4\config.cfg`. The mod starts GTA IV in English. For another language open
`%LOCALAPPDATA%\SourceGTA4\launcher.ini` and write, under `[game]`, `language=ru-RU` (or `fr-FR`, `de-DE`, `it-IT`, `es-ES`,
`ja-JP`; `windows` leaves it to the game).

## If Windows or your antivirus stops it
- **"Windows protected your PC"**: `SourceGTA4.exe` is new and not signed. Click **More info**, then **Run anyway**.
- **The antivirus removed `SourceGTA4.exe` or `sourcegta4.dll`**: compare the ZIP with the SHA-256 sum on the release page,
  then restore the file or unpack the ZIP again.
- **"This version of GTA 4 is not supported"**: you need 1.2.0.59.
- **"This CS: Source keeps its files in .vpk archives"**: see the top of this page.

## Known limits
- Single player only. There are no rounds, hostages, bots or servers.
- With another build of Counter-Strike: Source, dropped weapons and bodies fall in a simpler way.
- The police and the gangs use GTA IV's own guns, and so does your character in cutscenes. His eyes and brows do not move.

## Uninstall
Delete the mod's folder and `%LOCALAPPDATA%\SourceGTA4`. The game folders were never changed.

## Reporting a problem
Open an issue: https://github.com/gamefusion23/4-source/issues - write what you did and what happened, and attach
`%LOCALAPPDATA%\SourceGTA4\sourcegta4.log` (after a crash `sourcegta4-crash.txt` too). Folder paths in them may show your
Windows user name: blank it out first.

## License
4 Source is free to download and play. All rights to its code are reserved by its author; no open-source license is
given. This covers only the mod itself, not the games, their content or their trademarks. Third-party components: see
`THIRD_PARTY_NOTICES.txt` and `CREDITS.md` in the ZIP.
