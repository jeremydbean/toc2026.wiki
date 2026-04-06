# Deploying ToC

This page covers all deployment options for running the Times of Chaos MUD server.

---

## Recommended: Docker

Docker is the recommended deployment method — it provides a consistent build environment and handles all dependencies.

### Requirements
- [Docker](https://docs.docker.com/get-docker/) 20+
- [Docker Compose](https://docs.docker.com/compose/) (optional, for volume management)

### Quick Start

```bash
# Build the image
docker build -t toc .

# Run with ports exposed
docker run -d \
  --name toc \
  -p 9000:9000 \
  -p 9001:9001 \
  toc
```

### With Persistent Data (Recommended)

```bash
docker run -d \
  --name toc \
  -p 9000:9000 \
  -p 9001:9001 \
  -v $(pwd)/player:/app/player \
  -v $(pwd)/backups:/app/backups \
  -v $(pwd)/log:/app/log \
  toc
```

### With Web Admin

```bash
docker run -d \
  --name toc \
  -p 9000:9000 \
  -p 9001:9001 \
  -e WEB_ADMIN_ENABLED=1 \
  -e WEB_ADMIN_TOKEN=your_secret_token_here \
  -v $(pwd)/player:/app/player \
  -v $(pwd)/backups:/app/backups \
  -v $(pwd)/log:/app/log \
  toc
```

### Using Docker Compose

```bash
docker compose up -d
```

See `docker-compose.yml` in the repository root for volumes and environment variables.

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `PORT` / `MUD_PORT` | `9000` | Telnet game port |
| `WEB_ADMIN_ENABLED` | _(unset)_ | Set to `1` to enable the web admin panel |
| `WEB_ADMIN_HOST` | `0.0.0.0` | Interface the web admin binds to |
| `WEB_ADMIN_PORT` | `9001` | Web admin HTTP port |
| `WEB_ADMIN_TOKEN` | _(unset)_ | Secret token required for all mutating API calls. **Set this in production.** |

### Viewing Logs

```bash
# Follow live logs
docker logs -f toc

# View last 100 lines
docker logs --tail=100 toc
```

---

## Native Linux Build

For development on Ubuntu/Debian:

### Prerequisites

```bash
sudo apt-get update
sudo apt-get install -y build-essential gcc libm-dev
# Optional for web admin:
pip3 install fastapi uvicorn pydantic
```

### Build

```bash
git clone https://github.com/jeremydbean/toc2026.git
cd toc2026
make
```

The `merc` binary is output to the repository root. The Makefile uses `gcc -std=gnu89 -O2 -fcommon -DROM`.

### Run

```bash
cd area
cp ../merc .
./merc 9000 &
```

> **Important:** Include the `&` or the process will terminate when you log off. Use `nohup ./merc 9000 &` when running on a headless server.

### Web Admin (optional)

```bash
cd webadmin
pip3 install -r requirements.txt
WEB_ADMIN_TOKEN=yourtoken uvicorn server:app --host 0.0.0.0 --port 9001
```

---

## CMake Build (Alternative / Development)

CMake supports C17 and optional sanitizers for development:

```bash
# Standard build
cmake -B build
cmake --build build
# Binary at: build/bin/rom

# With AddressSanitizer + UBSan (recommended for development)
cmake -B build -DENABLE_SANITIZERS=ON
cmake --build build
```

---

## macOS Notes

Native macOS builds require two fixes (both applied in the codebase):

1. **`<crypt.h>` missing** — guarded with `#ifndef __APPLE__` in `src/merc.h`
2. **`strlcpy`/`strlcat` collision** — macOS provides these natively; the local implementations in `src/string_safe.c` are wrapped with `#ifndef __APPLE__` guards

Despite these patches, **Docker is still recommended** for macOS development because cross-platform edge cases are more likely to surface natively.

---

## Port Reference

| Port | Protocol | Purpose |
|------|----------|---------|
| 9000 | TCP/Telnet | Game server |
| 9001 | HTTP/WebSocket | Web admin panel |

---

## Process Management with Monit

To automatically restart the MUD after a crash:

```bash
sudo apt-get install monit
sudo nano /etc/monit/conf.d/merc
```

Add:

```
check host localhost with address 127.0.0.1
  start program = "/bin/bash -c '/home/toc/startup.sh'"
  stop program  = "/bin/bash -c '/home/toc/toc_kill.sh'"
  if failed port 9000 then exec "/bin/bash -c '/home/toc/startup.sh'"
```

Then:

```bash
sudo monit reload
sudo monit validate
```

---

## Directory Layout at Runtime

```
/app/
├── area/         Area files and world data (.are)
│   ├── area.lst  Master area load list
│   └── ...
├── player/       Saved player characters (DO NOT DELETE)
├── backups/      Automated backup archives
├── log/          Server log files (toc.log)
├── gods/         Immortal player files
└── merc          Game binary
```

---

## Security Recommendations

1. **Set `WEB_ADMIN_TOKEN`** — without it, any host that can reach port 9001 can run any immortal command.
2. **Firewall port 9001** — don't expose the web admin to the public internet. Use a reverse proxy (nginx, Caddy) with HTTPS and additional auth if you need remote access.
3. **Firewall management** — port 9000 (Telnet) has no encryption. For public deployments consider an SSH tunnel or Stunnel wrapper.
4. **Volume mounts** — never mount `player/` or `gods/` as writable unless you trust the container fully.

---

## Backup and Restore

The game automatically creates backups in `/app/backups/` when the backup command is run via web admin. Manual backup:

```bash
tar -czf backups/manual-$(date +%Y%m%d-%H%M%S).tar.gz player/
```
