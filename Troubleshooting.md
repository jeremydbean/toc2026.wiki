# Troubleshooting

Common problems and their solutions for running, connecting to, and playing Times of Chaos.

---

## Table of Contents
- [Build & Compilation Issues](#build--compilation-issues)
- [Server Won't Start](#server-wont-start)
- [Can't Connect](#cant-connect)
- [Server Crashes](#server-crashes)
- [Area File Issues](#area-file-issues)
- [Player File Issues](#player-file-issues)
- [Web Admin Issues](#web-admin-issues)
- [Docker Issues](#docker-issues)
- [In-Game Issues](#in-game-issues)

---

## Build & Compilation Issues

### `gcc: command not found`
**Problem:** GCC is not installed.

**Fix:**
```bash
# Ubuntu/Debian
sudo apt-get install build-essential

# macOS
xcode-select --install
# or: brew install gcc
```

### `fatal error: crypt.h: No such file or directory`
**Problem:** On macOS, the `<crypt.h>` header is not available.

**Fix:** Build using Docker instead of compiling natively:
```bash
docker build -t toc .
docker run -p 9000:9000 toc
```

Alternatively, see `AGENTS.md` for the conditional include guard fix in `merc.h`.

### `error: conflicting types for 'strlcpy'`
**Problem:** On macOS, the system provides `strlcpy`/`strlcat` which conflicts with the game's own implementation.

**Fix:** Use Docker (recommended), or apply the `#ifndef __APPLE__` guard described in `AGENTS.md`.

### Linker errors (`undefined reference to 'crypt'`)
**Problem:** Missing libcrypt on some Linux systems.

**Fix:**
```bash
sudo apt-get install libcrypt-dev
# Ubuntu 22+:
sudo apt-get install libxcrypt-dev
```

### Many warnings during compilation
The default build emits clean output. If you see warnings:
- Ensure correct flags: `make WARNFLAGS='-Wall -Wextra'`
- GCC 4.8+ required
- Verify the Makefile hasn't been modified incorrectly

### `make: Nothing to be done for 'all'`
Nothing has changed since last build. Run:
```bash
make clean && make
```

---

## Server Won't Start

### `Could not open area/area.lst`
**Problem:** Running the server from the wrong directory.

**Fix:** The server must run from the `area/` directory. The `docker-entrypoint.sh` handles this automatically.
```bash
cd /path/to/toc/area && ./merc 9000
```

### `Error in area file area/somefile.are`
**Problem:** A `.are` file has a syntax error.

**Fix:**
1. Open that `.are` file and look for:
   - Missing trailing `~` on strings
   - Incorrect vnum ranges
   - Malformed reset commands
2. See the [[Area Building Guide]] for correct format

### `Address already in use (port 9000)`
**Problem:** Another process is already using port 9000.

**Fix:**
```bash
# Find what's using port 9000
lsof -i :9000

# Kill the old process
kill -9 <PID>
```

### Server starts but immediately exits
1. Check `log/toc.log` for the error:
   ```bash
   tail -100 log/toc.log
   ```
2. Common causes:
   - Corrupt area file (see Area File Issues)
   - Missing files in `area/`
   - Bad `area.lst` entry pointing to a non-existent file

---

## Can't Connect

### `Connection refused`
**Problem:** The server is not running, or it's on a different port.

**Fix:**
```bash
# Check if merc is running
ps aux | grep merc

# Default connection
telnet localhost 9000
```

### Connected but no output
**Problem:** Firewall is blocking the connection, or the server is stuck.

**Fix:**
```bash
# Allow port 9000 through firewall (Linux)
sudo ufw allow 9000

# Test from localhost
telnet 127.0.0.1 9000
```

### `Connection timed out`
**Problem:** Network or firewall issue on a remote server.

**Fix:**
1. Verify the server IP address
2. Ensure TCP/9000 is open in cloud firewall rules (AWS Security Groups, GCP Firewall Rules, etc.)
3. Test from the server itself: `telnet 127.0.0.1 9000`

### Can connect but immediately disconnected
1. Check `area/ban.txt` — your IP might be banned
2. Check the server log:
   ```bash
   tail -50 log/toc.log
   ```

---

## Server Crashes

### Segfault / Crash after a few ticks
**Problem:** A common source was infinite loops in `component_update()` for random vnum searches.

**Status:** Fixed in current codebase. If you see this, ensure your code is up to date.

### Crash when loading a specific area
1. Remove the area from `area.lst` temporarily
2. Restart the server
3. Narrow down which section causes the crash
4. Check for:
   - Object/mob using an unrecognized flag value
   - Spec_fun name that doesn't exist
   - Malformed vnum references

### Crash when a player casts a spell
**Problem:** Spell effect is hitting a NULL pointer (use-after-free after kill).

**Status:** Most UAF bugs are fixed in April 2026 patches. Update your code.

### Checking for crashes
```bash
# View the crash log
tail -200 log/toc.log

# Docker container logs
docker logs <container_name> 2>&1 | tail -100
```

---

## Area File Issues

### `Vnum not found` during boot
**Problem:** A reset references a vnum that doesn't exist in any loaded area.

**Fix:**
1. Which area should contain that vnum?
2. Is that area in `area.lst`?
3. Has the vnum been deleted or changed?

### Mob/Object not spawning
**Problem:** An M or O reset in `#RESETS` isn't creating the mob/object.

**Fix:**
1. Verify the vnum exists in `#MOBILES`/`#OBJECTS`
2. Check the reset format:
   ```
   M 0 <mob_vnum> <max_world> <room_vnum>   (mob spawn)
   O 0 <obj_vnum> <max_world> <room_vnum>   (object in room)
   G 0 <obj_vnum> <max_world>               (give to last mob)
   E 0 <obj_vnum> <max_world> <wear_loc>    (equip on last mob)
   ```
3. Check that the room vnum exists in the same area file

### Area not loading at all
1. Confirm the filename is in `area/area.lst`
2. Check for syntax errors
3. Verify file encoding is latin-1 (not UTF-8)

### Weird characters in descriptions
**Problem:** Text editor saved in UTF-8 or added a BOM.

**Fix:**
```bash
iconv -f utf-8 -t latin-1//TRANSLIT myarea.are -o myarea_fixed.are
```

---

## Player File Issues

> **Note:** Do not manually modify player files without explicit permission. Always backup before editing.

### Player can't log in after crash
**Problem:** Player file may be corrupt from a crash during save.

**Fix:**
1. Check `player/<playername>` file for truncated lines
2. Check backup in `backups/` — the server auto-backs up player files
3. Immortals can use `prestore <player>` to restore from backup

### Player lost levels/items after restart
- Check `backups/<playername>` for recent backups
- Immortals can use `prestore <player>` to restore

### `Player not found` when using immortal commands
Player file names are case-sensitive. Use exact name:
```
finger PlayerName
pstat PlayerName
```

---

## Web Admin Issues

### Web admin not loading (port 9001)
**Problem:** The web admin service isn't running.

**Fix:**
```bash
# Check if uvicorn is running
ps aux | grep uvicorn

# In Docker, check environment variable
docker inspect <container> | grep WEB_ADMIN_ENABLED
```

Required environment variables:
```bash
WEB_ADMIN_ENABLED=1
WEB_ADMIN_HOST=0.0.0.0
WEB_ADMIN_PORT=9001
```

### `401 Unauthorized` on web admin
**Problem:** `WEB_ADMIN_TOKEN` is set and you haven't provided it.

**Fix:** Include the token in API calls:
```bash
curl -H "X-Admin-Token: yourtoken" http://localhost:9001/api/health
```

### Web admin loads but commands don't execute
1. Check that `area/webadmin.queue` exists and is writable
2. Look at the game log for queue errors

---

## Docker Issues

### Docker build fails
```bash
# Clean build (no cache)
docker build --no-cache -t toc .

# Check disk space
df -h
```

### Container starts but MUD not accessible
```bash
# Check port mapping
docker ps

# Ensure ports are published
docker run -p 9000:9000 -p 9001:9001 toc

# Check container logs
docker logs <container_name>

# Shell into container
docker exec -it <container_name> bash
```

### Persistent data not surviving container restart
**Fix:** Use volume mounts:
```bash
docker run -d \
  -p 9000:9000 \
  -p 9001:9001 \
  -v ./player:/app/area/player \
  -v ./log:/app/log \
  -v ./backups:/app/area/backups \
  --name toc toc
```

Or use `docker-compose up -d`.

---

## In-Game Issues

### Can't cast spells
- Check sufficient **mana** (`score` to see mana)
- Ensure the spell is in your `spells` list
- Some spells require standing (not sitting/sleeping)
- Verify the target is valid

### Skills not working
- `skills` — check if the skill shows 0% (not practiced)
- Some skills are passive and activate automatically in combat
- Make sure you're in the correct position for that skill

### `You don't have enough training sessions`
Trains are awarded when you level. Use them with:
```
train str
train int
```

### Can't `gain` a skill group
- Must be **standing** near the correct **guildmaster**
- Use `gainlist` to see what's available from your current location

### Stuck in a room with no exits
```
recall
/
```

If recall doesn't work, contact an immortal for assistance.

### Lost your corpse
Corpses decay after a number of ticks:
1. Recall to safety
2. Ask a group member or immortal to retrieve your corpse
3. Immortals can use the `restore` command to help with equipment

---

## Useful Diagnostic Commands (Immortals)

| Command | Use |
|---------|-----|
| `stat <player>` | Full stats on a player |
| `sockets` | List all active connections |
| `log <player>` | Toggle logging all commands from a player |
| `memory` | Check server memory usage |
| `vnum room <number>` | Look up a room by vnum |
| `vnum mob <number>` | Look up a mob by vnum |
| `vnum obj <number>` | Look up an object by vnum |
| `finger <player>` | Player info (online or offline) |

---

## Getting Help

If you can't resolve an issue:

1. **Check the logs:** `tail -100 log/toc.log`
2. **Ask in-game:** Use the `question` channel
3. **Contact an immortal:** Use `tell <immortal_name> <message>`
4. **File a bug report:** `bug <description>` in-game, or open an issue on GitHub
