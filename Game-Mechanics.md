# Game Mechanics

This page documents special gameplay systems and mechanics in Times of Chaos.

---

## Heated Gear

Objects can become **heated** through fire spells, environmental traps, or area effects. A heated object has the `OBJ_HEATED` flag set.

### Effects on the Wearer

- Each game tick, if a character is wearing one or more heated objects, they receive passive burn damage.
- Burn damage scales with the number of heated items worn.
- Fire resistance and fire protection (from the `AFF_FIRE_PROT` affect or gear with fire resistance) reduce burn damage.
- Heated objects gradually cool over time (the `OBJ_HEATED` flag is cleared after a cooldown period tracked in `update.c`).

### How Objects Become Heated

| Source | Description |
|--------|-------------|
| `spell_heat_metal` | Directly heats metal armor/weapons worn by the target |
| Fire traps | Certain room traps in fire-themed areas |
| Environmental effects | The Ashen Wastes area has ambient heating on objects left on the ground |
| `spell_pyrotechnics` | Can ignite worn gear in some configurations |

### Builder Notes

Objects that should start heated (e.g., volcanic forge weapons) can be given the `OBJ_HEATED` flag in the area file's object flags field. However, most objects should **not** start heated — let spells and environment set the flag dynamically.

---

## Pyrotechnics

`spell_pyrotechnics` is a psi-class area-of-effect attack.

### Mechanics

- **Target:** All enemies in the caster's room
- **Damage:** Fire-type; scales with caster level using a tiered damage formula
- **Primary effect:** Fire damage to all targets
- **Secondary effects:**
  - **Burn:** Chance to apply a burn DoT (damage over time) affect
  - **Daze:** Chance to reduce target's speed/attack rate temporarily
- Higher caster levels increase both the damage and the probability of secondary effects

### Design Notes

This spell was rebuilt from a simpler version that had no secondary effects and inconsistent scaling. The rewrite made it a true area psi attack with tactical value in fire-themed zones.

---

## Trail System

Characters have a rolling memory of the last **10 rooms** they've visited, stored as a ring buffer in `pc_data`.

- Updated in `move_char()` in `act_move.c` every time a player moves
- Accessible to immortals via the [`trail` command](Immortal-Commands#trail)
- Useful for tracking player movement patterns or investigating suspicious activity

---

## PK (Player Kill) System

Player killing in ToC requires both players to have `pk_state = 1`. The normal safety check prevents accidental PK.

The immortal [`duel` command](Immortal-Commands#duel) can force PK state on both players for sanctioned combat events.

---

## Petrification

The `petrify` affect (applied by the immortal [`petrify` command](Immortal-Commands#petrify)) prevents a character from executing any command while active.

- Checked in `interp.c` alongside `PLR_FREEZE`
- Implemented as a timed affect with `gsn_petrify` type
- No bitvector — purely checked at command interpretation

---

## Bank System

ToC includes a banking system for safely storing gold.

- Currency queries use `long`-sized arithmetic internally to prevent overflow on large deposits
- `INT_MAX` is enforced as an upper bound to prevent `sh_int` truncation on the displayed balance

---

## Quests

The quest system tracks a set of target mob vnums. When a player kills a quest target, the quest log updates and rewards are granted.

**Hardcoded quest vnums** (verified in `quest.c`): All 9 target vnums exist in the loaded area set as of April 2026.

---

## Component Spawning

The `component_update()` function in `update.c` periodically spawns herb and spell component objects in random rooms. Key design constraints:

- Each spawn attempt uses a **bounded loop** (max 200 attempts) to find a valid room vnum — this prevents infinite loops when the vnum search space is sparse.
- Spawning is triggered on `MOON_FULL` weather cycles inside `weather_update()`.

---

## The Ashen Wastes

A high-level grinding zone (vnums 26700–26799) for characters level **55–70**.

- **Theme:** Post-apocalyptic scorched wasteland
- **Mechanic tie-in:** The heated gear mechanic is prevalent — many mobs can ignite equipped items, and some rare drops only appear on heated objects
- **Difficulty:** Elite zone with high mob HP and damage; recommended to have fire resistance gear

---

## Weather System

The global weather system cycles through four states that affect gameplay:

| State | In-Game Effect |
|-------|---------------|
| Sunny | Normal |
| Cloudy | Minor visibility reduction in outdoor rooms |
| Rain | Outdoor movement costs slightly more |
| Storm | Outdoor movement costly; certain spells enhanced or reduced |

Immortals can override weather with the [`weather` command](Immortal-Commands#weather).

Weather cycles also drive seasonal component spawning — certain herbs and reagents only appear during specific weather states near the full moon.
