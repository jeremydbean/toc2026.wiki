# Developer Guide

This page covers the ToC codebase structure, build system, coding conventions, and development workflow.

---

## Code Layout

```
src/                   C source files (42 modules)
├── merc.h             Main header — all type definitions, 2363 lines
├── db.h               Database/loader declarations
├── interp.h           Command interpreter declarations
├── magic.h            Spell function declarations
├── list.h             Linked list utilities
├── dstring.h          Dynamic string utilities
├── maxload.h          Max-load system
│
├── act_comm.c         Communication commands (say, tell, emote, channels)
├── act_info.c         Informational commands (look, score, inventory, etc.)
├── act_move.c         Movement commands (go, enter, flee, portal)
├── act_obj.c          Object commands (get, drop, wear, remove, etc.)
├── act_wiz.c          Immortal commands (goto, transfer, etc.)
├── color.c            ANSI color parsing
├── comm.c             Network I/O, main game loop, descriptor management
├── const.c            Skill/group/race/class tables (static data)
├── container.c        Container logic
├── db.c               World loading — area files, player files
├── dstring.c          Dynamic string allocation
├── edit.c             Online area editor (OLC)
├── fight.c            Combat engine
├── handler.c          Character/object manipulation helpers
├── hunt.c             Mob hunting/pathfinding
├── interp.c           Command interpreter + command table
├── list.c             Generic linked list
├── magic.c            Spells (offensive, defensive, misc)
├── magic2.c           More spells + lore
├── maxload.c          Population/spawn control
├── misc.c             Miscellaneous utilities
├── nicedb.c           (excluded from build — legacy)
├── pkill.c            Player-kill system
├── quest.c            Quest system
├── save.c             Player save/load
├── script_event.c     Scripted event triggers
├── season.c           Real-world calendar seasonal area selection
├── skills.c           Skill mechanics
├── special.c          Mob special functions (spec_funs)
├── string_safe.c      Bounded strlcpy/strlcat implementations
├── stubs.c            Stub commands
├── update.c           Periodic update loop (ticks, weather, spawns)
└── wizlist.c          Wizlist generation
```

---

## Build System

### Make (Linux — primary)

```bash
make          # Build merc binary
make clean    # Remove .o files and binary
```

Flags: `gcc -std=gnu89 -O2 -fcommon -DROM -Dunix -Wall -Wextra -Wno-unused-parameter -Wno-missing-field-initializers`

Output: `./merc`

### CMake (alternative — C17 with sanitizers)

```bash
cmake -B build
cmake --build build
# Output: build/bin/rom

# With AddressSanitizer and UndefinedBehaviorSanitizer:
cmake -B build -DENABLE_SANITIZERS=ON
cmake --build build
```

### Extended Warning Build

To check for regressions with the stricter warning set:

```bash
make WARNFLAGS='-Wall -Wextra -Wshadow -Wsign-compare -Wformat-overflow=2 \
  -Wunused-parameter -Wstrict-prototypes -Wold-style-definition \
  -Wmissing-prototypes -Wcast-qual'
```

The codebase builds cleanly with all of these enabled as of April 2026.

---

## Coding Conventions

### String Safety

**Use bounded string functions — never `sprintf`, `strcpy`, or `strcat` without bounds.**

| Instead of | Use |
|-----------|-----|
| `strcpy(dst, src)` | `strlcpy(dst, src, sizeof(dst))` |
| `strcat(dst, src)` | `strlcat(dst, src, sizeof(dst))` |
| `sprintf(buf, fmt, ...)` | `snprintf(buf, sizeof(buf), fmt, ...)` |

`strlcpy` and `strlcat` are implemented in `src/string_safe.c` (guarded with `#ifndef __APPLE__` since macOS provides them natively).

### Unused Parameters

Use the `UNUSED_PARAM(x)` macro (defined in `merc.h`) to silence intentional unused parameter warnings without suppressing diagnostics:

```c
void do_foo(CHAR_DATA *ch, char *argument)
{
    UNUSED_PARAM(argument);
    /* ... */
}
```

### After `raw_kill()` or `extract_char()`

**All pointers to the affected character are invalid after these calls.** Save a `next` pointer before any loop that might kill/extract, and check for NULL before continuing.

```c
for (victim = ch->in_room->people; victim != NULL; victim = next_victim)
{
    next_victim = victim->next_in_room;
    /* ... safe to use victim here ... */
    if (raw_kill(victim)) continue;   /* victim pointer now invalid */
}
```

### Random Vnum Loops

Any loop using `get_room_index(number_range(...))` must have a bounded retry limit:

```c
int attempts = 0;
for (;;)
{
    if (++attempts > 200) { room = NULL; break; }
    room = get_room_index(number_range(low_vnum, high_vnum));
    if (room != NULL) break;
}
if (room == NULL) continue;
```

### New Commands

1. Implement `do_<name>(CHAR_DATA *ch, char *argument)` in the appropriate `act_*.c` or `act_wiz.c`
2. Declare in `src/interp.h`
3. Register in the command table in `src/interp.c`
4. Add help text to `area/commands.are`

### New Spells

1. Implement `spell_<name>(int sn, int level, CHAR_DATA *ch, void *vo, int target)` in `magic.c` or `magic2.c`
2. Add `gsn_<name>` extern in `src/db.c`
3. Add to skill table in `src/const.c`
4. Assign a spell slot number

---

## Key Constants

| Constant | Value | Location | Description |
|----------|-------|----------|-------------|
| `MAX_SKILL` | 231 | `merc.h` | Size of the skill_table array |
| `MAX_GROUP` | 56 | `merc.h` | Size of the group_table array |
| `MAX_SOCIALS` | 512 | `merc.h` | Max runtime-loaded socials |
| `TRAIL_LEN` | 10 | `merc.h` | Room trail ring buffer size |
| `COMM_MUTE` | `cc` (bit) | `merc.h` | Mute all communication channels |

---

## Area File Audit Notes

All 132 `.are` files have been systematically audited for:
- Spelling and grammar (30+ rounds of automated pattern matching)
- Vnum integrity (cross-area conflicts, reset validity, exit destinations)
- Shop keeper and spec_fun mob references
- Quest item vnum existence

**Area encoding:** Latin-1 (ISO-8859-1) — always open with `encoding='latin-1'` in Python. Do not save as UTF-8.

**Protected files — never modify:**
- `area/korzath2old.are` — backup of old area version
- `area/savedTrinidad.are` — archived save state
- `player/` — live character data
- `gods/` — immortal character data

---

## Crash-Fix History

The following categories of bugs have been fixed and should not be re-introduced:

### Use-After-Free
Code that called `raw_kill(victim)` and then continued using the `victim` pointer. Fixed in `fight.c`, `magic.c`, `magic2.c`, `update.c`.

### Infinite Random-Vnum Loops
`for(;;)` loops calling `get_room_index(number_range(0, 65535))` that could spin for milliseconds or forever. Fixed in `update.c` (component spawner). All such loops now have 200-iteration limits.

### NULL Dereference in Portal Handling
`do_look` and `do_enter` in `act_move.c` now null-check `to_room` before teleporting through portals with invalid destination vnums.

### NULL deref in `save_wizlist()`
`wizlist.c` now checks that `fopen()` succeeded before writing.

---

## Static Analysis

### cppcheck

```bash
cppcheck --enable=all src/
```

### Valgrind (Docker)

```bash
# Requires Valgrind in the Docker image
docker run --rm -it toc valgrind --leak-check=full ./merc 9000
```

### Sanitizers (CMake)

```bash
cmake -B build -DENABLE_SANITIZERS=ON && cmake --build build
./build/bin/rom 9000
# Run gameplay session; ASAN/UBSAN errors print to stderr
```

---

## Git Workflow

- Branch: `main` (single branch, direct push)
- Remote: `https://github.com/jeremydbean/toc2026.git`
- Do not commit `player/`, `gods/`, `backups/`, or `log/`

```bash
# After making changes
make              # verify no warnings
git add src/      # or specific files
git commit -m "verb: short description"
git push
```
