# Immortal Commands

Complete reference for all immortal-only commands in Times of Chaos. Commands are organized by trust level. Higher trust levels have access to all commands from lower levels.

**Trust Level Scale:**
| Level | Title |
|-------|-------|
| IM | Immortal (base) |
| L1 | Avatar |
| L2 | — |
| L3 | Senior Immortal |
| L4 | High Immortal |
| L5 | Builder/Admin |
| L6 | Senior Admin |
| L7 | Implementor |
| L8 | Head Implementor |
| ML | Max Level only |

---


> **Building the world in game** -- BUILD, ANEW, ALIST/ASTAT, MCREATE/OCREATE, SET MOB/OBJ/ROOM, MSHOW/OSHOW/RSHOW, PLACE/UNPLACE/RESETS, RLINK, ASAVE/RSAVE -- has its own page: [In-Game Building](In-Game-Building).
## Quick Reference Table

### Base Immortal (IM)

| Command | Syntax | Description |
|---------|--------|-------------|
| `goto` | `goto <room/player>` | Teleport to a room vnum or player |
| `wizhelp` | `wizhelp` | List immortal commands |
| `immtalk` | `: <message>` | Immortal communication channel |
| `imotd` | `imotd` | View immortal message of the day |

### L1 — Avatar

| Command | Syntax | Description |
|---------|--------|-------------|
| `backup` | `backup` | Trigger a backup of player files |
| `gkick` | `gkick <player>` | Kick a player from a group |
| `godtalk` | `godtalk <msg>` | Send on the god/immortal channel |
| `pstat` | `pstat <player>` | View a player's full stats |
| `component` | `component` | Trigger component spawning |

### L2

| Command | Syntax | Description |
|---------|--------|-------------|
| `itrans` | `itrans <player>` | Transfer player to your location |
| `log` | `log <player>` | Toggle logging all commands from a player |
| `maxloads` | `maxloads` | View/manage max load settings |
| `reboot` | `reboot` | Schedule a server reboot |

### L3

| Command | Syntax | Description |
|---------|--------|-------------|
| `allow` | `allow <site>` | Allow a banned site |
| `ban` | `ban <site> [type]` | Ban a site/IP |
| `deny` | `deny <player>` | Deny a player from logging in |
| `dump` | `dump <player>` | Disconnect a player |
| `fsave` | `fsave <player>` | Force-save a player's file |
| `newcorpse` | `newcorpse` | Create a new corpse |
| `nonote` | `nonote <player>` | Prevent player from using notes |
| `snoop` | `snoop <player>` | Snoop on a player's input/output |
| `undeny` | `undeny <player>` | Remove a deny from a player |
| `whiner` | `whiner <player>` | Toggle whiner flag on player |

### L4

| Command | Syntax | Description |
|---------|--------|-------------|
| `advance` | `advance <player> <level>` | Set a player's level |
| `colossus` | `colossus <target>` | Apply 500% HP/mana/move boost |
| `duel` | `duel <p1> <p2>` | Force two players into PK combat |
| `empower` | `empower <target>` | Apply sanctuary/haste/regen/stat buffs |
| `gecho` | `gecho <message>` | Echo message to all players globally |
| `newlock` | `newlock` | Toggle new character creation lock |
| `pardon` | `pardon <player>` | Remove criminal flag from player |
| `purge` | `purge [target]` | Purge mobs/objects from current room |
| `rename` | `rename <player> <newname>` | Rename a player |
| `restore` | `restore <player>` | Restore a player to full HP/mana/move |
| `set` | `set <player> <field> <value>` | Set player data fields |
| `slay` | `slay <target>` | Instantly kill a mob/player (alias: `sla`) |
| `teleport` | `teleport <player> <room>` | Teleport player to a room |
| `transfer` | `transfer <player> [room]` | Transfer player to your location or a room |

### L5

| Command | Syntax | Description |
|---------|--------|-------------|
| `activity` | `activity` | View player activity/connection info |
| `clone` | `clone <target>` | Clone a mob or object |
| `finger` | `finger <player>` | Player info lookup (online or offline) |
| `gather` | `gather` | Gather mobs or objects |
| `lights` | `lights` | Toggle ROOM_DARK flag in current room |
| `load` | `load mob/obj <vnum>` | Spawn a mob or object |
| `memory` | `memory` | Show server memory usage |
| `mute` | `mute <player>` | Toggle all speech (COMM_MUTE + channels) |
| `notell` | `notell <player>` | Block player from using tell |
| `notitle` | `notitle <player>` | Block player from changing their title |
| `petrify` | `petrify <target>` | Apply timed affect that blocks all commands |
| `prestore` | `prestore <player>` | Restore player from backup file |
| `repop` | `repop` | Force repop of current area |
| `resetpwd` | `resetpwd <player>` | Reset a player's password |
| `seal` | `seal <direction>` | Toggle EX_WIZLOCKED on an exit |
| `smash` | `smash <target>` | Admin combat smash |
| `summonevent` | `summonevent` | Trigger a summoning event |
| `vnum` | `vnum room/mob/obj <name>` | Find vnum by name |
| `iweather` | `iweather <condition>` | Set global weather |

### L6

| Command | Syntax | Description |
|---------|--------|-------------|
| `announce` | `announce <message>` | Broadcast an announcement |
| `drag` | `drag <player>` | Pull a player to your current room |
| `echo` | `echo <message>` | Echo message to current room |
| `freeze` | `freeze <player>` | Freeze a player (block all commands) |
| `iportal` | `iportal <room>` | Create an immortal portal |
| `ksock` | `ksock <descriptor>` | Kill a connection by socket number |
| `noemote` | `noemote <player>` | Prevent player from using emotes |
| `noshout` | `noshout <player>` | Prevent player from shouting |
| `peace` | `peace` | Force peace in current room |
| `pecho` | `pecho <player> <message>` | Send private echo to a player |
| `return` | `return` | Return from switched/possessed body |
| `stasis` | `stasis <player>` | Put a player in stasis |
| `switch` | `switch <mob>` | Possess a mob |

### L7

| Command | Syntax | Description |
|---------|--------|-------------|
| `at` | `at <room> <command>` | Execute a command at a specific room |
| `explode` | `explode` | Explode everything in a room |
| `force` | `force <target> <command>` | Force a mob or player to execute a command |
| `nochannels` | `nochannels <player>` | Block all channels for a player |
| `sockets` | `sockets` | List all active connections |
| `stat` | `stat <target>` | Full stat dump of mob/player/object/room |
| `string` | `string <target> <field> <text>` | Modify string fields on mobs/objects |
| `trail` | `trail <player>` | Show last 10 rooms visited by player |

### L8

| Command | Syntax | Description |
|---------|--------|-------------|
| `cloak` | `cloak` | Toggle immortal cloak (off radar) |
| `gwhere` | `gwhere` | Show all players grouped by area |
| `holylight` | `holylight` | Toggle holylight (see hidden/invis everything) |
| `hpardon` | `hpardon <player>` | Remove all flags/punishments |
| `invis` | `invis [level]` | Set your invisibility level |
| `jail` | `jail <player>` | Jail a player |
| `mwhere` | `mwhere <mob>` | Show all instances of a mob |
| `owhere` | `owhere <obj>` | Show all instances of an object |
| `poofin` | `poofin <text>` | Set arrival message |
| `poofout` | `poofout <text>` | Set departure message |
| `qflag` | `qflag <player>` | Toggle quest flag |
| `rwhere` | `rwhere` | Show all players in a room range |
| `showhunt` | `showhunt <mob>` | Show hunting status |
| `warn` | `warn <player> <reason>` | Issue an official warning |
| `wizcheck` | `wizcheck` | Check wizard settings |

### ML — Max Level Only

| Command | Syntax | Description |
|---------|--------|-------------|
| `dns` | `dns <ip>` | DNS lookup for an IP |
| `dump_exits` | `dump_exits` | Dump all exit data to file |
| `grantpsi` | `grantpsi <player>` | Grant psionic access |
| `shutdown` | `shutdown` | Shut down the server |
| `trust` | `trust <player> <level>` | Set immortal trust level |

---

## Detailed Command Reference

### advance
**Level:** L4 | **Syntax:** `advance <player> <level>`

Set a player's level directly. Bypasses normal leveling and does not grant practice sessions or stat gains between levels. Best used to restore a correct level after an error, or to grant immortal levels.

---

### at
**Level:** L7 | **Syntax:** `at <room_vnum> <command>`

Execute any command as if you were standing in the specified room.
```
at 3001 look
at 9618 load mob 9618
```

---

### ban / allow
**Level:** L3 | **Syntax:** `ban <site> [newbie|permit|all]`

- `newbie` — blocks new character creation from this IP
- `permit` — blocks all connections unless individually permitted
- `all` — blocks all connections completely

Use `allow <site>` to remove a ban.

---

### clone
**Level:** L5 | **Syntax:** `clone <target>`

Create an exact copy of a mob or object in your current room.

---

### colossus / titanic
**Level:** L4 | **Syntax:** `colossus <target>`

Apply a massive temporary power boost via the `gsn_titanic` affect. Raises max HP, mana, and move by 500% (capped at 30,000), then heals to new maximums. Cast again to remove all titanic affects.

---

### drag
**Level:** L6 | **Syntax:** `drag <player>`

Unlike transfer, drag moves a player to your room with visible feedback seen by the target.

---

### duel
**Level:** L4 | **Syntax:** `duel <player1> <player2>`

Force two online players into PK combat. Teleports player2 to player1's location and initiates combat. Both players have pk_state set to 1 to bypass PK safety.

---

### echo / pecho / gecho

| Command | Level | Scope |
|---------|-------|-------|
| `echo <message>` | L6 | Current room only |
| `pecho <player> <message>` | L6 | Specific player |
| `gecho <message>` | L4 | All connected players |

---

### empower
**Level:** L4 | **Syntax:** `empower <target>`

Apply a comprehensive buff package: sanctuary, haste, fly, passdoor, protection, regeneration, divine protection, and stat boosts. All affects share type = gsn_empower. Cast again to remove all affects atomically.

---

### finger
**Level:** L5 | **Syntax:** `finger <player>`

Look up player information for online or offline characters. Online: live stats; Offline: level, class, race, played time, last logoff from saved player file.

---

### force
**Level:** L7 | **Syntax:** `force <target> <command>`

Force a mob or player to execute a command as if they typed it.
```
force guard say Halt!
force PlayerName recall
force all save
```

---

### freeze / stasis / petrify

| Command | Level | Method | Duration |
|---------|-------|--------|----------|
| `freeze` | L6 | PLR_FREEZE flag | Until unfrozen |
| `stasis` | L6 | Similar flag | Until removed |
| `petrify` | L5 | gsn_petrify affect | Timed duration |

Both PLR_FREEZE and gsn_petrify are checked in interp.c to block all commands.

---

### goto
**Level:** IM | **Syntax:** `goto <room_vnum>` or `goto <player_name>`

Teleport to a room by vnum or to a player's current location.

---

### iportal
**Level:** L6 | **Syntax:** `iportal <room_vnum>`

Create a temporary portal in your current room leading to the specified vnum.

---

### lights
**Level:** L5 | **Syntax:** `lights`

Toggle the ROOM_DARK flag on your current room.

---

### load
**Level:** L5 | **Syntax:** `load mob <vnum>` / `load obj <vnum>`

Spawn a mob or object in your current room.

---

### log
**Level:** L2 | **Syntax:** `log <player>`

Toggle verbose logging of all commands from a player. Toggle off when done.

---

### mute
**Level:** L5 | **Syntax:** `mute <player>`

Toggle COMM_MUTE plus NOCHANNELS, NOTELL, NOSHOUT, and NOEMOTE. Toggle again to unmute.

---

### petrify
**Level:** L5 | **Syntax:** `petrify <target>`

Apply a timed gsn_petrify affect that blocks all command execution.

---

### purge
**Level:** L4 | **Syntax:** `purge [target]`

Without target: removes all mobs and objects from current room except players.
With target: removes that specific mob or object.

---

### repop
**Level:** L5 | **Syntax:** `repop`

Force the current area to repop (respawn all mobs and objects per its reset list).

---

### restore
**Level:** L4 | **Syntax:** `restore <player>` or `restore all`

Restore a player (or all players) to full HP, mana, and movement.

---

### seal
**Level:** L5 | **Syntax:** `seal <direction>`

Toggle EX_WIZLOCKED on the specified exit. Wizard-locked exits block all travel.
```
seal north
seal east
```

---

### set
**Level:** L4 | **Syntax:** `set <player> <field> <value>`

Modify player data fields. Use `set <player> ?` for the field list.

---

### slay / sla
**Level:** L4 | **Syntax:** `slay <target>`

Instantly kill a mob or player. Player targets die and drop their corpse.

---

### snoop
**Level:** L3 | **Syntax:** `snoop <player>`

Subscribe to see everything a player types and receives. Use `snoop` without arguments to stop.

---

### stat
**Level:** L7 | **Syntax:** `stat <target>`

Display complete internal data for a character, mob, object, or room: all flags, vnums, affect lists, internal state.

---

### string
**Level:** L7 | **Syntax:** `string <target> <field> <text>`

Modify string fields on a mob or object. Changes are not saved to the area file.

---

### switch / return
**Level:** L6 | **Syntax:** `switch <mob>` then `return`

Possess a mob and control it directly. Use `return` to exit. Do not quit while switched.

---

### trail
**Level:** L7 | **Syntax:** `trail <player>`

Display the last 10 rooms visited, shown as vnums oldest to newest. Stored in a ring buffer (TRAIL_LEN = 10) in pc_data.

---

### transfer / itrans / teleport

| Command | Level | Description |
|---------|-------|-------------|
| `transfer <player>` | L4 | Move player to your location |
| `transfer <player> <room>` | L4 | Move player to a specific room |
| `itrans <player>` | L2 | Transfer player to your location (L2 version) |
| `teleport <player> <room>` | L4 | Teleport player to a room vnum |

---

### trust
**Level:** ML | **Syntax:** `trust <player> <level>`

Set a player's immortal trust level. Trust 0 removes immortal status. Cannot grant a level higher than your own.

---

### vnum
**Level:** L5 | **Syntax:** `vnum room/mob/obj <name>`

Find vnums by name. Returns all matches.
```
vnum mob dragon
vnum room throne room
vnum obj holy sword
```

---

## Implementation Reference

All immortal commands are implemented in `src/act_wiz.c`. To add a new command:

1. Implement `do_<command>(CHAR_DATA *ch, char *argument)` in `src/act_wiz.c`
2. Add prototype to `src/interp.h`
3. Register in `src/interp.c` command table:
   ```c
   { "<command>", do_<command>, POS_DEAD, trust_level, LOG_NORMAL, 1 },
   ```
4. Add help text block to `area/commands.are` `#HELPS` section
5. Build with `make` and test

**Key constants** in `src/merc.h`:
- `MAX_SKILL 231` — maximum skill table size
- `COMM_MUTE` — mute communication flag
- `TRAIL_LEN 10` — trail ring buffer length

See the [[Developer Guide]] for the full workflow.
