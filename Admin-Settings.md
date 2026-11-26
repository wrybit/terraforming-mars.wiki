# Admin: Settings

Back to [[Admin]] · Pages: [[Dashboard|Admin-Dashboard]] · [[Games|Admin-Games]] · [[Players|Admin-Players]] · [[Push|Admin-Push]] · **Settings** · [[Raw data|Admin-Raw-data]]

Every server setting in the browser – no need to edit the `.env` file by hand. One tab per area; jump to it:

[Appearance](#appearance) · [Games](#games) · [Limits](#limits) · [Chat filter](#chat-filter) · [AI opponents](#ai-opponents) · [Access](#access) · [Technical](#technical)

## Save and restart

- **Save** writes the changes to the `.env` file. An empty field removes the line, so the default applies.
- Most settings take effect after **Restart server**. The AI settings take effect at once.
- Below each setting you see its `.env` key – you can also set it in the file. See [[Configuration]] for settings that only exist in the file.

## Appearance

How your server presents itself.

![Appearance tab](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/admin/appearance.png)

| Setting | `.env` key | What it does | Empty means |
|---|---|---|---|
| Server name | `SERVER_NAME` | Shown in white under the title on the start page. | Nothing shown |
| Logo name | `SERVER_LOGO_NAME` | Shown large next to the logo on the admin dashboard. | Server name, else host name |
| Logo image | `SERVER_LOGO_IMAGE` | Upload an image or enter its web address (PNG, JPEG, WebP; ideally transparent). | No image |
| Long tab title | `TITLE_LONG` | Browser tab of the start page. | `Terraforming Mars` |
| Short tab title | `TITLE_SHORT` | End of all other tab titles, e.g. "Cards List \| TM". | `TM` |
| Tab icon | `FAVICON_ICON` | Picture in the browser tab. | Mars |
| Tab icon color | `FAVICON_COLOR` | A color per server tells several servers apart at a glance. | Orange |

> Tip: running a test and a live server? Give them different tab icon colors.

## Games

How long games are kept and how the server handles them.

![Games tab](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/admin/games.png)

| Setting | `.env` key | What it does | Empty means |
|---|---|---|---|
| Delete unfinished games after (days) | `MAX_GAME_DAYS` | Unfinished games older than this are deleted (checked every hour). Finished games are never deleted. | Never (PostgreSQL: 10 days) |
| Shrink finished games after (days) | `COMPRESS_COMPLETED_GAMES_DAYS` | Finished games keep only their final state (about 18 MB → 0.1 MB); the single moves are lost. | Never |
| Waiting check interval (ms) | `WAITING_FOR_TIMEOUT` | How often a waiting player asks whether it is their turn again. | `1000` |
| Game memory | `GAME_CACHE` | When games are removed from memory, e.g. `sweep=auto;eviction_age=15m;idle_age=1h;sweep_freq=5m`. | Never |

## Limits

Protection against abuse.

![Limits tab](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/admin/limits.png)

| Setting | `.env` key | What it does | Empty means |
|---|---|---|---|
| New games per address | `GAME_QUOTA` | How many games one address may create, e.g. `{"limit":3,"per":"10m"}` or a list of such limits. | Unlimited |
| Minimum time between inputs (ms) | `MIN_RESPONSE_INTERVAL_MS` | Faster inputs of a player are refused (against bots). | `0` = no limit |
| Blocked addresses | `IP_BLOCKLIST` | IP addresses, separated by spaces, that get no answer. | None |

## Chat filter

Words the lobby chat masks with asterisks.

![Chat filter tab](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/admin/chat-filter.png)

- One word list per language (all 17 game languages). One word or phrase per line.
- Every list applies to every message, whatever language the player uses.
- An entry matches at the start of a word in any case: "bad" also catches "badword", but not "abad". Chinese and Japanese entries match anywhere. Pure numbers (e.g. "88") match only as a whole number.
- Links to other websites are always blocked, whatever the lists say.
- **Reset to default** brings back the list that ships with the game.
- The lists are stored in `db/chat-words.json` (or `CHAT_WORDS_FILE`), not in the `.env` file. Until you save, the defaults apply.

> The screenshot shows placeholder words.

## AI opponents

Which AI plays the AI seats and how strong it is. All settings here take effect at once – no restart.

![AI opponents tab](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/admin/ai-opponents.png)

### Server load

Live processor, core and memory load, split into game server, AI and other programs. Use it to see how much strength your server can handle. The AI share is only measured on Linux servers.

### AI program

| Setting | `.env` key | What it does | Default |
|---|---|---|---|
| AI engine | `AI_ENGINE` | Program that plays the AI seats of new games: TypeScript or Rust. Running games keep theirs. | TypeScript |
| TypeScript as a stand-in | `AI_TYPESCRIPT_FALLBACK` | On: settings the Rust AI cannot play get the TypeScript AI, and it decides when the Rust AI drops out mid-game. Off: such settings count as not compatible with the AI; mid-game a standard move decides. | On |
| Fallback to TypeScript after (ms) | `AI_RUST_EXTRA_WAIT_MS` | Extra time on top of the thinking time. Without an answer of the Rust AI by then, the TypeScript AI decides. | `10000` |
| Update the Rust AI automatically | `RUST_AI_AUTO_UPDATE` | Checks GitHub every 6 hours for a newer Rust AI, tests it and swaps it in. Running games keep their AI. Off: only with the button under *What the AI can play*. | On |

The Rust AI needs the Rust AI package – see [[Installation]]. Updates replace an installed Rust AI only; they never install it, and never go back to an older version.

### Strength of the Rust AI

One column per strength (Easy `AI-`, Normal `AI`, Hard `AI+`). Keys follow `AI_<LEVEL>_<FIELD>`, e.g. `AI_HARD_ROLLOUTS`.

| Row | Key field | What it does | Easy / Normal / Hard |
|---|---|---|---|
| Thinking time (ms) | `THINKING_MS` | Per move while humans play along. Without humans the AI plays at full speed. | 750 / 1700 / 2600 |
| Rollouts | `ROLLOUTS` | Games played ahead per candidate move. The main lever of strength. | 4 / 16 / 64 |
| Candidates | `CANDIDATES` | Moves the AI considers at all. Fewer: it overlooks good moves. | 4 / 6 / 8 |
| Lookahead (moves) | `HORIZON` | How far each rollout looks ahead. 0: to the end of the game. | 0 / 0 / 0 |
| Randomness (%) | `RANDOMNESS` | 0: always the best move. Higher: more often a slightly worse one, never nonsense. | 0 / 0 / 0 |
| Threads | `THREADS` | Processor cores per decision. More is faster, not stronger. Capped at the server's cores. | 1 / 2 / 2 |

> Slow server? Lower the rollouts first, or raise the thinking time.

### What the AI can play

Lists the expansions, options and boards each AI engine supports. Settings outside this list make a game *not compatible with the AI* (or hand the seat to the TypeScript stand-in). The Rust column stays empty until the Rust AI package is installed.

Below the version line: the result of the last update check (*Up to date*, *Version … is available*, *Updated to version …*) with **Check now** and, when a newer version waits, **Install now**. The replaced version is kept in `db/rust-ai/.previous` – copy it back to undo an update.

### Training data

| Setting | `.env` key | What it does | Empty means |
|---|---|---|---|
| Folder for decision logs | `AI_DECISION_LOG_DIR` | The AI writes every decision there (for training). | No logs |
| AI test runs in the lobby | `AI_TRAINING_FEED` | Address of an AI test run feed, e.g. `http://…/api/lobby-feed?instance=<name>`. The lobby shows its running and last finished games. | None |

## Access

Who may log in and how.

![Access tab](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/admin/access.png)

| Setting | `.env` key | What it does | Empty means |
|---|---|---|---|
| Admin passphrase (serverId) | `SERVER_ID` | Log in to the admin pages with it. Changing it ends every admin login. | A new random one at every start |
| Discord client ID | `DISCORD_CLIENT_ID` | Login with Discord (experimental). | No Discord login |
| Discord client secret | `DISCORD_CLIENT_SECRET` | Login with Discord (experimental). | – |
| Discord admins | `DISCORD_ADMIN_USER_IDS` | Discord IDs, separated by semicolons, that may use the admin pages without the passphrase. | None |
| Login duration | `SESSION_DURATION` | How long a login (admin and Discord) stays valid, e.g. `30d` or `12h`. | `30d` |
| Public address | `URL_ROOT` | Root address of this server, used for login redirects. | – |

> Keep the passphrase secret. Secret fields stay hidden until you click **Show**.

## Technical

Network, database and caching. Changes here need **Restart server**.

![Technical tab](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/admin/technical.png)

| Setting | `.env` key | What it does | Empty means |
|---|---|---|---|
| Port | `PORT` | Port the server listens on. In Docker it must stay 8080. | `8080` |
| Host | `HOST` | Network interface to listen on. | All |
| TLS certificate | `CERT_PATH` | Path of the certificate (`fullchain.pem`). | Plain HTTP |
| TLS key | `KEY_PATH` | Path of the private key (`privkey.pem`). | – |
| Store games as files | `LOCAL_FS_DB` | When set, games are saved as JSON files instead of the database. | Database |
| PostgreSQL connection | `POSTGRES_HOST` | Connection string of a PostgreSQL database. | SQLite file |
| PostgreSQL rows to trim | `POSTGRES_TRIM_COUNT` | Only with PostgreSQL. | `10` |
| Compress when saving | `DB_COMPRESS_ON_WRITE` | Only with PostgreSQL. | Off |
| Browser cache for images and fonts (s) | `ASSET_CACHE_MAX_AGE` | How long browsers keep images and fonts without asking the server again. | `0` = always ask |
| Stop on state errors | `THROW_STATE_ERRORS` | For development: inconsistent game states raise an error instead of a log line. | Off |

> ⚠️ Switching the storage (files, SQLite, PostgreSQL) loses access to the games of the other storage. Back up first.
