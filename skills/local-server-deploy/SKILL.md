---
name: local-server-deploy
description: This skill should be used when deploying a project (Node.js/Python/static site) onto the local Linux server so that other people on the LAN can access it via an exposed port. It generates a standardized `start.sh` + `watchdog.sh` toolkit per project that supports start/stop/restart/status/logs, log rotation, port-occupied detection, orphan cleanup, and an auto-healing watchdog. Trigger phrases include "部署到本服务器"、"暴露内网端口"、"让别人访问"、"加守护进程"、"后台跑起来"、"开机自动重启"、"deploy locally", or any time the user asks to publish a project on this very machine without using systemd/pm2/Docker.
---

# Local Server Deploy

## Purpose

Standardize how projects are deployed on this Linux box so every project follows the same conventions:

- Background process via `setsid + nohup` (no systemd / pm2 dependency)
- A single `./start.sh` with `start / -d / stop / restart / status / logs`
- Rolling log files `server.log.1..5`
- A separate `./watchdog.sh` that pings the health URL every 20s and auto-restarts on consecutive failures
- `.env`-based config for `PORT` / `HOST` / `HEALTH_PATH`
- Bind to `0.0.0.0` so LAN peers can reach it; loopback used only for health checks

This is the same pattern used by the Daily Digest, ai-kanban, and arbitrage projects on this machine. Reuse it rather than inventing a new one each time.

## When to Use

Use this skill whenever the user asks to:

- Deploy a project on the current local server and expose a port to the LAN
- Run a project in the background with auto-restart on crash
- Add `start.sh` / `watchdog.sh` to a project that doesn't yet have them
- Migrate a project that's currently running via raw `nohup` / `python3 server.py &` to a managed setup
- Standardize an existing ad-hoc deployment

Do NOT use this skill for:

- Cloud deployments (CloudBase / EdgeOne / Lighthouse / AnyDev) — use the corresponding integration tool
- Containerized deployment (Docker / k8s)
- Production setups requiring Nginx reverse proxy or HTTPS termination (out of scope; user can add Nginx on top)
- Windows / macOS hosts (`setsid` semantics differ)

## Files in This Skill

```
local-server-deploy/
├── SKILL.md                          (this file)
├── assets/
│   ├── start.sh.tpl                  Bash template for the per-project launcher
│   ├── watchdog.sh.tpl               Bash template for the health-checking daemon
│   └── gitignore.snippet             Lines to append to .gitignore
└── references/
    ├── recipes.md                    `_run_cmd` / `_ensure_deps` recipes per project type
    ├── port-registry.md              Live registry of ports already in use on this host
    └── troubleshooting.md            Common failure modes and fixes
```

## Workflow

Follow these steps in order. Skip a step only when its output is already known.

### Step 1 — Inspect the target project

Determine three things:

1. **Entry type**: Node.js single file (`node x.js`), Python single file (`python3 x.py`), pure static directory, or other.
2. **Whether the entry honors `process.env.PORT` / `os.environ['PORT']`**. If it hardcodes the port, edit the source so the port is configurable, otherwise `.env` and `PORT=` overrides won't work.
3. **A safe health check path** — usually `/`, but for API services pick a lightweight GET endpoint that returns 200 fast.

Useful commands:

```bash
ls <project>
cat <project>/package.json 2>/dev/null
cat <project>/requirements.txt 2>/dev/null
grep -RnE 'app\.listen|uvicorn\.run|HTTPServer|http\.server' <project> | head
```

### Step 2 — Pick a port

Read `references/port-registry.md` and pick an unused port. Verify it really is free on the box:

```bash
ss -ltnp | grep ':<PORT> ' || echo 'free'
```

Prefer 3002+ for Node and 8002+ for Python. Append a new row to `port-registry.md` once chosen.

### Step 3 — Choose a recipe

Read `references/recipes.md` and pick the recipe that matches the entry type (A=Node single entry, B=Python single entry, C=static dir, D=generic). The recipe gives the exact bodies to substitute for `{{RUN_CMD_BODY}}` and `{{ENSURE_DEPS_BODY}}`.

### Step 4 — Render `start.sh` and `watchdog.sh` into the project

Read both `assets/start.sh.tpl` and `assets/watchdog.sh.tpl`, then use the file-edit tools to write rendered versions into the project root. Replace these placeholders:

| Placeholder | Replace with |
|---|---|
| `{{PROJECT_NAME}}` | Short project identifier, e.g. `arbitrage` |
| `{{PORT}}` | Port chosen in Step 2 |
| `{{HEALTH_PATH}}` | Path string starting with `/`, e.g. `/` or `/api/health` |
| `{{PROC_PATTERN}}` | A `pkill -f` pattern unique enough to match this project's runtime process and not anything else (see recipes) |
| `{{RUN_CMD_BODY}}` | Recipe's `_run_cmd` body |
| `{{ENSURE_DEPS_BODY}}` | Recipe's `_ensure_deps` body |

After writing, `chmod +x start.sh watchdog.sh`.

### Step 5 — Update `.gitignore`

Append the contents of `assets/gitignore.snippet` to the project's `.gitignore` (create it if missing). Do NOT delete existing entries.

### Step 6 — Make the entry config-driven if needed

If Step 1 found hardcoded `localhost` URLs in frontend code, change them to same-origin (empty base) so LAN peers reach the proxy through whatever host they used to load the page. Example pattern (from arbitrage):

```js
// before
const PROXY_BASE = 'http://localhost:3001';
// after
const PROXY_BASE = '';  // same-origin
```

If the server hardcodes the listen port/host, change it to:

```js
const PORT = parseInt(process.env.PORT, 10) || <default>;
const HOST = process.env.HOST || '0.0.0.0';
app.listen(PORT, HOST, ...);
```

### Step 7 — Launch and verify

```bash
cd <project>
./start.sh -d
./watchdog.sh start
./start.sh status         # expect ✅ + LISTEN line + "health: HTTP 200"
./watchdog.sh status
```

If the status command does not show HTTP 200, read the troubleshooting file before retrying.

### Step 8 — Output the access info

Report to the user:

1. **Frontend URL** built from the host's primary LAN IP (`hostname -I | awk '{print $1}'`) plus the chosen port
2. **PIDs** for the service and watchdog
3. **Operations cheatsheet** — `status`, `logs`, `restart`, and the `watchdog.sh stop` → `start.sh stop` ordering for full shutdown
4. A reminder about firewall / security group: if the LAN access fails, the box's `iptables` / cloud security group probably needs to allow the inbound TCP port.

### Step 9 — Update the port registry

Append the new project to `references/port-registry.md` so the next deployment doesn't pick the same port.

## Key Conventions Worth Preserving

- **PID files are hidden**: `.server.pid` and `.watchdog.pid` (start with a dot).
- **Logs live at the project root**: `server.log` and `watchdog.log`. Rotation keeps `.1..5`.
- **Watchdog runs detached** via `setsid nohup bash "$0" __loop`. Never run it in the foreground for production.
- **Shutdown order**: `./watchdog.sh stop` first, then `./start.sh stop`. Otherwise the watchdog will resurrect the service.
- **Bind 0.0.0.0**, but health-check via `127.0.0.1`. The two are different on purpose.
- **Do not `git commit` runtime files**. The `.gitignore` snippet covers them.

## Anti-Patterns to Avoid

- ❌ Calling `nohup node app.js &` directly without writing a `start.sh` — loses the stop/restart/status story
- ❌ Using `pm2` or `systemd` on this box — explicit decision: keep it self-contained per project
- ❌ Putting the `.env` file in version control
- ❌ Picking a `PROC_PATTERN` so loose it would `pkill` other services (e.g. just `node`); always include a project-unique substring like the entry path
- ❌ Skipping `setsid` — without it, an SSH disconnect can take the service down
