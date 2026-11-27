# Configuration

All settings of the server live in one file: **`.env`** in the server folder. The installer writes it for you; by hand: `cp .env.sample .env`.

You rarely need to edit it: almost everything can be changed in the browser under [Admin → Settings](Admin-Settings) and [Admin → AI opponents](Admin-AI-opponents), which write into the same file. Changes apply after **Restart server** (AI settings at once).

```ini
# .env – one setting per line, # starts a comment
SERVER_NAME=My TM Server
SERVER_ID=choose-a-long-secret
PORT=8080
```

An empty value or a missing line means *default*. Variables set when the process starts (shell, systemd, Docker `environment:`) win over the file.

## Settings in the admin pages

| Area | Keys | Details |
|---|---|---|
| Appearance | `SERVER_NAME`, `SERVER_LOGO_NAME`, `SERVER_LOGO_IMAGE`, `TITLE_LONG`, `TITLE_SHORT`, `FAVICON_ICON`, `FAVICON_COLOR` | [Appearance](Admin-Settings#appearance) |
| Games | `MAX_GAME_DAYS`, `COMPRESS_COMPLETED_GAMES_DAYS`, `WAITING_FOR_TIMEOUT`, `GAME_CACHE` | [Games](Admin-Settings#games) |
| Limits | `GAME_QUOTA`, `MIN_RESPONSE_INTERVAL_MS`, `IP_BLOCKLIST` | [Limits](Admin-Settings#limits) |
| AI opponents | `AI_RUST_EXTRA_WAIT_MS`, `AI_<LEVEL>_<FIELD>`, `AI_DECISION_LOG_DIR`, `AI_TRAINING_FEED` | [AI opponents](Admin-AI-opponents) (own admin page) |
| Access | `SERVER_ID`, `DISCORD_CLIENT_ID`, `DISCORD_CLIENT_SECRET`, `DISCORD_ADMIN_USER_IDS`, `SESSION_DURATION`, `URL_ROOT` | [Access](Admin-Settings#access) |
| Export | `TRAINING_SHARE`, `TRAINING_SHARE_ANONYMOUS` | [Export](Admin-Settings#export) · [[Sharing game data]] |
| Feedback | `FEEDBACK` | [Feedback](Admin-Settings#feedback) · [[Feedback]] |
| Technical | `PORT`, `HOST`, `CERT_PATH`, `KEY_PATH`, `LOCAL_FS_DB`, `POSTGRES_HOST`, `POSTGRES_TRIM_COUNT`, `DB_COMPRESS_ON_WRITE`, `ASSET_CACHE_MAX_AGE`, `THROW_STATE_ERRORS` | [Technical](Admin-Settings#technical) |

`WAITING_FOR_TIMEOUT` is read when the game is built (`npm run build`) – rebuild after changing it.

## Settings only in the file

| Key | Default | What it does |
|---|---|---|
| `RUST_BOT_BINARY` | `db/rust-ai/bot` (`bot.exe` on Windows) | Path of the Rust AI program. |
| `RUST_BOT_DATA` | `db/rust-ai/data` | Data folder of the Rust AI. Release packages carry their data built in; files here override it. |
| `LOG_LENGTH` | `50` | Lines of history in the game log. Read at build time – rebuild after changing. |
| `SERVER_SETTINGS_FILE` | `.env` | File the admin settings page reads and writes. |
| `LOBBY_FILE` | `db/lobby.json` | Open lobby rooms (survive restarts). |
| `LOBBY_CHAT_FILE` | `db/lobby-chat.json` | Lobby chat. |
| `CHAT_WORDS_FILE` | `db/chat-words.json` | Chat filter word lists. |
| `DELETED_GAMES_FILE` | `db/deleted-games.jsonl` | Log of deleted games. |
| `PRESENCE_FILE` | `db/presence-slots.json` | "Players online" history for the dashboard. |

## Examples

**Public server with HTTPS**

```ini
SERVER_NAME=Mars Night
SERVER_ID=a-long-random-secret
URL_ROOT=https://tm.example.org
CERT_PATH=/etc/letsencrypt/live/tm.example.org/fullchain.pem
KEY_PATH=/etc/letsencrypt/live/tm.example.org/privkey.pem
PORT=443
GAME_QUOTA={"limit":3,"per":"10m"}
```

Behind a reverse proxy (nginx, Caddy, Nginx Proxy Manager) leave `CERT_PATH`/`KEY_PATH` empty and let the proxy do HTTPS.

**PostgreSQL, keep unfinished games for 30 days**

```ini
POSTGRES_HOST=postgres://tm:secret@db.example.org:5432/terraforming_mars
MAX_GAME_DAYS=30
```
