# Deathwatch Conversion Guide (Phase 1 Baseline)

This repository is still built around S.O.G. Prairie Fire (`vn_*` classes and UI assets). This guide starts a **safe first-pass Deathwatch conversion** using your provided modlist while avoiding brittle hardcoded classnames that cannot be validated in CI.

## 1) Agreed mod baseline from your list

Use this load order concept for the first playable build:

### Core framework (required)
- CBA_A3
- ACE
- Weapon Eventhandler Framework
- Zeus Enhanced
- Task Force Arrowhead Radio (if your server uses TFAR)

### Primary 40K gameplay packs (required for this conversion)
- There is Only War Mod - Release 5 BETA
- TIOW2
- Age of Darkness (v1.5)
- Imperial Conquest - Warhammer 40k
- Project Primaris
- Vanguard TIOW Addon
- Tactical Dreadnought Armoury
- Crossing The Rubicon
- [DG 1-1] Degenerate Customs - 40K Astartes
- Watch Fortress Berkano Armoury

### Enemy/faction expansion pool (enable as needed)
- Storms Of War: Necrons / Aeldari / Tyranids
- Greenskins
- Genestealer Cult
- Heralds of Treachery
- Heralds of Vengeance JSRS Sound Compat (if JSRS enabled)

### QoL / movement / immersion (optional)
- Remove stamina + Remove stamina - ACE 3
- Advanced Vault System + SPACE MARINE Expansion
- Space Marine Custom 3RD Person Camera
- Warhammer 40K Voice Pack
- Warhammer 40k Map Markers

> Keep optional packs disabled during early debugging unless they are mission-critical to your unit classes.

## 2) What was converted in this phase

This phase is intentionally low risk and keeps existing Prairie Fire class references functional while retheming the player-facing structure:

- Team names in `mission/config/subconfigs/teams.hpp` were rethemed:
  - Mike Force -> Main Kill Teams (Ultima, Damocles, Draigoon)
  - Spike Team -> Watch Command
  - ACAV -> Tech Marines Ground Detachment
  - Green Hornets -> Tech Marines Air Detachment
- Team-facing roster descriptions and team-limit parameter strings were rethemed in `mission/stringtable.xml`.

This provides the Deathwatch framing now, while class migration happens next.

## 3) Next step: controlled classname migration

Because workshop classnames vary between TIOW forks/addons, do this in strict order:

1. Build a verified classname manifest from your running server profile.
2. Replace **WEST** classes in `mission/config/subconfigs/units.hpp` only.
3. Build a minimal 40K arsenal in `mission/config/arsenal.hpp` (weapons + mags + armor + medical).
4. Replace selected vehicle definitions in `mission/config/subconfigs/vehicles.hpp` for one team at a time.
5. Convert **EAST** pools after player side is stable.

## 4) Classname verification workflow (recommended)

1. Launch local host with your exact mod preset.
2. In debug console, test each candidate classname with `isClass (configFile >> "CfgVehicles" >> "<classname>")` and `CfgWeapons` equivalent.
3. Export only valid classes to your manifest.
4. Apply replacements in repo from that manifest.

## 5) Search checklist

Use these commands during migration:

```bash
rg -n "\\bvn_" mission/config mission/functions mission/stringtable.xml
rg -n "Mike Force|Spike Team|ACAV|Green Hornets|Vietnam|NVA|VC" mission
rg -n "class west|class east|class guer" mission/config/subconfigs/units.hpp
```

## 6) Practical migration targets

- `mission/config/subconfigs/teams.hpp` -> identity and role naming.
- `mission/config/subconfigs/units.hpp` -> all unit pool classnames.
- `mission/config/arsenal.hpp` -> item whitelist and rank gates.
- `mission/config/subconfigs/vehicles.hpp` -> build/spawn vehicles.
- `mission/stringtable.xml` -> user-facing narrative and labels.

## 7) Validation gate for each commit

1. Mission boots with mod preset.
2. Task roster opens with correct team names/descriptions.
3. Arsenal opens without missing classname errors.
4. Team spawn and respawn work.
5. One primary zone can be completed end-to-end.
