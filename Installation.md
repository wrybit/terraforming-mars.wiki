| [Quick install](#quick-install) | [Manual install](#manual-install) | [AI agents](#ai-agents) |
|---|---|---|
| One command, a few questions | Step by step | Commands with checks |

## Quick install

```bash
curl https://terraforming-mars.baiz.org/install | sh        # Linux / macOS
```

```powershell
irm https://terraforming-mars.baiz.org/install | iex        # Windows
```

![The installer after a finished installation](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/installer.png)

## Manual install

### Game server

Needs Node.js 22 and Git. Includes the built-in AI.

```bash
git clone https://github.com/wrybit/terraforming-mars.git
cd terraforming-mars
npm ci && npm run build
cp .env.sample .env          # set at least SERVER_ID (admin password)
npm run start                # http://localhost:8080, admin: /admin
```

| `.env` | Purpose |
|---|---|
| `PORT` | default 8080 |
| `SERVER_ID` | admin password – random on every start if empty |
| `URL_ROOT` | public address |
| `POSTGRES_HOST` | PostgreSQL connection string; empty = SQLite (`db/game.db`) |

Run permanently: `docker compose up -d`, or a systemd unit with `ExecStart=/usr/bin/node build/src/server/server.js` and `WorkingDirectory=` set to the folder.

Update: `git pull && npm ci && npm run build`, then restart.

### Rust AI (optional)

Not a separate service: a single program the game server starts itself, with its data built in. The installer offers it; by hand, take the package for your system from the [latest Rust AI release](https://github.com/wrybit/terraforming-mars/releases/tag/rust-ai-1.10) – `linux-x64`, `linux-arm64`, `macos-arm64`, `macos-x64` or `windows-x64`. In Docker always use a **Linux** package (`linux-arm64` on Apple silicon).

```bash
curl -LO https://github.com/wrybit/terraforming-mars/releases/download/rust-ai-1.10/rust-ai-1.10-linux-x64.tar.gz
curl -LO https://github.com/wrybit/terraforming-mars/releases/download/rust-ai-1.10/rust-ai-1.10-linux-x64.tar.gz.sha256
sha256sum -c rust-ai-1.10-linux-x64.tar.gz.sha256
mkdir -p db/rust-ai && tar -xzf rust-ai-1.10-linux-x64.tar.gz -C db/rust-ai
```

Set `AI_ENGINE=rust` in `.env` (or switch it in `/admin`), restart (Docker: `docker compose up -d`). Missing or unsupported → the built-in AI plays. New versions: the admin page shows them, **Install now** installs them (see [Admin settings](Admin-Settings#what-the-ai-can-play)).

## AI agents

Ask the human for port, public address and run mode. Then:

```bash
curl -fsSL https://terraforming-mars.baiz.org/install/install.sh -o install.sh
bash install.sh --defaults --yes --port=8080 --run-mode=systemd
# run modes: systemd | launchd | windows-task | docker | foreground | none
```

Windows: same with `install.ps1` and `--run-mode=windows-task`. All options: `--help`.

- **Check:** output ends with `✔ Terraforming Mars is installed.` and `Server is running`.
- **Report:** game address, admin address, admin password.
- **On failure:** do the [manual install](#manual-install); after the build `test -f build/src/server/server.js`, after the start `curl -s -o /dev/null -w '%{http_code}' localhost:8080` must print `200`. Stop and report if a check fails.

## AI opponents

Included and ready. In *Create game* choose number and strength (AI-, AI, AI+). The robot icon shows what the AI can play.

![Create game with an AI player](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/create-game-ai.png)

Stronger AI: choose *Rust AI* in the quick install, or see [Rust AI](#rust-ai-optional).

## Troubleshooting

| Problem | Fix |
|---|---|
| `EBADENGINE` | install Node.js 22 |
| `EADDRINUSE` | choose another port |
| `/admin` rejects password | set `SERVER_ID` in `.env`, restart |
| AI players vanish in *Create game* | setting not supported by the AI – hover shows which |
| Installer: "No terminal" | add `--defaults` |
