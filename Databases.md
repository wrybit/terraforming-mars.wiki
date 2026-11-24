# Databases

Where the server stores its games. Three options – the server picks the first one that is configured:

| Order | Storage | Set with | Good for |
|---|---|---|---|
| 1 | **PostgreSQL** | `POSTGRES_HOST` | Many players, several servers, managed hosting. |
| 2 | **JSON files** | `LOCAL_FS_DB` | Development and debugging: every game is a readable file in `db/files`. |
| 3 | **SQLite** (default) | – | A private or club server. One file: `db/game.db`. |

> ⚠️ Switching the storage doesn't move the games: the server simply can't see the games of the other storage any more. Back up first.

Where the server is storing right now: [Admin → Raw data](Admin-Raw-data) → *Statistics data*.

## What is in the `db` folder

| File | Content |
|---|---|
| `game.db` | All games (SQLite). |
| `files/` | All games (JSON files mode). |
| `lobby.json`, `lobby-chat.json` | Lobby rooms and chat. |
| `chat-words.json` | Chat filter lists. |
| `deleted-games.jsonl` | Which games were deleted, and when. |
| `presence-slots.json`, `uptime-minutes.json` | Dashboard history. |
| `rust-ai/` | Optional Rust AI. |

Lobby, chat and dashboard always live in these files, also with PostgreSQL.

## SQLite

Nothing to set up. Backup: stop the server and copy the `db` folder – or copy `game.db` while it runs with `sqlite3 db/game.db ".backup game-backup.db"`.

SQLite keeps unfinished games forever unless you set **Delete unfinished games after** ([Settings → Games](Admin-Settings#games)).

## PostgreSQL

### 1. Create database and user

```sql
CREATE USER tm WITH PASSWORD 'secret';
CREATE DATABASE terraforming_mars OWNER tm;
```

The server creates its tables (`game`, `games`, `game_results`, `participants`, `completed_game`, `session`) on the first start.

### 2. Connect

```ini
POSTGRES_HOST=postgres://tm:secret@localhost:5432/terraforming_mars
```

Special characters in user or password must be URL-encoded (`@` → `%40`, `:` → `%3A` …). The installer does this for you.

### 3. Good to know

| Topic | Detail |
|---|---|
| **Auto-delete** | With PostgreSQL, unfinished games are deleted after **10 days** by default. Change it with `MAX_GAME_DAYS`. |
| SSL | The server connects with SSL and accepts self-signed certificates. For a database without SSL add `?sslmode=disable` to the address. |
| Trimming | Every game save is a row. With `POSTGRES_TRIM_COUNT` (default 10) only the last 10 saves of a running game are kept – enough for undo, much less space. `0` keeps all saves. |
| Compression | `DB_COMPRESS_ON_WRITE` stores games compressed – less space, a bit more CPU. |
| Finished games | `COMPRESS_COMPLETED_GAMES_DAYS` shrinks finished games to their final state (about 18 MB → 0.1 MB). |

### Backup

```bash
pg_dump -Fc terraforming_mars > tm-$(date +%F).dump
pg_restore -d terraforming_mars tm-2026-11-24.dump
```
