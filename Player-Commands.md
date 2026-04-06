# Player Command Reference

Complete reference for all player-available commands in Times of Chaos. Commands are grouped by category. Aliases are listed in parentheses where applicable.

**Position abbreviations used in this page:**
- **Any** — works at any position including dead/unconscious
- **Sleeping** — requires at least sleeping state
- **Resting** — requires resting or better
- **Standing** — requires standing
- **Fighting** — only usable during combat

---

## Movement

| Command | Aliases | Position | Description |
|---------|---------|----------|-------------|
| `north` | `n` | Standing | Move north |
| `south` | `s` | Standing | Move south |
| `east` | `e` | Standing | Move east |
| `west` | `w` | Standing | Move west |
| `up` | `u` | Standing | Move up |
| `down` | `d` | Standing | Move down |
| `northeast` | `ne` | Standing | Move northeast |
| `northwest` | `nw` | Standing | Move northwest |
| `southeast` | `se` | Standing | Move southeast |
| `southwest` | `sw` | Standing | Move southwest |
| `enter <obj>` | | Standing | Enter a portal or special object |
| `run <directions>` | | Standing | Run multiple steps (e.g., `run nneew`) |
| `speedwalk <string>` | | Standing | Same as run — rapid multi-step movement |
| `climb` | | Standing | Climb a climbable object or exit |
| `ride` | `mount` | Standing | Mount a rideable mob |
| `dismount` | | Any | Dismount from your current mount |
| `recall` | `/` | Fighting | Return to recall point (costs movement) |
| `flee` | | Fighting | Attempt to escape combat |
| `track <target>` | | Standing | Track a mob or player by scent |
| `search` | | Standing | Search the room for hidden exits or objects |
| `crawl <dir>` | | Resting | Move while prone/resting |

### Psionic / Special Movement (level 15 psionic class)

| Command | Aliases | Description |
|---------|---------|-------------|
| `astral walk <target>` | | Teleport to a target player |
| `project` | | Project your astral form to an adjacent room |
| `shift` | | Phase-shift to an adjacent room bypassing barriers |
| `telekinesis <obj>` | `tk` | Move objects with your mind |

---

## Combat

| Command | Aliases | Position | Description |
|---------|---------|----------|-------------|
| `kill <target>` | `hit` | Fighting | Attack a target |
| `murder <target>` | | Fighting | Attack a player (PK — bypasses some safety checks) |
| `backstab <target>` | `bs` | Standing | Backstab a target (thief skill) |
| `bash <target>` | | Fighting | Bash a target with your shield (warrior skill) |
| `berserk` | | Fighting | Enter a berserk rage (warrior skill) |
| `blinding` | | Fighting | Blinding fists strike |
| `dirt <target>` | | Fighting | Throw dirt in a target's eyes |
| `disarm <target>` | | Fighting | Knock weapon from target's hand |
| `doorbash <dir>` | | Standing | Bash open a locked door |
| `fists` | | Fighting | Fists of fury combo attack (monk skill) |
| `flee` | | Fighting | Flee from combat |
| `kick <target>` | | Fighting | Kick your target |
| `nerve <target>` | | Fighting | Nerve damage strike |
| `rescue <target>` | | Fighting | Rescue an ally being attacked |
| `smite <target>` | | Fighting | Smite attack (paladin/cleric) |
| `steal <item> <target>` | | Standing | Steal an item from a target (thief skill) |
| `stunning` | | Fighting | Stunning blow |
| `trip <target>` | | Fighting | Trip your target |
| `shoot <target>` | | Resting | Shoot with a ranged weapon |

### Psionic Combat (level 15 psionic class, during combat)

| Command | Description |
|---------|-------------|
| `confuse` | Confuse a target, reducing their accuracy |
| `ego whip` | Ego whip psionic attack |
| `enervate` | Drain target's energy |
| `mindbar` | Create a mind barrier |
| `mindblast` | Psionic blast attack |
| `mindleech` | Drain target's psionic energy |
| `nightmare` | Inflict nightmarish visions on target |
| `pyrotechnics` | Psionic fire area attack |
| `torment` | Inflict mental torment |
| `transfusion` | Transfer HP from target to self |

---

## Object Interaction

| Command | Aliases | Position | Description |
|---------|---------|----------|-------------|
| `get <item>` | `take` | Resting | Pick up an item from the room or a container |
| `get all` | | Resting | Get all items from the room |
| `get all <container>` | | Resting | Get all items from a container |
| `drop <item>` | | Resting | Drop an item |
| `put <item> <container>` | | Resting | Put an item into a container |
| `give <item> <target>` | | Resting | Give an item to another character |
| `wear <item>` | `wield`, `hold` | Resting | Wear/wield/hold an item |
| `remove <item>` | | Resting | Remove a worn item |
| `secondary <item>` | | Resting | Wield an item in your off-hand |
| `eat <item>` | | Resting | Eat food |
| `drink <container>` | | Resting | Drink from a container |
| `fill <container>` | | Resting | Fill a drink container from a fountain |
| `brandish` | | Resting | Brandish a held staff |
| `quaff <potion>` | | Resting | Drink a potion |
| `recite <scroll> [target]` | | Resting | Read a scroll (cast its spell) |
| `zap <target>` | | Resting | Zap a target with a wand |
| `open <door/obj>` | | Resting | Open a door or container |
| `close <door/obj>` | | Resting | Close a door or container |
| `lock <door/obj>` | | Resting | Lock a door or container |
| `unlock <door/obj>` | | Resting | Unlock a door or container |
| `pick <lock>` | | Resting | Pick a lock (thief skill) |
| `examine <obj>` | | Resting | Examine an object in detail |
| `read <obj>` | | Resting | Read a book, sign, or scroll |
| `flip <obj>` | | Resting | Flip a coin or small object |
| `pull <obj>` | | Resting | Pull a lever or rope |
| `push <obj>` | | Resting | Push a button or object |
| `move <obj>` | | Resting | Move furniture |
| `jump <obj>` | | Resting | Jump onto or over an object |
| `sacrifice <obj>` | `junk` | Resting | Sacrifice an object to your deity for gold |
| `donate <item>` | | Resting | Donate an item to the donation pile |
| `compare <item> [item2]` | | Resting | Compare two items |
| `value <item>` | | Resting | Ask a shopkeeper how much an item is worth |

---

## Information

| Command | Position | Description |
|---------|----------|-------------|
| `look` | Resting | Look at the current room |
| `look <target>` | Resting | Look at a mob, player, or object |
| `score` | Any | Display your character statistics |
| `inventory` | Any | List carried items |
| `equipment` | Any | List worn/wielded items |
| `affect` | Any | List active affects on your character |
| `attribute` | Any | Display your base and modified attributes |
| `skills` | Any | List your practiced skills |
| `spells` | Any | List your known spells |
| `scan` | Resting | Scan adjacent rooms for mobs/players |
| `exits` | Resting | List available exits |
| `consider <target>` | Resting | Gauge how dangerous a mob is |
| `lore <obj>` | Resting | Identify an object (uses lore skill) |
| `where [target]` | Resting | Show location of a player or mob |
| `who` | Any | List online players |
| `whois <player>` | Any | Detailed info on a player |
| `areas` | Any | List all loaded areas |
| `time` | Any | Show in-game time and date |
| `weather` | Resting | Show current weather |
| `commands` | Any | List available commands |
| `help <topic>` | Any | Get help on a topic |
| `socials` | Any | List available social commands |
| `changes` | Any | Read recent game changes |
| `news` | Any | Read the news board |
| `story` | Any | Read the story board |
| `rules` | Any | Read the game rules |
| `motd` | Any | Display the message of the day |
| `credits` | Any | View credits |
| `wizlist` | Any | View the immortal staff list |
| `topten` | Any | View the top ten players |
| `count` | Sleeping | Show number of players online |
| `report` | Resting | Report your current stats to the room |
| `worth` | Sleeping | Show your gold and bank balance |
| `danger` | Any | Show danger sense information |
| `pkill` | Sleeping | View PK statistics |
| `listen` | Resting | Listen for sounds in adjacent rooms |

---

## Communication

| Command | Aliases | Position | Description |
|---------|---------|----------|-------------|
| `say <message>` | `'` | Resting | Speak to everyone in the room |
| `tell <player> <message>` | | Sleeping | Send a private message to a player |
| `reply <message>` | | Sleeping | Reply to the last tell you received |
| `emote <action>` | `,` | Resting | Perform an emote action |
| `yell <message>` | | Resting | Yell — heard in adjacent rooms |
| `shout <message>` | | Resting | Shout — heard zone-wide |
| `gossip <message>` | `.` | Sleeping | Global chat channel |
| `question <message>` | | Sleeping | Ask a question on the question channel |
| `music <message>` | | Sleeping | Music/OOC channel |
| `gtell <message>` | `;` | Any | Group tell — message to your group |
| `note` | | Sleeping | Read/write the note boards |
| `channels` | | Any | Toggle communication channels on/off |
| `quiet` | | Sleeping | Toggle quiet mode (suppress channel messages) |
| `deaf` | | Any | Toggle hearing shouts |
| `beep <player>` | | Any | Send a beep to a player (level 60+) |
| `castle` | `cc`, `-` | Sleeping | Castle channel |
| `cgos` | | Sleeping | Castle gossip channel |
| `cc` | | Sleeping | Castle channel (alias) |
| `godtalk` | | Any | Immortal/god channel (immortals only) |
| `immtalk` | `:` | Any | Immortal talk channel (immortals only) |
| `ignore <player>` | | Any | Ignore tells from a player |
| `info` | | Sleeping | Show/toggle the info channel (kill announcements, etc.) |

---

## Character Management

| Command | Position | Description |
|---------|----------|-------------|
| `practice [skill]` | Sleeping | Spend practice sessions to improve skills |
| `train [stat]` | Resting | Spend trains to improve base stats |
| `gain [group]` | Standing | Learn a skill group from a guildmaster |
| `gainlist` | Sleeping | List available skill groups (level 5+ only) |
| `groups` | Sleeping | List your current skill groups |
| `group [player]` | Sleeping | Group with a player or view group |
| `follow <player>` | Resting | Follow another character |
| `join <castle>` | Standing | Join a castle |
| `leveling` | Sleeping | View leveling information |
| `remort` | Sleeping | Remort (reincarnate at higher tier) |
| `save` | Any | Save your character |
| `quit` | Any | Quit the game |
| `delete` | Any | **Permanently** delete your character |
| `password <old> <new>` | Any | Change your password |
| `title <text>` | Any | Set your title (level 3+) |
| `description` | Any | Set your character description |
| `prompt <format>` | Any | Customize your prompt string |
| `aliases` | Any | Manage command aliases |
| `outfit` | Resting | Get starting equipment (newbies) |

---

## Positions & Rest

| Command | Position | Description |
|---------|----------|-------------|
| `sleep` | Sleeping | Go to sleep (maximum HP/mana/move regen) |
| `rest` | Sleeping | Rest (moderate regen, can use most commands) |
| `sit` | Sleeping | Sit down |
| `stand` | Sleeping | Stand up |
| `wake` | Sleeping | Wake up from sleep |

---

## Skills & Spells

| Command | Position | Description |
|---------|----------|-------------|
| `cast '<spell>' [target]` | Fighting | Cast a spell |
| `cast` with no args | Any | Show castable spells |
| `brew <herb list>` | Resting | Brew a potion using herbs (alchemist skill) |
| `concoct` | Resting | Concoct a mixture |
| `scribe <scroll>` | Any | Scribe a scroll |
| `hide` | Resting | Hide in the room |
| `sneak` | Standing | Move silently |
| `stealth` | Standing | Enter deep stealth mode |
| `levitate` | Resting | Levitate off the ground |
| `iron` | Resting | Iron skin (monk skill) |
| `steel` | Resting | Steel fist (monk skill) |
| `turn <undead>` | Resting | Turn undead (cleric skill) |
| `visible` | Sleeping | Remove invisibility/hide |
| `clairvoyance` | Resting | Psionic clairvoyance (level 15+) |
| `psionic` | Fighting | Psionic armor (level 15+) |
| `psychic` | Standing | Psychic shield (level 15+) |

---

## Economy

| Command | Position | Description |
|---------|----------|-------------|
| `buy <item>` | Resting | Buy an item from a shopkeeper |
| `sell <item>` | Resting | Sell an item to a shopkeeper |
| `list` | Resting | List a shopkeeper's inventory |
| `heal` | Resting | Buy healing from a healer NPC |
| `repair <item>` | Resting | Repair damaged equipment |
| `exchange` | Resting | Exchange currency |
| `convert` | Resting | Convert currency/items |
| `deposit <amount>` | Resting | Deposit gold in the bank |
| `withdraw <amount>` | Resting | Withdraw gold from the bank |
| `balance` | Resting | Check your bank balance |
| `split <amount>` | Resting | Split gold with your group |

---

## Casino

| Command | Position | Description |
|---------|----------|-------------|
| `slots <bet>` | Standing | Play the slot machine |
| `bet <amount> <choice>` | Standing | Place a bet |
| `roulette <bet>` | Standing | Play roulette |
| `poker` | Standing | Play poker |

---

## Options & Preferences

| Command | Description |
|---------|-------------|
| `autolist` | Toggle auto-list shop contents on enter |
| `autoassist` | Toggle auto-assist groupmates in combat |
| `autoexit` | Toggle showing exits in room descriptions |
| `autogold` | Toggle auto-collecting gold after kills |
| `autoloot` | Toggle auto-looting corpses after kills |
| `autosac` | Toggle auto-sacrificing corpses |
| `autosplit` | Toggle auto-splitting gold with group |
| `brief` | Toggle brief room descriptions |
| `compact` | Toggle compact display mode |
| `color` | Toggle ANSI color output |
| `scroll <lines>` | Set your scroll/page length |
| `wimpy <hp>` | Set HP threshold for automatic fleeing |
| `nofollow` | Toggle preventing others from following you |
| `noloot` | Toggle preventing group members from looting your corpse |
| `nosummon` | Toggle preventing you from being summoned |
| `afk <message>` | Set away-from-keyboard message |
| `arrive <msg>` | Set custom arrival message |
| `depart <msg>` | Set custom departure message |

---

## Miscellaneous

| Command | Description |
|---------|-------------|
| `bug <text>` | Report a bug |
| `idea <text>` | Submit an idea |
| `typo <text>` | Report a typo |
| `roll <dice>` | Roll dice (e.g., `roll 2d6`) |
| `order <mob> <command>` | Order a charmed mob to do something |
| `where <target>` | Find where a player or mob is |
| `pose` | Pose for your class |
| `shove <target>` | Shove a player (level 3+) |
| `grantpsi` | Grant psionic access (special) |

---

## Command Shortcuts Reference

| Shortcut | Full Command |
|----------|-------------|
| `'` | `say` |
| `,` | `emote` |
| `.` | `gossip` |
| `;` | `gtell` |
| `:` | `immtalk` (immortals) |
| `-` | `castle` |
| `/` | `recall` |
| `bs` | `backstab` |
| `ne` | `northeast` |
| `nw` | `northwest` |
| `se` | `southeast` |
| `sw` | `southwest` |
| `tk` | `telekinesis` |
