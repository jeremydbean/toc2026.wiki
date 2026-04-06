# Web Admin Panel

The ToC Web Admin is a FastAPI-based dashboard available on port **9001** when the server is run with `WEB_ADMIN_ENABLED=1`.

---

## Enabling the Web Admin

Set the following environment variables:

```bash
WEB_ADMIN_ENABLED=1
WEB_ADMIN_TOKEN=your_secret_token   # Required for all mutating API calls
WEB_ADMIN_HOST=0.0.0.0              # Interface to bind (default: 0.0.0.0)
WEB_ADMIN_PORT=9001                 # Port (default: 9001)
```

Docker example:

```bash
docker run -d \
  -p 9000:9000 \
  -p 9001:9001 \
  -e WEB_ADMIN_ENABLED=1 \
  -e WEB_ADMIN_TOKEN=supersecret \
  toc
```

Access the dashboard at `http://<host>:9001/`.

---

## Dashboard

The HTML dashboard (`/`) shows:
- **Server health** — whether the `merc` process is running
- **Live log tail** — last N lines from `/app/log/toc.log`
- **Command input** — send immortal commands directly to the game
- **Wizinfo broadcast** — send a message to all online immortals

---

## Live Log Streaming

The dashboard connects to the WebSocket endpoint `/ws/logs` to stream the game log in real time without needing to refresh the page. Lines are color-coded by severity.

You can also tail logs using the HTTP API:

```bash
curl -H "X-Admin-Token: supersecret" "http://localhost:9001/api/logs?lines=100"
```

---

## API Endpoints

All endpoints that modify server state require the `X-Admin-Token` header when `WEB_ADMIN_TOKEN` is set. Read-only endpoints (health, logs) also require the token for privacy.

### `GET /api/health`
Returns process health status.

```json
{
  "merc": true,
  "uvicorn": true
}
```

### `GET /api/logs?lines=200`
Returns the last N lines of the game log. `lines` is clamped to [1, 5000].

**Headers:** `X-Admin-Token: <token>`

### `POST /api/command`
Injects an immortal command into the game's queue (`/app/area/webadmin.queue`). The game loop processes this queue and executes commands as if typed by an invisible immortal.

**Headers:** `X-Admin-Token: <token>`

```json
{ "command": "goto 3001" }
```

### `POST /api/wizinfo`
Broadcasts a message to all online immortals.

**Headers:** `X-Admin-Token: <token>`

```json
{ "message": "Maintenance in 5 minutes", "level": 5 }
```

### `POST /api/backup`
Triggers a backup of the player directory.

**Headers:** `X-Admin-Token: <token>`

### `POST /api/shutdown`
Gracefully shuts down the game server.

**Headers:** `X-Admin-Token: <token>`

---

## Command Queue

Injected commands are appended to `/app/area/webadmin.queue`. The game's main loop (`comm.c`) reads this file each tick, processes each line as an immortal command, then clears the file.

This means there is a small delay (up to one game tick, typically 1–3 seconds) between issuing a command and it taking effect.

---

## WebSocket Log Stream

The `/ws/logs` endpoint streams new log lines to browser clients. This is used by the dashboard for real-time monitoring without polling.

Connection example (JavaScript):

```js
const ws = new WebSocket('ws://localhost:9001/ws/logs');
ws.onmessage = (e) => console.log(e.data);
```

---

## Security

- **Always set `WEB_ADMIN_TOKEN`** in production — without it, any network-visible host can run arbitrary immortal commands and shut down the server.
- **Do not expose port 9001 publicly** — use a reverse proxy (nginx, Caddy) with HTTPS if remote access is needed.
- **Token via header only** — the token should be sent as `X-Admin-Token`, not in the URL (to avoid logging).
- The web admin has no rate limiting; protect it behind a firewall or VPN for public servers.

---

## Files

| File | Description |
|------|-------------|
| `webadmin/server.py` | FastAPI application — routes, WebSocket, health checks |
| `webadmin/area_parser.py` | Area file parser — provides area browse/stats endpoints |
| `webadmin/requirements.txt` | Python dependencies (pinned versions) |
| `/app/area/webadmin.queue` | Command queue file read by the game loop |
