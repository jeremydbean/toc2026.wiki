# Immortal Commands

This page documents all immortal-only (IMM) commands available in ToC. Commands marked with a level requirement need the character to be at or above that trust/immortal level.

Standard immortal levels: **L1** (Avatar) through **L7** (Implementor). Most builder commands require L5 or lower; destructive or combat-affecting commands require L4+; system commands require L7.

---

## Alphabetical Reference

### colossus
**Level:** L4  
**Syntax:** `colossus <target>`  
**Description:** Applies a massive temporary power boost to the target using the `gsn_titanic` affect. Raises max HP, mana, and move by 500% (capped at 30,000 to prevent `sh_int` overflow), then heals the target to the new maximums. Toggling while active removes all titanic affects.

```
colossus Gandalf
```

**Notes:**
- Uses `APPLY_HIT`, `APPLY_MANA`, `APPLY_MOVE` modifiers via `gsn_titanic`
- `affect_strip(victim, gsn_titanic)` removes all colossus affects atomically
- Current HP/mana/move are clamped to new max on removal

---

### drag
**Level:** L6  
**Syntax:** `drag <victim>`  
**Description:** Instantly transports any online player character to your current room. Unlike `transfer`, the target receives feedback about being dragged.

```
drag PlayerName
```

---

### duel
**Level:** L4  
**Syntax:** `duel <player1> <player2>`  
**Description:** Forces two online player characters into PK combat. Teleports player2 to player1's room, then initiates combat between them. Sets the `pk_state = 1` on both players if currently 0 to bypass the normal PK safety check.

```
duel Alice Bob
```

**Warning:** Both players must be online and in the game world. Does not work on NPCs.

---

### empower
**Level:** L4  
**Syntax:** `empower <target>`  
**Description:** Applies a comprehensive buff package to the target using the `gsn_empower` affect type. Grants:
- Sanctuary, haste, fly, passdoor, protection
- Regeneration and divine protection
- Significant stat boosts

Toggling while already active removes all empower affects atomically.

```
empower Merlin
```

**Notes:**
- All affects share `type = gsn_empower`
- `affect_strip(victim, gsn_empower)` removes them all in one call
- Use `empower <target>` again to remove

---

### finger
**Level:** L5  
**Syntax:** `finger <player>`  
**Description:** Looks up detailed information about a player. Works both for online characters (live stats) and offline characters (reads saved player file).

**Online output:** Level, class, race, alignment, current stats, location, flags  
**Offline output:** Level, class, race, played time, last logoff — scanned from the saved player file by searching for `Levl`, `Cla`, `Plyd`, `LogO`, `Race` keywords.

```
finger Aragorn
```

---

### lights
**Level:** L5  
**Syntax:** `lights`  
**Description:** Toggles the `ROOM_DARK` flag on your current room. Running in a room that is not dark makes it dark; running again removes the dark flag.

```
lights
```

---

### mute
**Level:** L5  
**Syntax:** `mute <target>`  
**Description:** Toggles a total communication blackout on the target player. Applies `COMM_MUTE` along with `NOCHANNELS`, `NOTELL`, `NOSHOUT`, and `NOEMOTE`. Running again on a muted player removes all restrictions.

```
mute Spammer
```

**Notes:**
- `do_say` checks `COMM_MUTE` before allowing speech
- All channels, tells, shouts, and emotes are blocked simultaneously
- Persists across reconnections (saved with character)

---

### petrify
**Level:** L5  
**Syntax:** `petrify <target> [duration]`  
**Description:** Applies a timed `stone` affect that blocks **all** commands for the duration. The affect is checked in `interp.c` alongside `PLR_FREEZE` — the character cannot input any command while petrified.

```
petrify Troll 5
```

**Notes:**
- Implemented purely as an affect with no bitvector
- The interpreter check (`is_affected(ch, gsn_petrify)`) blocks all commands
- Duration is in game ticks; omitting duration uses a default

---

### seal
**Level:** L5  
**Syntax:** `seal <direction>`  
**Description:** Toggles `EX_WIZLOCKED` on the exit in the given direction from your current room. A wizlocked exit cannot be passed by any means (spells, passthrough, etc.) until unsealed.

```
seal north
seal east
```

**Valid directions:** `north`, `south`, `east`, `west`, `up`, `down`

---

### trail
**Level:** L7  
**Syntax:** `trail <player>`  
**Description:** Displays the last 10 rooms visited by the target player, oldest to newest. The trail is stored in a ring buffer (`int trail[TRAIL_LEN]` with `TRAIL_LEN = 10`) in the `pc_data` structure.

```
trail Thief
```

**Notes:**
- Updated in `act_move.c` `move_char()` on every room transition for player characters
- Entries of `0` indicate never-visited slots (ring buffer is not full yet)
- `trail_head` points to the next-write slot; display walks oldest-to-newest

---

### weather
**Level:** L5  
**Syntax:** `weather <condition>`  
**Description:** Sets the global weather condition immediately.

```
weather sunny
weather cloudy
weather rain
weather storm
```

**Valid conditions:** `sunny`, `cloudy`, `rain`, `storm`

---

## Summary Table

| Command | Level | Description |
|---------|-------|-------------|
| `colossus` | L4 | Apply 500% HP/mana/move boost + full heal |
| `drag` | L6 | Pull any online PC to your room |
| `duel` | L4 | Force two online PCs into PK combat |
| `empower` | L4 | Apply sanctuary/haste/fly/regen/protect/stats |
| `finger` | L5 | Player info lookup (online or offline) |
| `lights` | L5 | Toggle ROOM_DARK on current room |
| `mute` | L5 | Block all communication channels |
| `petrify` | L5 | Timed affect blocking all commands |
| `seal` | L5 | Toggle EX_WIZLOCKED on a room exit |
| `trail` | L7 | Show last 10 rooms visited |
| `weather` | L5 | Set global weather condition |

---

## Implementation Reference

All commands are implemented in `src/act_wiz.c`. They are:
- Declared in `src/interp.h`
- Registered in `src/interp.c` command table
- Help text added to `area/commands.are`

New skill globals (`gsn_empower`, `gsn_titanic`, `gsn_petrify`) are defined in `src/db.c` and listed in the skill table in `src/const.c`. `TRAIL_LEN` and `COMM_MUTE` are defined in `src/merc.h`.
