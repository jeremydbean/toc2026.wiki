# Times of Chaos MUD — Wiki

**ToC (Times of Chaos)** is a feature-rich, text-based MUD (Multi-User Dungeon) based on the ROM 2.4 / Merc 2.1 codebase. It runs over a standard Telnet or WebSocket connection, supports hundreds of players, and has been actively extended with new gameplay, content, and tooling.

- **Connect**: `telnet <host> 9000`
- **Web client**: available on port 9001 when the web admin is enabled
- **Source**: [github.com/jeremydbean/toc2026](https://github.com/jeremydbean/toc2026)

---

## Quick Navigation

### Playing the Game
| Page | Description |
|------|-------------|
| [Newbie Guide](Newbie-Guide) | **Start here** — character creation, first steps, leveling, survival tips |
| [Player Commands](Player-Commands) | Complete command reference organized by category |
| [Classes and Races](Classes-and-Races) | All 6 classes and 5 races with stats, skills, and recommendations |
| [Game Mechanics](Game-Mechanics) | Heated gear, pyrotechnics, seasonal system, combat mechanics |
| [Immortal Commands](Immortal-Commands) | All immortal-only commands with syntax and examples |
| [Troubleshooting](Troubleshooting) | Build errors, connection issues, crash diagnosis, common problems |

### Building Areas
| Page | Description |
|------|-------------|
| [In-Game Building](In-Game-Building) | **Build from inside the game**: the BUILD wizard, ANEW, rooms and exits, SET MOB/OBJ, MSHOW/OSHOW/RSHOW, resets and shops, ASAVE |
| [Area Building Guide](area-building-guide) | **Comprehensive reference** — every section, flag, value, and option for `.are` files |
| [#AREA Section](AREAS) | `#AREA` header format |
| [#HELPS Section](HELPS) | Help file format |
| [#MOBILES Section](MOBS) | Mob definitions, ACT/AFF/OFF/IMM/RES/VULN/FORM/PARTS flags |
| [Mob HP & Damage](MOBS,-HP,--&-DAMAGE) | HP and damage dice reference chart |
| [#OBJECTS Section](OBJECTS) | Object types, wear flags, apply types, values by type |
| [#ROOMS Section](ROOMS) | Room flags, sector types, exit format |
| [#RESETS Section](RESETS) | All reset commands, wear-loc table, door states |
| [#SHOPS Section](SHOPS) | Shop format and item-type reference |
| [#SPECIALS Section](SPECIALS) | spec_fun list and assignment syntax |
| [Spell Slot Reference](SPELL-SLOTS) | Spell names → slot numbers for scrolls/wands/potions/pills |
| [Old → New Value Conversion](OLD-&-NEW-VALUES) | Legacy numeric-to-alpha flag conversion table |
| [Seasonal Areas](Seasonal-Areas) | Holiday area swap system |

### Deployment & Development
| Page | Description |
|------|-------------|
| [Deploying ToC](Deploying-ToC) | Docker deployment (recommended), native Linux build, port setup |
| [Web Admin](Web-Admin) | Web admin panel — live logs, commands, health dashboard |
| [Developer Guide](Developer-Guide) | Code structure, build system, string safety, warnings |
| [Installing on Raspberry Pi / Ubuntu](INSTALLING-ToC-ON-A-RASPBERRY-PI-UBUNTU-WIN10-BASH-SHELL) | Legacy native install guide |

---

## Feature Highlights

### New in 2025–2026

#### Seasonal Area System
Holiday alternate versions of areas swap in automatically based on the real-world calendar:
- **Halloween**: `dresden_halloween.are`, `limbo_halloween.are`, `midennir_halloween.are`
- **Christmas/Winter**: `dresden_xmas.are`, `limbo_xmas.are`, `midennir_xmas.are`

See [Seasonal Areas](Seasonal-Areas) for full details.

#### New Immortal Commands (April 2026)
Eleven new immortal commands were added covering communication control, player movement, combat intervention, environment management, and player inspection:

`mute` · `drag` · `duel` · `weather` · `lights` · `seal` · `finger` · `trail` · `petrify` · `empower` · `colossus`

See [Immortal Commands](Immortal-Commands) for full syntax, levels, and examples.

#### Heated Gear Mechanic
Objects can gain the `OBJ_HEATED` flag from fire spells, traps, or environmental sources. Wearing heated objects deals passive burn damage that diminishes as the gear cools — fire protection reduces burn damage. See [Game Mechanics](Game-Mechanics).

#### Pyrotechnics Rewrite
`spell_pyrotechnics` rebuilt as a proper psi-class area attack with level-based scaling and burn/daze secondary effects.

#### Web Admin Panel
A FastAPI-based web dashboard (port 9001) provides:
- Live log streaming via WebSocket
- Immortal command injection
- Area browse and stats
- Server health endpoint
- Token-based authentication (`WEB_ADMIN_TOKEN`)

See [Web Admin](Web-Admin).

#### The Ashen Wastes (Area)
New high-level grinding zone (vnums 26700–26799) for characters level 55–70. Theme: post-apocalyptic scorched wasteland with rare drops tied to the heated gear mechanic.

---

## Architecture Overview

```
toc2026/
├── src/           C source code (42 files, ~30k lines)
├── area/          Game content — 100+ .are files
├── webadmin/      FastAPI web admin (Python)
├── scripts/       Utility scripts
├── wiki/          This wiki (local mirror)
├── Dockerfile     Docker build
├── docker-compose.yml
└── Makefile       Native Linux build (gnu89)
```

**Server ports:**
- `9000` — Telnet game port
- `9001` — Web admin dashboard

**Build system:**
- **Docker** (recommended): `docker build -t toc . && docker run -p 9000:9000 -p 9001:9001 toc`
- **Make**: `make` (Linux/Ubuntu; requires gcc, libm)
- **CMake**: `cmake -B build && cmake --build build` (C17, optional sanitizers)

---

## Recent Changes

| Date | Change |
|------|--------|
| April 2026 | 11 new immortal commands: mute, drag, duel, weather, lights, seal, finger, trail, petrify, empower, colossus |
| April 2026 | `src/act_move.c` — NULL guard for portal destinations in `do_look` and `do_enter` |
| April 2026 | Full `.are` file audit — 30+ rounds of typo/grammar fixes across all 132 areas |
| April 2026 | New area: The Ashen Wastes (26700–26799) |
| April 2026 | Heated gear mechanic and pyrotechnics rewrite |
| Nov 2025 | Web admin: token auth, `/api/logs` auth, websocket log streaming |
| Nov 2025 | String safety audit — all unsafe `sprintf`/`strcat`/`strcpy` converted project-wide |
| Nov 2025 | `season.c` — real-world calendar-aware seasonal area loading |
| Nov 2025 | UAF and crash fixes in `update.c`, `fight.c`, `magic.c`, `magic2.c`, `special.c` |
| Nov 2025 | CMakeLists.txt updated: season.c added, crypt conditional on macOS |

---

## Vnum Ranges (Selected Active Areas)

The game uses a two-letter prefix system for area vnums. Areas are loaded from `area/area.lst`.

| Prefix | Area |
|--------|------|
| LI | Limbo / starting area |
| QQ | Dresden (main city) |
| AC | Acult |
| AS | The Ashen Wastes *(new)* |

See the [Area Building Guide](area-building-guide) for full vnum conventions.

---

## Contributing

1. Fork or clone the repository
2. Build with Docker: `docker build -t toc .`
3. Edit area files (`.are`) — see [Area Building Guide](area-building-guide)
4. Edit C source — see [Developer Guide](Developer-Guide)
5. Submit a pull request

**Do not modify** `player/` or `gods/` — these are live character data.  
Area files use **Latin-1 (ISO-8859-1)** encoding — do not save as UTF-8.
