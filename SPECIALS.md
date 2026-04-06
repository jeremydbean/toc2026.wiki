# #SPECIALS Section

> **See also:** [Area Building Guide](area-building-guide) for the complete reference.

The `#SPECIALS` section assigns special C functions (spec_funs) to mobs. A spec_fun gives a mob additional behavior — casting spells in combat, picking up corpses, attacking thieves, etc.

---

## Format

```
#SPECIALS
M <mob_vnum> <spec_fun>
#$
```

One `M` line per mob–spec_fun pairing. The section ends at `#$` (which also terminates the entire area file).

---

## Example

```
#SPECIALS
M QQ00 spec_cast_mage       ; Dresden's Wizard
M QQ05 spec_thief            ; Thief on Warrior's Way
M QQ11 spec_executioner      ; The Watcher
M QQ12 spec_cast_adept       ; Healer at Pit
M QQ20 spec_cast_mage        ; Mage Guildmaster
M QQ60 spec_guard            ; Cityguards
M QQ61 spec_janitor          ; Wandering Janitors
M QQ62 spec_fido             ; Beastly Fidos
M QQ43 spec_mayor            ; Mayor of Dresden
#$
```

---

## Available Spec Functions

### Breath Weapons
| Function | Description |
|----------|-------------|
| `spec_breath_any` | Randomly uses all breath types below |
| `spec_breath_acid` | Breathes acid |
| `spec_breath_fire` | Breathes fire |
| `spec_breath_frost` | Breathes frost |
| `spec_breath_gas` | Breathes gas (poison) |
| `spec_breath_lightning` | Breathes lightning |
| `spec_breath_dispel` | Breathes dispel magic |

### Spell Casters
| Function | Description |
|----------|-------------|
| `spec_cast_adept` | Healer (buff/heal spells) |
| `spec_cast_cleric` | Casts any cleric spell up to mob's level |
| `spec_cast_judge` | Casts general-purpose ammo and high explosive (Judge Dredd style) |
| `spec_cast_mage` | Casts any mage spell up to mob's level |
| `spec_cast_undead` | Casts undead spells (chill touch, vampiric touch, etc.) |
| `spec_psionic` | Psionic attacks (best in silent rooms) |
| `spec_poison` | Casts poison only |

### Behavior
| Function | Description |
|----------|-------------|
| `spec_executioner` | Attacks all characters with Killer or Thief flag |
| `spec_fido` | Eats corpses |
| `spec_guard` | Attacks Killer/Thief flagged chars; assists victims of attack |
| `spec_healer` | Provides healing services to players (in a designated room) |
| `spec_janitor` | Picks up corpses and objects from the ground |
| `spec_mayor` | Walks around; locks gates at night (Dresden's mayor behavior) |
| `spec_thief` | Steals from players it encounters |

---

## Notes

- Spec_funs run every 3 seconds via `mobile_update()`.
- If a spec_fun returns `TRUE` (the mob did something), further activity by that mob is suppressed for that tick.
- **Don't overuse spec_funs** — each one adds processing overhead. Avoid giving every dragon or caster mob a spec_fun.
- Adding a new spec_fun requires C code changes in `src/special.c` — contact the implementor.

---

*For the full area file format, see the [Area Building Guide](area-building-guide).*
