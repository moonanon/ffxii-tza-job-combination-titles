# FFXII: The Zodiac Age — Hybrid Job Titles

A **text-only** mod for FINAL FANTASY XII THE ZODIAC AGE (PC). When a character has two jobs, the game shows one title
for the pair (Knight + White Mage → **Paladin**). The 12 vanilla jobs, license boards, abilities, stats and saves are
untouched.

**Scope:** hybrid job labels and job renames (Uhlan → **Lancer**, Bushi → **Samurai**). Nothing deeper.

## Installing

Requires the Steam version of the game (1.0.4.0, the current build) with:
- [FF12 External File Loader](https://www.nexusmods.com/finalfantasy12/mods/170)
- [FF12 LUA Loader](https://www.nexusmods.com/finalfantasy12/mods/171)

1. Download `HybridJobTitles-<version>.zip` from [Releases](../../releases).
2. Extract it into the game folder (the one with `FFXII_TZA.vbf`), so the script lands at
   `x64/scripts/HybridJobTitles.lua`. With a mod manager (Vortex, Amethyst), add the zip as a mod instead.
3. Start the game. A character with two jobs shows its hybrid title in the party menu, license board header and job
   screen. If your game build differs, the script changes nothing and logs why.

Uninstall by deleting `x64/scripts/HybridJobTitles.lua`. Saves are never touched.

### Known Issues

**Linux/Proton: the game closes a few seconds after pressing Play.** The FF12 External File Loader's `simpleLog.dll`
needs the Visual C++ 2015–2022 runtime **14.40 or newer**; many Proton prefixes still have 14.29, which crashes
(`ff12-trampoline.dll failed to initialize` in a `PROTON_LOG=1` log). Install a current runtime into the prefix
(`protontricks 595520 vcrun2022`), or copy a 14.40+ `msvcp140.dll`, `vcruntime140.dll` and `vcruntime140_1.dll`
next to `FFXII_TZA.exe`. Proton also needs the launch option `WINEDLLOVERRIDES="dinput8=n,b" %command%`.

### Optional: job renames (Uhlan → Lancer, Bushi → Samurai)

The renames patch one of the game's own text files, so it is built from your copy instead of shipped:

```sh
cd src
python -m hybrid_job_titles --game "<FINAL FANTASY XII THE ZODIAC AGE folder>" --out ../dist
```

Copy `dist/HybridJobTitles/mods` into the game folder. Python 3.10+, no other packages.

In `data/job-titles.json`, pairs use **vanilla** job names (`Uhlan`); `renames` holds the displayed labels.

## Development

- `data/job-titles.json`: the 66 titles (pairs use vanilla job names) and renames.
- `src/lua/HybridJobTitles.lua.in`: the in-game hook. At startup it redirects one call in the game's shared
  "Job/Job" label formatter so a two-job character shows its title.
- `src/hybrid_job_titles/`: the build (`python -m hybrid_job_titles` from `src/`) the game archive reader (`archive.py`) and text patcher (`labels.py`).
- Tests: `python -m unittest discover -s tests`. Pushing a `v*` tag builds and publishes a release.


## Credits

Thanks to ffgriever for the FF12 External File Loader and LUA Loader.

## Titles for Common Fan-"Canon" Job Pairings

| Character | Jobs | Title |
|---|---|---|
| Ashe | Knight + Time Battlemage | **Astral Knight** |
| Vaan | Shikari + Black Mage | **Saboteur** |
| Balthier | Machinist + Lancer | **Corsair** |
| Penelo | White Mage + Monk | **Dervish** |
| Basch | Samurai + Foebreaker | **Ronin** |
| Fran | Archer + Red Battlemage | **Rune Archer** |

## Combinations

Every job lists all 11 partners, so each pair appears twice.

### Archer

| Pair | Title |
|---|---|
| Archer + Black Mage | Spellarrow |
| Archer + Foebreaker | Arbalist |
| Archer + Knight | Warden |
| Archer + Lancer | Hunter |
| Archer + Machinist | Sniper |
| Archer + Monk | Survivalist |
| Archer + Red Battlemage | Rune Archer |
| Archer + Samurai | Bowmaster |
| Archer + Shikari | Ranger |
| Archer + Time Battlemage | Marksman |
| Archer + White Mage | Druid |

### Black Mage

| Pair | Title |
|---|---|
| Black Mage + Archer | Spellarrow |
| Black Mage + Foebreaker | Tyrant |
| Black Mage + Knight | Dark Knight |
| Black Mage + Lancer | Dark Lancer |
| Black Mage + Machinist | Magitek Adept |
| Black Mage + Monk | Heretic |
| Black Mage + Red Battlemage | Magus |
| Black Mage + Samurai | Hexblade |
| Black Mage + Shikari | Saboteur |
| Black Mage + Time Battlemage | Warlock |
| Black Mage + White Mage | Sage |

### Foebreaker

| Pair | Title |
|---|---|
| Foebreaker + Archer | Arbalist |
| Foebreaker + Black Mage | Tyrant |
| Foebreaker + Knight | Barbarian |
| Foebreaker + Lancer | Ravager |
| Foebreaker + Machinist | Artillerist |
| Foebreaker + Monk | Grappler |
| Foebreaker + Red Battlemage | Warmage |
| Foebreaker + Samurai | Ronin |
| Foebreaker + Shikari | Marauder |
| Foebreaker + Time Battlemage | Chronobreaker |
| Foebreaker + White Mage | Crusader |

### Knight

| Pair | Title |
|---|---|
| Knight + Archer | Warden |
| Knight + Black Mage | Dark Knight |
| Knight + Foebreaker | Barbarian |
| Knight + Lancer | Legionnaire |
| Knight + Machinist | Musketeer |
| Knight + Monk | Templar |
| Knight + Red Battlemage | Mystic Knight |
| Knight + Samurai | Retainer |
| Knight + Shikari | Duelist |
| Knight + Time Battlemage | Astral Knight |
| Knight + White Mage | Paladin |

### Lancer

| Pair | Title |
|---|---|
| Lancer + Archer | Hunter |
| Lancer + Black Mage | Dark Lancer |
| Lancer + Foebreaker | Ravager |
| Lancer + Knight | Legionnaire |
| Lancer + Machinist | Corsair |
| Lancer + Monk | Sentinel |
| Lancer + Red Battlemage | Rune Lancer |
| Lancer + Samurai | Halberdier |
| Lancer + Shikari | Commando |
| Lancer + Time Battlemage | Chrono Lancer |
| Lancer + White Mage | Valkyrie |

### Machinist

| Pair | Title |
|---|---|
| Machinist + Archer | Sniper |
| Machinist + Black Mage | Magitek Adept |
| Machinist + Foebreaker | Artillerist |
| Machinist + Knight | Musketeer |
| Machinist + Lancer | Corsair |
| Machinist + Monk | Enforcer |
| Machinist + Red Battlemage | Gunmage |
| Machinist + Samurai | Gunslinger |
| Machinist + Shikari | Gunblade |
| Machinist + Time Battlemage | Gadgeteer |
| Machinist + White Mage | Medic |

### Monk

| Pair | Title |
|---|---|
| Monk + Archer | Survivalist |
| Monk + Black Mage | Heretic |
| Monk + Foebreaker | Grappler |
| Monk + Knight | Templar |
| Monk + Lancer | Sentinel |
| Monk + Machinist | Enforcer |
| Monk + Red Battlemage | Arcanefist |
| Monk + Samurai | Warrior Monk |
| Monk + Shikari | Shadowfist |
| Monk + Time Battlemage | Ascetic |
| Monk + White Mage | Dervish |

### Red Battlemage

| Pair | Title |
|---|---|
| Red Battlemage + Archer | Rune Archer |
| Red Battlemage + Black Mage | Magus |
| Red Battlemage + Foebreaker | Warmage |
| Red Battlemage + Knight | Mystic Knight |
| Red Battlemage + Lancer | Rune Lancer |
| Red Battlemage + Machinist | Gunmage |
| Red Battlemage + Monk | Arcanefist |
| Red Battlemage + Samurai | Spellblade |
| Red Battlemage + Shikari | Runeblade |
| Red Battlemage + Time Battlemage | Oracle |
| Red Battlemage + White Mage | Devout |

### Samurai

| Pair | Title |
|---|---|
| Samurai + Archer | Bowmaster |
| Samurai + Black Mage | Hexblade |
| Samurai + Foebreaker | Ronin |
| Samurai + Knight | Retainer |
| Samurai + Lancer | Halberdier |
| Samurai + Machinist | Gunslinger |
| Samurai + Monk | Warrior Monk |
| Samurai + Red Battlemage | Spellblade |
| Samurai + Shikari | Shinobi |
| Samurai + Time Battlemage | Chronodraw |
| Samurai + White Mage | Holy Samurai |

### Shikari

| Pair | Title |
|---|---|
| Shikari + Archer | Ranger |
| Shikari + Black Mage | Saboteur |
| Shikari + Foebreaker | Marauder |
| Shikari + Knight | Duelist |
| Shikari + Lancer | Commando |
| Shikari + Machinist | Gunblade |
| Shikari + Monk | Shadowfist |
| Shikari + Red Battlemage | Runeblade |
| Shikari + Samurai | Shinobi |
| Shikari + Time Battlemage | Trickster |
| Shikari + White Mage | Saintblade |

### Time Battlemage

| Pair | Title |
|---|---|
| Time Battlemage + Archer | Marksman |
| Time Battlemage + Black Mage | Warlock |
| Time Battlemage + Foebreaker | Chronobreaker |
| Time Battlemage + Knight | Astral Knight |
| Time Battlemage + Lancer | Chrono Lancer |
| Time Battlemage + Machinist | Gadgeteer |
| Time Battlemage + Monk | Ascetic |
| Time Battlemage + Red Battlemage | Oracle |
| Time Battlemage + Samurai | Chronodraw |
| Time Battlemage + Shikari | Trickster |
| Time Battlemage + White Mage | Astrologian |

### White Mage

| Pair | Title |
|---|---|
| White Mage + Archer | Druid |
| White Mage + Black Mage | Sage |
| White Mage + Foebreaker | Crusader |
| White Mage + Knight | Paladin |
| White Mage + Lancer | Valkyrie |
| White Mage + Machinist | Medic |
| White Mage + Monk | Dervish |
| White Mage + Red Battlemage | Devout |
| White Mage + Samurai | Holy Samurai |
| White Mage + Shikari | Saintblade |
| White Mage + Time Battlemage | Astrologian |
