# Newbie Guide — Getting Started

Welcome to Times of Chaos! This guide will walk you through your first steps in the game, from character creation through your first few levels.

---

## Connecting

Connect to the MUD with any telnet client or MUD client (Mudlet, TinTin++, etc.):

```
telnet <server_address> 9000
```

If you're running your own server locally:
```
telnet localhost 9000
```

**Recommended clients:**
- **Mudlet** — free, feature-rich, supports scripting and triggers
- **TinTin++** — command-line based, very efficient
- **MUSHclient** — Windows, classic and stable

---

## Character Creation

When you connect, you'll be prompted to create a new character or log into an existing one.

### Step 1: Choose a Name
Your character name must be:
- 2–12 characters long
- Only letters (no numbers or symbols)
- Not the name of a deity, staff member, or existing character

### Step 2: Choose a Race
Pick from five races:

| Race | Best For | Bonus Skill |
|------|----------|-------------|
| Human | Any class, beginners | None |
| Elf | Mage, Necromancer | Free Sneak |
| Dwarf | Warrior, Monk | Free Bash |
| Hobbit | Thief | Free Hide |
| Saurian | Warrior | None |

See the [[Classes and Races]] page for detailed stat tables.

### Step 3: Choose a Class
Pick from six classes:

| Class | Role | Prime Stat |
|-------|------|------------|
| Mage | Arcane damage/utility | Intelligence |
| Cleric | Healer/support | Wisdom |
| Thief | Stealth/backstab | Dexterity |
| Warrior | Melee tank/DPS | Strength |
| Monk | Martial arts/tank | Constitution |
| Necromancer | Minions/death magic | Intelligence |

**New player recommendation:** Start with **Warrior** (Human or Dwarf). Warriors are straightforward — hit things, collect loot, survive easily. Learn the game mechanics before trying more complex classes.

### Step 4: Distribute Statistics
You'll have some points to allocate across your five stats. Prioritize your prime stat (each class lists theirs above), then secondary stats based on your class.

---

## Your First Room

After character creation, you'll appear in the **starting area**. You should see a room description like:

```
The Town Square
   You are in the center of a small, well-kept town square...

[ Exits: north east south west ]
```

### Immediate First Commands
Type these immediately to orient yourself:

```
look               - Describe the room you're in
score              - Check your stats and HP
inventory          - What are you carrying?
equipment          - What are you wearing?
help newbie        - Read the in-game newbie help
```

---

## Getting Equipment

As a new character, you likely have minimal equipment. Head to the nearest **equipment shop** and the **armor shop** first, or use:

```
outfit
```

The `outfit` command gives new characters a basic gear set to start with.

---

## Understanding the Prompt

Your prompt shows your current status. A typical prompt looks like:

```
<1000/1000hp 300/300mn 500/500mv> 
```

- **hp** — Hit points (if this hits 0, you die)
- **mn** — Mana points (used for spells and psionic abilities)
- **mv** — Movement points (used when walking between rooms)

You can customize your prompt with `prompt <format>`.

---

## Basic Gameplay Loop

### 1. Find a hunting area
Use `areas` to list available areas, or ask veteran players where to hunt at your level. Low-level areas are usually near the starting town.

### 2. Kill mobs
```
kill <mob name>     - Attack a mob
```

Your character will auto-attack every combat round. Watch your HP and `flee` if you're about to die.

### 3. Loot the corpse
```
get all corpse      - Get everything from a corpse
```

Or enable auto-looting:
```
autoloot            - Toggle auto-looting corpses
autogold            - Toggle auto-collecting gold
```

### 4. Rest and regenerate
```
rest                - Rest to recover HP/mana/movement
sleep               - Sleep for fastest recovery
```

### 5. Practice skills
Visit a trainer or guildmaster and use:
```
practice            - List skills and current proficiency
practice <skill>    - Spend a practice to improve a skill
```

You gain practice sessions when you level up.

---

## Leveling Up

When you have enough experience points, you'll see:

```
You raise a level!  Your gain is: X/X hp, X/X mn, X/X mv practices.
```

After leveling, you get:
- **Practices** — spend these to improve skills
- **Trains** — spend these (using `train`) to increase base stats
- Increased HP/mana/movement maximum

> **Tip:** Don't spend trains randomly. Focus your trains on your **prime stat** first.

### Level Milestones
| Level | Unlock |
|-------|--------|
| 1 | Start, basic skills |
| 3 | `title` command, `shove` skill |
| 5 | `gainlist` and `teachlist` (view/buy skill groups) |
| 15 | Psionic abilities (psionic classes) |
| 60 | `beep` command |
| Max | `remort` to start over with permanent bonuses |

---

## Recall — Your Lifeline

If you're lost or in danger, type:

```
recall
/
```

Both do the same thing — recall you to your recall point (usually the town center). This costs movement points and **doesn't work in all areas**.

> **Death tip:** If you die, your corpse will contain all your equipment. Use `recall` quickly and return to your corpse before it decays.

---

## Important Survival Tips

### Watch your HP
If your HP drops below ~25%, consider fleeing:
```
flee
```

Set a wimpy threshold for auto-flee:
```
wimpy 200         - Auto-flee when HP drops below 200
```

### Don't get lost
Use `exits` to see where you can go. Use `look <direction>` to peek into the next room before entering.

```
scan              - See what's in adjacent rooms
exits             - List all available exits
```

### Use `consider` before attacking
```
consider <mob>    - Gauge if a mob is appropriate for your level
```

Output ranges from "You can kill it with your hands" to "Death will come swiftly" — respect the warning!

### Stay near a recall point early on
Don't wander into dangerous areas until you know the game well. Stick near town until level 5–10.

---

## Communication

Talk to other players using these commands:

```
gossip Hello everyone!    - Global chat channel (alias: . Hello everyone!)
say Hi there!             - Talk to players in your room (alias: ' Hi there!)
tell Playername Hey!      - Private message to a specific player
question How do I level?  - Ask a question on the help channel
```

New players are expected to ask questions — use the `question` channel freely!

---

## Groups

Grouping with other players speeds up leveling significantly and makes dangerous areas safer.

```
follow <leader>    - Start following another player
group <player>     - Add a player to your group (leader only)
groups             - See current group setup
gtell <message>    - Send message to whole group (alias: ; <message>)
```

**Group roles:**
- **Tank** — usually a warrior or monk, takes the hits
- **Healer** — cleric keeps everyone alive
- **DPS** — everyone else deals damage

---

## Skills vs. Spells

**Warriors and Thieves** have no mana — all their abilities are **skills** that activate automatically in combat (if learned) or by typing the skill name.

**Mages, Clerics, Monks, and Necromancers** have mana. **Spells** are cast with:

```
cast 'fireball' orc
cast 'cure light' self
cast 'armor'
```

Always put spell names in single quotes.

---

## Common Errors and What They Mean

| Error | Meaning |
|-------|---------|
| `You feel no life here.` | The mob you targeted is already dead |
| `You can't do that here.` | The command isn't valid in this room/position |
| `You have no idea how.` | You haven't learned that skill/spell |
| `You don't have enough energy.` | Not enough mana/movement |
| `Nothing to do here.` | No valid target for your action |
| `Your hands aren't free.` | You need a free hand for that action |
| `You are already fighting.` | Can't do that mid-combat |

---

## Useful Help Pages

The in-game help system has extensive documentation:

```
help <topic>       - Get help on any topic
help skills        - List all skills
help spells        - List all spells  
help commands      - List all commands
help classes       - Class information
help races         - Race information
help newbie        - Newbie tips
```

---

## Quick Reference Card

| I want to... | Command |
|-------------|---------|
| See my stats | `score` |
| Pick up gold + loot | `autogold` then `autoloot` |
| Attack a mob | `kill <name>` |
| Run away | `flee` |
| Get back to town | `recall` or `/` |
| Rest up | `rest` or `sleep` |
| Read in-game help | `help <topic>` |
| Talk globally | `. <message>` |
| Talk to room | `' <message>` |
| Private message | `tell <player> <message>` |
| Check my equipment | `equipment` |
| Train my stats | `train` |
| Practice skills | `practice` |
| Buy items | `list` then `buy <item>` |

---

Good luck, adventurer! May your battles be glorious and your loot be legendary.
